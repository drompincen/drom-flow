# Repo-intel engine: core (6 of 7)

Graph model, storage, scanning, queries and the command-line entry point of the zero-dependency Java engine behind the repository map. It ships to host projects under `template/.claude/df/repo-intel/`.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## template/.claude/df/repo-intel/Lex.java

````java
import java.util.ArrayList;
import java.util.List;

/**
 * Comment and string masking, shared by every extractor.
 *
 * Every extractor scans the MASKED text, never the raw source. Masking replaces the body of
 * comments and string literals with spaces while preserving length and newlines, so offsets
 * and line numbers still line up with the original file. That single rule is what stops a
 * commented-out import, a call inside a docstring, or a route path that happens to contain
 * "class Foo" from ever reaching the graph.
 */
final class Lex {
    private Lex() {}

    /** Mask C-family source: // line comments, block comments, ' and " literals, Java text blocks. */
    static char[] maskCLike(String src, boolean textBlocks, boolean templateLiterals) {
        char[] out = src.toCharArray();
        int n = out.length;
        int i = 0;
        while (i < n) {
            char c = out[i];
            if (c == '/' && i + 1 < n && out[i + 1] == '/') {
                while (i < n && out[i] != '\n') out[i++] = ' ';
            } else if (c == '/' && i + 1 < n && out[i + 1] == '*') {
                out[i++] = ' '; out[i++] = ' ';
                while (i < n && !(out[i] == '*' && i + 1 < n && out[i + 1] == '/')) blank(out, i++);
                if (i < n) { out[i++] = ' '; if (i < n) out[i++] = ' '; }
            } else if (textBlocks && c == '"' && i + 2 < n && out[i + 1] == '"' && out[i + 2] == '"') {
                out[i++] = ' '; out[i++] = ' '; out[i++] = ' ';
                while (i < n && !(out[i] == '"' && i + 2 < n && out[i + 1] == '"' && out[i + 2] == '"')) {
                    if (out[i] == '\\' && i + 1 < n) { out[i++] = ' '; blank(out, i++); continue; }
                    blank(out, i++);
                }
                for (int k = 0; k < 3 && i < n; k++) out[i++] = ' ';
            } else if (c == '"' || c == '\'' || (templateLiterals && c == '`')) {
                char q = c;
                out[i++] = ' ';
                while (i < n && out[i] != q) {
                    if (out[i] == '\\' && i + 1 < n) { out[i++] = ' '; blank(out, i++); continue; }
                    if (q != '`' && out[i] == '\n') break; // unterminated literal: do not swallow the file
                    blank(out, i++);
                }
                if (i < n && out[i] == q) out[i++] = ' ';
            } else {
                i++;
            }
        }
        return out;
    }

    /** Mask Python: # comments, ''' and """ docstrings, ' and " literals (prefixes included). */
    static char[] maskPython(String src) {
        char[] out = src.toCharArray();
        int n = out.length;
        int i = 0;
        while (i < n) {
            char c = out[i];
            if (c == '#') {
                while (i < n && out[i] != '\n') out[i++] = ' ';
            } else if ((c == '"' || c == '\'') && i + 2 < n && out[i + 1] == c && out[i + 2] == c) {
                char q = c;
                out[i++] = ' '; out[i++] = ' '; out[i++] = ' ';
                while (i < n && !(out[i] == q && i + 2 < n && out[i + 1] == q && out[i + 2] == q)) {
                    if (out[i] == '\\' && i + 1 < n) { out[i++] = ' '; blank(out, i++); continue; }
                    blank(out, i++);
                }
                for (int k = 0; k < 3 && i < n; k++) out[i++] = ' ';
            } else if (c == '"' || c == '\'') {
                char q = c;
                out[i++] = ' ';
                while (i < n && out[i] != q) {
                    if (out[i] == '\\' && i + 1 < n) { out[i++] = ' '; blank(out, i++); continue; }
                    if (out[i] == '\n') break;
                    blank(out, i++);
                }
                if (i < n && out[i] == q) out[i++] = ' ';
            } else {
                i++;
            }
        }
        return out;
    }

    /**
     * Mask shell: # comments (only at a word boundary, so ${#x} and a#b survive), '...' and
     * "..." literals, and heredoc bodies.
     */
    static char[] maskShell(String src) {
        char[] out = src.toCharArray();
        int n = out.length;
        int i = 0;
        while (i < n) {
            char c = out[i];
            if (c == '#' && (i == 0 || out[i - 1] == '\n' || out[i - 1] == ' ' || out[i - 1] == '\t'
                    || out[i - 1] == ';' || out[i - 1] == '(')) {
                while (i < n && out[i] != '\n') out[i++] = ' ';
            } else if (c == '<' && i + 1 < n && out[i + 1] == '<') {
                int j = i + 2;
                while (j < n && (out[j] == '-' || out[j] == ' ' || out[j] == '\'' || out[j] == '"')) j++;
                int ts = j;
                while (j < n && (Character.isLetterOrDigit(out[j]) || out[j] == '_')) j++;
                String tag = new String(out, ts, Math.max(0, j - ts));
                if (tag.isEmpty()) { i += 2; continue; }
                while (j < n && out[j] != '\n') j++;
                i = Math.min(j + 1, n);
                while (i < n) {
                    int ls = i;
                    int le = ls;
                    while (le < n && out[le] != '\n') le++;
                    String line = new String(out, ls, le - ls).trim();
                    if (line.equals(tag)) { i = Math.min(le + 1, n); break; }
                    for (int k = ls; k < le; k++) blank(out, k);
                    i = Math.min(le + 1, n);
                }
            } else if (c == '\'' || c == '"') {
                char q = c;
                out[i++] = ' ';
                while (i < n && out[i] != q) {
                    if (q == '"' && out[i] == '\\' && i + 1 < n) { out[i++] = ' '; blank(out, i++); continue; }
                    blank(out, i++);
                }
                if (i < n && out[i] == q) out[i++] = ' ';
            } else {
                i++;
            }
        }
        return out;
    }

    private static void blank(char[] a, int i) { if (a[i] != '\n' && a[i] != '\r') a[i] = ' '; }

    // ---------- line utilities ----------

    /** 1-based line number for a character offset. */
    static int[] lineIndex(char[] src) {
        int[] starts = new int[countLines(src) + 2];
        int n = 1;
        starts[0] = 0;
        starts[1] = 0;
        for (int i = 0; i < src.length; i++) if (src[i] == '\n') starts[++n] = i + 1;
        return starts;
    }

    private static int countLines(char[] src) {
        int c = 0;
        for (char ch : src) if (ch == '\n') c++;
        return c;
    }

    static int lineOf(int[] starts, int offset) {
        int lo = 1, hi = starts.length - 1, ans = 1;
        while (lo <= hi) {
            int mid = (lo + hi) >>> 1;
            if (starts[mid] <= offset) { ans = mid; lo = mid + 1; } else hi = mid - 1;
        }
        return ans;
    }

    /** Split masked source into lines, keeping 1-based indexing (index 0 unused). */
    static List<String> lines(char[] src) {
        List<String> out = new ArrayList<>();
        out.add("");
        StringBuilder sb = new StringBuilder();
        for (char c : src) {
            if (c == '\n') { out.add(sb.toString()); sb.setLength(0); } else if (c != '\r') sb.append(c);
        }
        out.add(sb.toString());
        return out;
    }

    static boolean isIdentStart(char c) { return Character.isLetter(c) || c == '_' || c == '$'; }

    static boolean isIdentPart(char c) { return Character.isLetterOrDigit(c) || c == '_' || c == '$'; }

    /** Read the identifier ending at (exclusive) index end, walking backwards. Empty if none. */
    static String identBefore(char[] s, int end) {
        int i = end;
        while (i > 0 && isIdentPart(s[i - 1])) i--;
        if (i == end) return "";
        if (!isIdentStart(s[i])) return "";
        return new String(s, i, end - i);
    }

    /** Read the dotted receiver chain ending at (exclusive) index end, e.g. "a.b.c". */
    static String receiverBefore(char[] s, int end) {
        int i = end;
        while (i > 0) {
            int j = i;
            while (j > 0 && isIdentPart(s[j - 1])) j--;
            if (j == i) break;
            if (j > 0 && s[j - 1] == '.') { i = j - 1; } else { i = j; break; }
        }
        if (i >= end) return "";
        String t = new String(s, i, end - i);
        return t.startsWith(".") ? t.substring(1) : t;
    }
}
````

## template/.claude/df/repo-intel/RepoIntel.java

````java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 21+
//SOURCES Json.java Lex.java Syntax.java GraphModel.java Extractor.java JavaExtractor.java JavaDecl.java PythonExtractor.java PySyntax.java PyDecl.java PyImports.java
//SOURCES JsTsExtractor.java JsTsSyntax.java JsTsScan.java JsTsImports.java JsTsDecl.java JsTsEmit.java BashExtractor.java ManifestExtractor.java ManifestJvm.java ManifestWeb.java ExtractorRegistry.java
//SOURCES RepositoryScanner.java ManifestStore.java JsonStore.java Resolver.java
//SOURCES IncrementalUpdater.java GraphQuery.java GraphValidator.java ResolverIndex.java

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * Private entry point for drom-flow's repository intelligence.
 *
 * This is not a user-facing CLI. It is invoked by drom-flow's own hooks and skills through the
 * `run` wrapper, and every structural command begins with ensureCurrent() so that no caller
 * ever has to reason about whether the graph is fresh.
 *
 * Output is always a JSON envelope on stdout; diagnostics go to stderr. A query that matches
 * nothing is a successful query with an empty result, not an engine failure.
 */
public class RepoIntel {

    private static final int EXIT_OK = 0, EXIT_NOT_FOUND = 1, EXIT_USAGE = 2;

    public static void main(String[] args) {
        long t0 = System.nanoTime();
        if (args.length == 0) { usage(); System.exit(EXIT_USAGE); }

        String command = args[0];
        List<String> positional = new ArrayList<>();
        Path root = null, stateDir = null;
        int limit = GraphQuery.MAX_NODES, depth = 3, maxBytes = GraphQuery.MAX_BYTES;
        boolean force = false, ensure = true;

        for (int i = 1; i < args.length; i++) {
            String a = args[i];
            switch (a) {
                case "--root" -> root = Paths.get(args[++i]);
                case "--state" -> stateDir = Paths.get(args[++i]);
                case "--limit" -> limit = parseInt(args[++i], limit);
                case "--depth" -> depth = parseInt(args[++i], depth);
                case "--max-bytes" -> maxBytes = parseInt(args[++i], maxBytes);
                case "--force" -> force = true;
                case "--no-ensure" -> ensure = false;
                default -> {
                    if (a.startsWith("--")) { System.err.println("unknown option: " + a); System.exit(EXIT_USAGE); }
                    positional.add(a);
                }
            }
        }

        if (root == null) {
            String env = System.getenv("DROMFLOW_REPO_ROOT");
            root = Paths.get(env != null && !env.isEmpty() ? env : ".");
        }
        root = root.toAbsolutePath().normalize();
        if (stateDir == null) stateDir = root.resolve(".claude/.state/repo-intel");

        long maxFileBytes = 1_000_000L;
        String mb = System.getenv("DROMFLOW_REPO_INTEL_MAX_FILE_BYTES");
        if (mb != null && !mb.isBlank()) maxFileBytes = parseInt(mb, 1_000_000);

        JsonStore store = new JsonStore(stateDir);
        IncrementalUpdater updater = new IncrementalUpdater(root, store, maxFileBytes);

        Map<String, Object> envelope = new LinkedHashMap<>();
        envelope.put("ok", true);
        envelope.put("command", command);
        String query = positional.isEmpty() ? null : positional.get(0);
        if (query != null) envelope.put("query", query);

        try {
            Files.createDirectories(stateDir);
            IncrementalUpdater.Result state = null;
            // `ensure` only reports freshness; it never needs the graph parsed into memory.
            boolean needsGraph = !command.equals("ensure");
            if (ensure || command.equals("ensure") || command.equals("rebuild")) {
                state = updater.ensureCurrent(force || command.equals("rebuild"), needsGraph);
            }
            GraphModel.Graph graph = state != null && state.graph != null ? state.graph
                    : (needsGraph ? updater.loadGraph() : null);

            Map<String, Object> gmeta = new LinkedHashMap<>();
            gmeta.put("schema_version", graph == null ? 0 : graph.schemaVersion);
            gmeta.put("stale", graph == null);
            if (state != null) {
                gmeta.put("action", state.action);
                gmeta.put("refresh_ms", state.ms);
                gmeta.put("files", state.files);
                gmeta.put("parsed", state.parsed);
                if (!state.ok) gmeta.put("degraded", true);
            }
            if (graph != null) { gmeta.put("nodes", graph.nodes.size()); gmeta.put("edges", graph.edges.size()); }
            envelope.put("graph", gmeta);

            if (graph == null && !needsGraph) {
                // a freshness-only run: report what happened and stop, without parsing anything
                envelope.put("results", List.of());
                if (state != null) {
                    envelope.put("failed_files", state.failed.size() > 10 ? state.failed.subList(0, 10) : state.failed);
                    if (state.error != null) envelope.put("error_detail", state.error);
                }
                envelope.put("truncated", false);
                print(envelope, t0);
                System.exit(EXIT_OK);
            }
            if (graph == null) {
                envelope.put("ok", false);
                envelope.put("error", JsonStore.map("code", "no_graph",
                        "message", "repository intelligence has no usable graph; fall back to source search"));
                envelope.put("results", List.of());
                print(envelope, t0);
                System.exit(EXIT_NOT_FOUND);
            }

            GraphQuery q = new GraphQuery(graph);
            Map<String, Object> payload = switch (command) {
                case "ensure", "rebuild" -> {
                    Map<String, Object> m = new LinkedHashMap<>();
                    m.put("results", List.of());
                    if (state != null) {
                        m.put("failed_files", state.failed.size() > 10 ? state.failed.subList(0, 10) : state.failed);
                        if (state.error != null) m.put("error_detail", state.error);
                    }
                    yield m;
                }
                case "stats" -> {
                    Map<String, Object> m = new LinkedHashMap<>(q.stats());
                    Map<String, Object> meta = store.readObject(IncrementalUpdater.META);
                    if (meta != null) m.put("metadata", meta);
                    m.put("results", List.of());
                    yield m;
                }
                case "symbol" -> {
                    requireQuery(query);
                    Map<String, Object> m = new LinkedHashMap<>();
                    List<Object> out = new ArrayList<>();
                    for (GraphModel.Node n : q.seeds(query, limit)) out.add(GraphQuery.brief(n));
                    m.put("results", out);
                    yield m;
                }
                case "search" -> { requireQuery(query); yield q.search(String.join(" ", positional), limit); }
                case "neighbors" -> { requireQuery(query); yield q.neighbors(query, depth, limit); }
                case "callers" -> { requireQuery(query); yield q.related(query, "CALLS", true, limit); }
                case "callees" -> { requireQuery(query); yield q.related(query, "CALLS", false, limit); }
                case "dependencies" -> { requireQuery(query); yield q.related(query, null, false, limit); }
                case "dependents" -> { requireQuery(query); yield q.related(query, null, true, limit); }
                case "impact" -> { requireQuery(query); yield q.impact(query, depth, limit); }
                case "path" -> {
                    if (positional.size() < 2) { System.err.println("path needs two symbols"); System.exit(EXIT_USAGE); }
                    yield q.path(positional.get(0), positional.get(1));
                }
                case "explain" -> { requireQuery(query); yield q.explain(query); }
                case "verify" -> {
                    Map<String, Object> v = GraphValidator.validate(graph, null);
                    Map<String, Object> m = new LinkedHashMap<>(v);
                    m.put("results", v.get("errors"));
                    yield m;
                }
                default -> { usage(); System.exit(EXIT_USAGE); yield Map.of(); }
            };

            envelope.putAll(payload);
            envelope.putIfAbsent("results", List.of());
            boolean truncated = GraphQuery.enforceBudget(envelope, maxBytes);
            envelope.put("truncated", truncated);
            envelope.put("ok", !Boolean.FALSE.equals(envelope.get("ok")));

            store.appendLine("query-log.jsonl", JsonStore.map(
                    "ts", java.time.Instant.now().toString(),
                    "command", command,
                    "query", query == null ? "" : query,
                    "nodes_returned", Json.arr(envelope.get("results")).size(),
                    "edges_returned", Json.arr(envelope.get("edges")).size(),
                    "duration_ms", (System.nanoTime() - t0) / 1_000_000), 2000);

            print(envelope, t0);
            boolean empty = Json.arr(envelope.get("results")).isEmpty();
            boolean expectsResults = !command.equals("ensure") && !command.equals("rebuild")
                    && !command.equals("stats") && !command.equals("verify");
            System.exit(expectsResults && empty ? EXIT_NOT_FOUND : EXIT_OK);
        } catch (Exception e) {
            envelope.put("ok", false);
            envelope.put("error", JsonStore.map("code", "engine_error",
                    "message", e.getClass().getSimpleName() + ": " + e.getMessage()));
            envelope.put("results", List.of());
            print(envelope, t0);
            System.exit(EXIT_NOT_FOUND);
        }
    }

    private static void requireQuery(String q) {
        if (q == null) { System.err.println("this command needs a symbol or text argument"); System.exit(EXIT_USAGE); }
    }

    private static int parseInt(String s, int dflt) {
        try { return Integer.parseInt(s.trim()); } catch (RuntimeException e) { return dflt; }
    }

    private static void print(Map<String, Object> envelope, long t0) {
        envelope.put("duration_ms", (System.nanoTime() - t0) / 1_000_000);
        System.out.println(Json.writePretty(envelope));
    }

    private static void usage() {
        System.err.println("""
                repo-intel (private drom-flow subsystem)
                  ensure | rebuild | stats | verify
                  symbol <name> | search <text> | explain <name>
                  callers <name> | callees <name> | dependencies <name> | dependents <name>
                  neighbors <name> | impact <name> | path <a> <b>
                options: --root DIR --state DIR --limit N --depth N --max-bytes N --force --no-ensure""");
    }
}
````

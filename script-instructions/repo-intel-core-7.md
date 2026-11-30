# Repo-intel engine: core (7 of 7)

Graph model, storage, scanning, queries and the command-line entry point of the zero-dependency Java engine behind the repository map. It ships to host projects under `template/.claude/df/repo-intel/`.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## template/.claude/df/repo-intel/RepositoryScanner.java

````java
import java.io.IOException;
import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.LinkOption;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Locale;
import java.util.Set;

/**
 * Decides which files exist and which of them may be read.
 *
 * Inside a Git repository the enumeration is `git ls-files -co --exclude-standard`, which gives
 * tracked plus untracked-but-not-ignored files and honours nested .gitignore rules for free.
 * Outside Git there is a filesystem walk with the same exclusion set.
 *
 * The host repository is untrusted input. Every candidate is checked for escape (symlinks and
 * traversal that leave the root), for secrets, for binary content and for size before any
 * extractor is allowed to see it.
 */
final class RepositoryScanner {

    static final Set<String> EXCLUDED_DIRS = Set.of(
            ".git", ".hg", ".svn", "node_modules", "dist", "build", "target", "out", "vendor",
            ".venv", "venv", "__pycache__", ".mypy_cache", ".pytest_cache", ".gradle", ".idea",
            ".vscode", ".next", ".nuxt", "coverage", ".tox", "obj", ".terraform");
    // NB: "bin" is deliberately NOT excluded. It is build output in some ecosystems but it is
    // where the entrypoint scripts live in shell projects, and losing those loses the graph's
    // most useful nodes.

    /** Never indexed, whatever the host's ignore rules say. */
    static final Set<String> SECRET_NAMES = Set.of(
            ".env", ".envrc", ".netrc", ".npmrc", ".pypirc", "credentials", "credentials.json",
            "credentials.yaml", "credentials.yml", "id_rsa", "id_dsa", "id_ecdsa", "id_ed25519",
            ".htpasswd", ".pgpass", ".dockercfg", "secrets.yaml", "secrets.yml", "secrets.json",
            "service-account.json", "serviceaccount.json", "kubeconfig", ".git-credentials");

    static final Set<String> SECRET_SUFFIXES = Set.of(
            ".pem", ".key", ".p12", ".pfx", ".jks", ".keystore", ".ppk", ".asc", ".gpg",
            ".p8", ".crt", ".cer", ".der", ".kdbx");

    private final Path root;
    private final long maxBytes;
    final List<String> skipped = new ArrayList<>();

    RepositoryScanner(Path root, long maxBytes) {
        this.root = root.toAbsolutePath().normalize();
        this.maxBytes = maxBytes;
    }

    List<String> enumerate() {
        Set<String> paths = suppliedList();
        if (paths == null) paths = gitFiles();
        if (paths == null) paths = walk();
        List<String> out = new ArrayList<>();
        for (String p : paths) {
            if (indexable(p)) out.add(p);
        }
        out.sort(String::compareTo);
        return out;
    }

    // ---------- enumeration ----------

    /**
     * A file list handed over by the launcher. Used when the JVM cannot run the repository's
     * git itself -- a Windows JDK driven from WSL, most often. The list is a convenience, not
     * a trust boundary: every entry still goes through indexable() before it is opened.
     */
    private Set<String> suppliedList() {
        String p = System.getenv("DROMFLOW_REPO_INTEL_FILELIST");
        if (p == null || p.isBlank()) return null;
        try {
            Path f = Path.of(p);
            if (!Files.isRegularFile(f)) return null;
            Set<String> out = new LinkedHashSet<>();
            for (String s : new String(Files.readAllBytes(f), StandardCharsets.UTF_8).split("\0")) {
                if (!s.isEmpty()) out.add(s.replace('\\', '/'));
            }
            return out.isEmpty() ? null : out;
        } catch (IOException | RuntimeException e) {
            return null;
        }
    }

    private Set<String> gitFiles() {
        try {
            ProcessBuilder pb = new ProcessBuilder("git", "-C", root.toString(),
                    "ls-files", "-co", "--exclude-standard", "-z");
            pb.redirectErrorStream(false);
            Process p = pb.start();
            byte[] data;
            try (InputStream in = p.getInputStream()) {
                data = in.readAllBytes();
            }
            if (!p.waitFor(30, java.util.concurrent.TimeUnit.SECONDS)) { p.destroyForcibly(); return null; }
            if (p.exitValue() != 0) return null;
            Set<String> out = new LinkedHashSet<>();
            for (String s : new String(data, StandardCharsets.UTF_8).split("\0")) {
                if (!s.isEmpty()) out.add(s);
            }
            return out;
        } catch (IOException | InterruptedException | RuntimeException e) {
            return null;
        }
    }

    private Set<String> walk() {
        Set<String> out = new LinkedHashSet<>();
        walk(root, out, 0);
        return out;
    }

    private void walk(Path dir, Set<String> out, int depth) {
        if (depth > 40) return;
        try (var s = Files.newDirectoryStream(dir)) {
            for (Path p : s) {
                String name = p.getFileName().toString();
                if (Files.isSymbolicLink(p)) continue;               // never follow links during the walk
                if (Files.isDirectory(p, LinkOption.NOFOLLOW_LINKS)) {
                    if (EXCLUDED_DIRS.contains(name) || name.equals(".state")) continue;
                    walk(p, out, depth + 1);
                } else {
                    out.add(rel(p));
                }
            }
        } catch (IOException | RuntimeException ignored) {
            // an unreadable directory is not a reason to abandon the scan
        }
    }

    String rel(Path p) {
        return root.relativize(p.toAbsolutePath().normalize()).toString().replace('\\', '/');
    }

    // ---------- admission ----------

    boolean indexable(String relPath) {
        if (relPath == null || relPath.isEmpty()) return false;
        if (relPath.startsWith("/") || relPath.contains("..")) { skip(relPath, "traversal"); return false; }
        String lower = relPath.toLowerCase(Locale.ROOT);
        for (String seg : relPath.split("/")) {
            if (EXCLUDED_DIRS.contains(seg)) return false;
        }
        if (lower.startsWith(".claude/.state/") || lower.startsWith(".claude/.grok-fleet/")
                || lower.startsWith(".claude/.javaducker/") || lower.startsWith("setup-backup/")) return false;

        String name = relPath.substring(relPath.lastIndexOf('/') + 1);
        String lname = name.toLowerCase(Locale.ROOT);
        if (SECRET_NAMES.contains(lname) || lname.startsWith(".env.")) { skip(relPath, "secret"); return false; }
        for (String sfx : SECRET_SUFFIXES) if (lname.endsWith(sfx)) { skip(relPath, "secret"); return false; }

        Path abs = root.resolve(relPath);
        try {
            if (!Files.exists(abs, LinkOption.NOFOLLOW_LINKS)) return false;
            if (Files.isSymbolicLink(abs)) {
                Path target = abs.toRealPath();
                if (!target.startsWith(root)) { skip(relPath, "symlink escapes repository root"); return false; }
                skip(relPath, "symlink");
                return false;   // in-repo symlinks duplicate a file that is already enumerated
            }
            Path realPath = abs.toRealPath();
            if (!realPath.startsWith(root)) { skip(relPath, "outside repository root"); return false; }
            if (Files.isDirectory(realPath)) return false;
            long size = Files.size(realPath);
            if (size > maxBytes) { skip(relPath, "oversized (" + size + " bytes)"); return false; }
            if (size == 0) return false;
            if (isBinary(realPath)) { skip(relPath, "binary"); return false; }
        } catch (IOException | RuntimeException e) {
            skip(relPath, "unreadable");
            return false;
        }
        return true;
    }

    private void skip(String p, String why) {
        if (skipped.size() < 500) skipped.add(p + "\t" + why);
    }

    static boolean isBinary(Path p) {
        try (InputStream in = Files.newInputStream(p)) {
            byte[] buf = new byte[Math.min(8192, (int) Math.min(Integer.MAX_VALUE, Files.size(p)))];
            int n = in.read(buf);
            for (int i = 0; i < n; i++) if (buf[i] == 0) return true;
            return false;
        } catch (IOException e) {
            return true;
        }
    }

    /** Read a file as UTF-8, replacing undecodable bytes rather than failing the scan. */
    static String read(Path p) throws IOException {
        return new String(Files.readAllBytes(p), StandardCharsets.UTF_8);
    }
}
````

## template/.claude/df/repo-intel/Syntax.java

````java
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

/**
 * Stateless syntax helpers shared by the extractors and the resolver.
 *
 * These are pure functions over text: no state, no graph, no I/O. They were split out of
 * JavaExtractor when it outgrew the project's 500-line limit, and several of them were already
 * being reached for from other files, which is the usual sign that they never belonged to one
 * extractor in the first place.
 */
final class Syntax {

    private Syntax() {}

    static int arity(char[] s, int lparen) {
        int d = 0, count = 0;
        boolean any = false;
        for (int i = lparen; i < s.length; i++) {
            char c = s[i];
            if (c == '(') d++;
            else if (c == ')') { d--; if (d == 0) return any ? count + 1 : 0; }
            else if (c == ',' && d == 1) count++;
            else if (!Character.isWhitespace(c) && d >= 1) any = true;
        }
        return -1;
    }


    static boolean isType(String t) {
        return "class".equals(t) || "interface".equals(t) || "enum".equals(t) || "record".equals(t) || "type".equals(t);
    }

    static boolean isTestPath(String p) {
        return p.contains("src/test/") || p.contains("/test/") || p.startsWith("test/")
                || p.contains("/tests/") || p.startsWith("tests/");
    }

    static String visibility(Set<String> mods) {
        if (mods.contains("public")) return "public";
        if (mods.contains("private")) return "private";
        if (mods.contains("protected")) return "protected";
        return "package-private";
    }

    static String simple(String qname) {
        int i = qname.lastIndexOf('.');
        return i < 0 ? qname : qname.substring(i + 1);
    }

    static String baseType(String t) {
        String s = stripGenerics(t).trim().replace("[]", "").replace("...", "");
        int sp = s.lastIndexOf(' ');
        if (sp >= 0) s = s.substring(sp + 1);
        int dot = s.lastIndexOf('.');
        if (dot >= 0 && dot + 1 < s.length() && Character.isUpperCase(s.charAt(dot + 1))) s = s.substring(dot + 1);
        return s;
    }

    static boolean isJdkType(String t) {
        String b = baseType(t);
        return switch (b) {
            case "String", "int", "long", "double", "float", "boolean", "char", "byte", "short", "void",
                 "Integer", "Long", "Double", "Float", "Boolean", "Character", "Byte", "Short", "Object",
                 "List", "Map", "Set", "Optional", "Collection", "Iterable", "Stream", "var" -> true;
            default -> false;
        };
    }

    static String[] splitParam(String p) {
        String s = stripGenerics(p).trim();
        // drop annotations on parameters
        while (s.startsWith("@")) {
            int sp = s.indexOf(' ');
            if (sp < 0) return null;
            s = s.substring(sp + 1).trim();
        }
        s = s.replace("final ", "").trim();
        int sp = s.lastIndexOf(' ');
        if (sp <= 0) return null;
        return new String[]{s.substring(0, sp).trim(), s.substring(sp + 1).trim()};
    }

    static String firstIdent(String s) {
        int i = 0;
        while (i < s.length() && !Lex.isIdentStart(s.charAt(i))) {
            if (!Character.isWhitespace(s.charAt(i))) return "";
            i++;
        }
        int j = i;
        while (j < s.length() && Lex.isIdentPart(s.charAt(j))) j++;
        return s.substring(i, j);
    }

    static int findWord(String s, String w) {
        int from = 0;
        while (true) {
            int i = s.indexOf(w, from);
            if (i < 0) return -1;
            boolean lb = i == 0 || !Lex.isIdentPart(s.charAt(i - 1));
            int e = i + w.length();
            boolean rb = e >= s.length() || !Lex.isIdentPart(s.charAt(e));
            if (lb && rb) return i;
            from = i + 1;
        }
    }

    static String stripGenerics(String s) {
        StringBuilder sb = new StringBuilder();
        int d = 0;
        for (char c : s.toCharArray()) {
            if (c == '<') d++;
            else if (c == '>') { d = Math.max(0, d - 1); sb.append(' '); }
            else if (d == 0) sb.append(c);
        }
        return sb.toString();
    }

    static int matching(String s, int open) {
        char o = s.charAt(open), c = o == '(' ? ')' : o == '[' ? ']' : '}';
        int d = 0;
        for (int i = open; i < s.length(); i++) {
            if (s.charAt(i) == o) d++;
            else if (s.charAt(i) == c) { d--; if (d == 0) return i; }
        }
        return -1;
    }

    static int indexOfTop(String s, char target) {
        int d = 0;
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c == '(' || c == '[' || c == '<') d++;
            else if (c == ')' || c == ']' || c == '>') d--;
            else if (c == target && d == 0) return i;
        }
        return -1;
    }

    static List<String> splitTop(String s, char sep) {
        List<String> out = new ArrayList<>();
        int d = 0, start = 0;
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c == '(' || c == '[' || c == '<' || c == '{') d++;
            else if (c == ')' || c == ']' || c == '>' || c == '}') d--;
            else if (c == sep && d == 0) { out.add(s.substring(start, i)); start = i + 1; }
        }
        out.add(s.substring(start));
        return out;
    }

    /** First string literal inside annotation arguments, e.g. @GetMapping("/cases/{id}"). */
    static String pathArg(String rawArgs) {
        if (rawArgs == null) return null;
        int q = rawArgs.indexOf('"');
        if (q < 0) return null;
        int e = rawArgs.indexOf('"', q + 1);
        return e < 0 ? null : rawArgs.substring(q + 1, e);
    }

    static String joinRoute(String prefix, String p) {
        String a = prefix == null ? "" : prefix.trim();
        String b = p == null ? "" : p.trim();
        if (a.isEmpty()) return b.isEmpty() ? "/" : b;
        if (b.isEmpty()) return a;
        if (a.endsWith("/") && b.startsWith("/")) return a + b.substring(1);
        if (!a.endsWith("/") && !b.startsWith("/")) return a + "/" + b;
        return a + b;
    }
}
````

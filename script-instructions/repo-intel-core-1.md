# Repo-intel engine: core (1 of 7)

Graph model, storage, scanning, queries and the command-line entry point of the zero-dependency Java engine behind the repository map. It ships to host projects under `template/.claude/df/repo-intel/`.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## template/.claude/df/repo-intel/Extractor.java

````java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * One extractor per language. Pass 1 only: everything here is derivable from a single file
 * in isolation. Anything that needs to look at another file is left as an unresolved
 * candidate for {@link Resolver} to decide on in pass 2.
 *
 * Extractors never execute, import, load or evaluate the source they read.
 */
interface Extractor {

    /** Language key recorded on every node this extractor produces. */
    String language();

    boolean supports(String relPath);

    /** Parse one file. Must not throw for malformed input -- record the problem and return what it got. */
    FileFacts extract(String relPath, String source);

    // ---------- shared pass-1 result types ----------

    /**
     * An import/include as written. `module` and `member` are language-specific but the
     * resolver only needs: what name did this bind locally, and what does it point at.
     */
    final class ImportRef {
        String alias;      // local binding name, or null for side-effect-only imports
        String module;     // package / module path / relative specifier as written
        String member;     // imported member within the module, or null
        String kind;       // java | java-static | python | es | cjs | shell
        boolean wildcard;
        int line;
        String raw;

        ImportRef(String alias, String module, String member, String kind, boolean wildcard, int line, String raw) {
            this.alias = alias; this.module = module; this.member = member;
            this.kind = kind; this.wildcard = wildcard; this.line = line; this.raw = raw;
        }
    }

    /** A call or reference candidate. Resolution happens in pass 2. */
    final class Ref {
        String from;          // enclosing symbol node id
        String receiver;      // text before the dot, or null
        String receiverType;  // declared type of the receiver when the extractor knew it
        String name;          // called member / referenced type
        int arity;            // -1 when unknown
        int line;
        String kind;          // call | new | type

        Ref(String from, String receiver, String receiverType, String name, int arity, int line, String kind) {
            this.from = from; this.receiver = receiver; this.receiverType = receiverType;
            this.name = name; this.arity = arity; this.line = line; this.kind = kind;
        }
    }

    /** extends / implements, by written name. */
    final class TypeRef {
        String from;       // node id of the declaring type
        String name;       // supertype as written
        String relation;   // EXTENDS | IMPLEMENTS
        int line;

        TypeRef(String from, String name, String relation, int line) {
            this.from = from; this.name = name; this.relation = relation; this.line = line;
        }
    }

    /** An external package dependency declared by a manifest file. */
    final class DepRef {
        String ecosystem;  // maven | npm | pypi | go
        String name;
        String version;
        String scope;      // compile | test | dev | optional
        boolean indirect;
        int line;

        DepRef(String ecosystem, String name, String version, String scope, boolean indirect, int line) {
            this.ecosystem = ecosystem; this.name = name; this.version = version;
            this.scope = scope; this.indirect = indirect; this.line = line;
        }
    }

    /** Everything one file yields in pass 1. */
    final class FileFacts {
        String path;
        String language;
        String namespace = "";               // java package / python module / ts dir
        String summary;                      // the file's header-comment description, for search
        List<GraphModel.Node> nodes = new ArrayList<>();
        List<GraphModel.Edge> edges = new ArrayList<>();   // containment only: always EXTRACTED
        List<ImportRef> imports = new ArrayList<>();
        List<Ref> refs = new ArrayList<>();
        List<TypeRef> supers = new ArrayList<>();
        List<DepRef> deps = new ArrayList<>();
        List<String> includes = new ArrayList<>();          // shell: sourced paths as written
        Map<String, String> exports = new LinkedHashMap<>(); // exported name -> node id (js/ts)
        String error;

        FileFacts(String path, String language) { this.path = path; this.language = language; }

        void add(GraphModel.Node n) { nodes.add(n); }

        void contains(String parent, String child, int line) {
            edges.add(new GraphModel.Edge(parent, child, "CONTAINS", GraphModel.EXTRACTED, path, line, "syntax"));
        }

        void defines(String file, String child, int line) {
            edges.add(new GraphModel.Edge(file, child, "DEFINES", GraphModel.EXTRACTED, path, line, "syntax"));
        }
    }
}
````

## template/.claude/df/repo-intel/ExtractorRegistry.java

````java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * Language dispatch. One extractor per language, chosen by path; a shebang is the fallback for
 * extensionless scripts. An unsupported file is not an error -- it simply contributes a file
 * node and nothing else, which is still useful for orientation.
 */
final class ExtractorRegistry {

    private final BashExtractor bash = new BashExtractor();
    private final List<Extractor> all = new ArrayList<>();

    ExtractorRegistry() {
        all.add(new JavaExtractor());
        all.add(new PythonExtractor());
        all.add(new JsTsExtractor());
        all.add(new ManifestExtractor());
        all.add(bash);
    }

    Extractor forPath(String rel, String source) {
        for (Extractor e : all) if (e.supports(rel)) return e;
        if (source != null && source.startsWith("#!")) {
            int nl = source.indexOf('\n');
            String first = nl < 0 ? source : source.substring(0, nl);
            if (first.contains("bash") || first.contains("/sh") || first.endsWith("sh")) return bash;
        }
        return null;
    }

    static String languageOf(String rel) {
        String p = rel.toLowerCase(java.util.Locale.ROOT);
        if (p.endsWith(".java")) return "java";
        if (p.endsWith(".py") || p.endsWith(".pyi")) return "python";
        if (p.endsWith(".ts") || p.endsWith(".tsx")) return "typescript";
        if (p.endsWith(".js") || p.endsWith(".jsx") || p.endsWith(".mjs") || p.endsWith(".cjs")) return "javascript";
        if (p.endsWith(".sh") || p.endsWith(".bash")) return "bash";
        if (p.endsWith(".json") || p.endsWith(".xml") || p.endsWith(".toml") || p.endsWith(".gradle")
                || p.endsWith(".gradle.kts") || p.endsWith(".txt") || p.endsWith(".mod")) return "config";
        return "other";
    }

    Map<String, Object> capabilities() {
        Map<String, Object> m = new LinkedHashMap<>();
        m.put("java", true);
        m.put("python", true);
        m.put("typescript", true);
        m.put("javascript", true);
        m.put("bash", true);
        m.put("config", true);
        return m;
    }
}
````

## template/.claude/df/repo-intel/GraphModel.java

````java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * The canonical, versioned graph: nodes, edges, and the identity rules that keep node IDs
 * stable across edits.
 *
 * Identity deliberately excludes line numbers. Moving a method down a file must not change
 * its ID, or every reformat would churn the whole graph and every stored reference would
 * dangle. Line numbers travel as metadata instead.
 */
final class GraphModel {

    static final int SCHEMA_VERSION = 1;
    static final String ENGINE_VERSION = "1.0.0";

    /** Confidence classes. Exactly these three, never anything else. */
    static final String EXTRACTED = "EXTRACTED";
    static final String INFERRED = "INFERRED";
    static final String AMBIGUOUS = "AMBIGUOUS";

    static final List<String> RELATIONS = List.of(
            "CONTAINS", "DEFINES", "IMPORTS", "REFERENCES", "CALLS", "EXTENDS", "IMPLEMENTS",
            "DEPENDS_ON", "TESTS", "CONFIGURES", "ROUTES_TO", "PUBLISHES", "CONSUMES", "READS", "WRITES");

    static final List<String> NODE_TYPES = List.of(
            "repository", "module", "package", "namespace", "file", "class", "interface", "enum",
            "record", "type", "function", "method", "constructor", "field", "constant", "endpoint",
            "event", "topic", "database", "table", "collection", "config", "test", "external_package");

    private GraphModel() {}

    // ---------- identity ----------

    static String repoId(String name) { return "repo:" + name; }

    static String fileId(String relPath) { return "file:" + relPath; }

    static String pkgId(String ecosystem, String name) { return "pkg:" + ecosystem + ":" + name; }

    /**
     * Symbol identity: language, entity type, repository-relative file, qualified name.
     * Arity is folded in for callables so overloads stay distinct without using line numbers.
     */
    static String symbolId(String lang, String type, String file, String qname, int arity) {
        String base = lang + ":" + type + ":" + file + ":" + qname;
        return arity >= 0 ? base + "(" + arity + ")" : base;
    }

    // ---------- model ----------

    static final class Node {
        String id, type, name, qname, language, file;
        int startLine, endLine;
        String signature, visibility;
        Map<String, Object> attrs = new LinkedHashMap<>();

        Node(String id, String type, String name, String qname, String language, String file) {
            this.id = id; this.type = type; this.name = name;
            this.qname = qname; this.language = language; this.file = file;
        }

        Map<String, Object> toJson() {
            Map<String, Object> m = new LinkedHashMap<>();
            m.put("id", id);
            m.put("type", type);
            m.put("name", name);
            if (qname != null && !qname.isEmpty()) m.put("qualified_name", qname);
            if (language != null) m.put("language", language);
            if (file != null) m.put("file", file);
            if (startLine > 0) m.put("start_line", startLine);
            if (endLine > 0) m.put("end_line", endLine);
            if (signature != null && !signature.isEmpty()) m.put("signature", signature);
            if (visibility != null && !visibility.isEmpty()) m.put("visibility", visibility);
            if (!attrs.isEmpty()) m.put("attrs", attrs);
            return m;
        }

        static Node fromJson(Map<String, Object> m) {
            Node n = new Node(Json.str(m.get("id"), ""), Json.str(m.get("type"), ""),
                    Json.str(m.get("name"), ""), Json.str(m.get("qualified_name"), ""),
                    Json.str(m.get("language"), null), Json.str(m.get("file"), null));
            n.startLine = Json.integer(m.get("start_line"), 0);
            n.endLine = Json.integer(m.get("end_line"), 0);
            n.signature = Json.str(m.get("signature"), null);
            n.visibility = Json.str(m.get("visibility"), null);
            n.attrs = Json.obj(m.get("attrs"));
            return n;
        }
    }

    static final class Edge {
        String source, target, relation, confidence;
        String file;
        int line;
        String resolver;

        Edge(String source, String target, String relation, String confidence,
             String file, int line, String resolver) {
            this.source = source; this.target = target; this.relation = relation;
            this.confidence = confidence; this.file = file; this.line = line; this.resolver = resolver;
        }

        String key() { return source + " " + relation + " " + target; }

        Map<String, Object> toJson() {
            Map<String, Object> m = new LinkedHashMap<>();
            m.put("source", source);
            m.put("target", target);
            m.put("relation", relation);
            m.put("confidence", confidence);
            Map<String, Object> ev = new LinkedHashMap<>();
            if (file != null) ev.put("file", file);
            if (line > 0) ev.put("line", line);
            if (resolver != null) ev.put("resolver", resolver);
            if (!ev.isEmpty()) m.put("evidence", ev);
            return m;
        }

        static Edge fromJson(Map<String, Object> m) {
            Map<String, Object> ev = Json.obj(m.get("evidence"));
            return new Edge(Json.str(m.get("source"), ""), Json.str(m.get("target"), ""),
                    Json.str(m.get("relation"), ""), Json.str(m.get("confidence"), INFERRED),
                    Json.str(ev.get("file"), null), Json.integer(ev.get("line"), 0),
                    Json.str(ev.get("resolver"), null));
        }
    }

    static final class Graph {
        int schemaVersion = SCHEMA_VERSION;
        Map<String, Object> metadata = new LinkedHashMap<>();
        Map<String, Node> nodes = new LinkedHashMap<>();
        List<Edge> edges = new ArrayList<>();

        // built on demand, never serialised
        private transient Map<String, List<Edge>> out;
        private transient Map<String, List<Edge>> in;

        void addNode(Node n) { nodes.putIfAbsent(n.id, n); index(null); }

        void addEdge(Edge e) { edges.add(e); index(null); }

        private void index(Void ignored) { out = null; in = null; }

        Map<String, List<Edge>> outIndex() {
            if (out == null) {
                out = new LinkedHashMap<>();
                for (Edge e : edges) out.computeIfAbsent(e.source, k -> new ArrayList<>()).add(e);
            }
            return out;
        }

        Map<String, List<Edge>> inIndex() {
            if (in == null) {
                in = new LinkedHashMap<>();
                for (Edge e : edges) in.computeIfAbsent(e.target, k -> new ArrayList<>()).add(e);
            }
            return in;
        }

        List<Edge> outgoing(String id) { return outIndex().getOrDefault(id, List.of()); }

        List<Edge> incoming(String id) { return inIndex().getOrDefault(id, List.of()); }

        /** Drop duplicate edges, keeping the strongest confidence for each (source, relation, target). */
        void dedupeEdges() {
            Map<String, Edge> best = new LinkedHashMap<>();
            for (Edge e : edges) {
                Edge prev = best.get(e.key());
                if (prev == null || rank(e.confidence) > rank(prev.confidence)) best.put(e.key(), e);
            }
            edges = new ArrayList<>(best.values());
            index(null);
        }

        private static int rank(String c) {
            return EXTRACTED.equals(c) ? 3 : INFERRED.equals(c) ? 2 : 1;
        }

        Map<String, Object> toJson() {
            Map<String, Object> m = new LinkedHashMap<>();
            m.put("schema_version", schemaVersion);
            m.put("metadata", metadata);
            List<Object> ns = new ArrayList<>();
            for (Node n : nodes.values()) ns.add(n.toJson());
            List<Object> es = new ArrayList<>();
            for (Edge e : edges) es.add(e.toJson());
            m.put("nodes", ns);
            m.put("edges", es);
            return m;
        }

        static Graph fromJson(Map<String, Object> m) {
            Graph g = new Graph();
            g.schemaVersion = Json.integer(m.get("schema_version"), 0);
            g.metadata = Json.obj(m.get("metadata"));
            for (Object o : Json.arr(m.get("nodes"))) {
                Node n = Node.fromJson(Json.obj(o));
                g.nodes.put(n.id, n);
            }
            for (Object o : Json.arr(m.get("edges"))) g.edges.add(Edge.fromJson(Json.obj(o)));
            return g;
        }

        /**
         * Canonical ordering. Serialisation must not depend on filesystem enumeration order,
         * or an incremental refresh and a clean rebuild would differ byte-for-byte while being
         * semantically identical -- and the equivalence gate would be untestable.
         */
        void sort() {
            List<Node> ns = new ArrayList<>(nodes.values());
            ns.sort((a, b) -> a.id.compareTo(b.id));
            Map<String, Node> m = new LinkedHashMap<>();
            for (Node n : ns) m.put(n.id, n);
            nodes = m;
            edges.sort((a, b) -> {
                int c = a.source.compareTo(b.source);
                if (c != 0) return c;
                c = a.relation.compareTo(b.relation);
                if (c != 0) return c;
                c = a.target.compareTo(b.target);
                if (c != 0) return c;
                return Integer.compare(a.line, b.line);
            });
            index(null);
        }
    }
}
````

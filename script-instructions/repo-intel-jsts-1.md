# Repo-intel engine: JS/TS extractor (1 of 5)

Part of the zero-dependency Java engine behind the repository map. It ships to host projects under `template/.claude/df/repo-intel/`.

Each `## <path>` section below is one source file; a heading naming several paths writes the same
file to each. `java scripts/GenerateScripts.java` (or the awk command in `start-here.md`) writes it
there, relative to the repository root, with LF line endings; the generated file is gitignored.

## template/.claude/df/repo-intel/JsTsDecl.java

````java
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Locale;
import java.util.Set;

/**
 * Declaration-head parsing for TypeScript and JavaScript: classes, interfaces, enums, type
 * aliases, functions, arrow consts and class members, plus the parameter binding that gives a
 * receiver its declared type.
 */
final class JsTsDecl {

    private JsTsDecl() {}
    static JsTsExtractor.Decl parseBraceDecl(String head, String rawHead) {
        JsTsExtractor.Decl d = new JsTsExtractor.Decl();
        String t = head.replace('\n', ' ').replace('\r', ' ').trim();
        if (t.isEmpty()) return null;

        // strip leading export / default / declare / async
        t = JsTsScan.stripExportPrefix(t, d);

        // class / interface / enum
        for (String kw : new String[]{"class", "interface", "enum"}) {
            int p = JsTsSyntax.findWord(t, kw);
            if (p < 0) continue;
            String before = t.substring(0, p).trim();
            if (before.contains("=") && !before.endsWith("=")) {
                // e.g. const x = class — still ok if = is last meaningful
            }
            for (String m : before.split("\\s+")) if (JsTsExtractor.MODIFIERS.contains(m)) d.modifiers.add(m);
            String after = t.substring(p + kw.length()).trim();
            String name = JsTsSyntax.firstIdent(after);
            if (name.isEmpty()) continue;
            d.typeKeyword = kw;
            d.name = name;
            String rest = after.substring(after.indexOf(name) + name.length());
            rest = JsTsSyntax.stripGenerics(rest);
            int ext = JsTsSyntax.findWord(rest, "extends");
            int imp = JsTsSyntax.findWord(rest, "implements");
            if (ext >= 0) {
                String seg = imp > ext ? rest.substring(ext + 7, imp) : rest.substring(ext + 7);
                for (String s : JsTsSyntax.splitTop(seg, ',')) {
                    String b = JsTsSyntax.baseType(s.trim());
                    if (!b.isEmpty()) {
                        if ("interface".equals(kw)) d.extendsNames.add(b);
                        else d.extendsNames.add(b);
                    }
                }
            }
            if (imp >= 0 && "class".equals(kw)) {
                String seg = rest.substring(imp + 10);
                for (String s : JsTsSyntax.splitTop(seg, ',')) {
                    String b = JsTsSyntax.baseType(s.trim());
                    if (!b.isEmpty()) d.implementsNames.add(b);
                }
            }
            return d;
        }

        // function name(...) {
        int fk = JsTsSyntax.findWord(t, "function");
        if (fk >= 0) {
            String after = t.substring(fk + 8).trim();
            // skip generics on function
            if (after.startsWith("<")) after = JsTsSyntax.stripLeadingGenerics(after).trim();
            String name = JsTsSyntax.firstIdent(after);
            if (name.isEmpty()) {
                // export default function(
                if (d.isDefaultExport) name = "default";
                else return null;
            }
            int lp = after.indexOf('(');
            if (lp < 0) return null;
            int rp = JsTsSyntax.matching(after, lp);
            if (rp < 0) return null;
            for (String p : JsTsSyntax.splitTop(after.substring(lp + 1, rp), ',')) {
                if (!p.isBlank()) d.params.add(p.trim());
            }
            d.name = name;
            d.isMethod = true;
            return d;
        }

        // class member: name(...) {  or  async name(...) {  or  constructor(
        // or get/set name(
        JsTsExtractor.Decl mem = parseMember(t, rawHead);
        if (mem != null && mem.isMethod) return mem;

        return null;
    }
    static JsTsExtractor.Decl parseMember(String head, String rawHead) {
        JsTsExtractor.Decl d = new JsTsExtractor.Decl();
        String t = head.replace('\n', ' ').replace('\r', ' ').trim();
        if (t.isEmpty()) return null;
        t = JsTsScan.stripExportPrefix(t, d);

        // field: [mods] name: Type = ...   or  name: Type
        // method: [mods] name<G>(params): Ret
        // constructor(params)
        int lp = JsTsSyntax.indexOfTop(t, '(');
        if (lp > 0) {
            String before = t.substring(0, lp).trim();
            before = JsTsSyntax.stripGenerics(before).trim();
            String[] toks = before.split("\\s+");
            if (toks.length == 0) return null;
            String name = toks[toks.length - 1];
            if (name.isEmpty() || !Lex.isIdentStart(name.charAt(0))) return null;
            if (JsTsExtractor.NOT_CALL.contains(name) && !"constructor".equals(name)) return null;
            for (int i = 0; i < toks.length - 1; i++) {
                if (JsTsExtractor.MODIFIERS.contains(toks[i])) d.modifiers.add(toks[i]);
            }
            int rp = JsTsSyntax.matching(t, lp);
            if (rp < 0) return null;
            String paramSrc = t.substring(lp + 1, rp);
            for (String p : JsTsSyntax.splitTop(paramSrc, ',')) if (!p.isBlank()) d.params.add(p.trim());
            d.name = name;
            d.isMethod = true;
            // return type after ):
            String after = t.substring(rp + 1).trim();
            if (after.startsWith(":")) {
                String rt = after.substring(1).trim();
                int brace = JsTsSyntax.indexOfTop(rt, '{');
                int arrow = rt.indexOf("=>");
                if (arrow >= 0 && (brace < 0 || arrow < brace)) rt = rt.substring(0, arrow).trim();
                d.typeName = JsTsSyntax.baseType(rt);
            }
            return d;
        }

        // field without (
        String lhs = t;
        int eq = JsTsSyntax.indexOfTop(t, '=');
        if (eq > 0) lhs = t.substring(0, eq).trim();
        // strip definite assignment !
        lhs = lhs.replace("!", " ").trim();
        int colon = JsTsSyntax.indexOfTop(lhs, ':');
        String namePart = colon >= 0 ? lhs.substring(0, colon).trim() : lhs;
        String typePart = colon >= 0 ? lhs.substring(colon + 1).trim() : null;
        String[] toks = namePart.split("\\s+");
        if (toks.length == 0) return null;
        String name = toks[toks.length - 1];
        if (name.isEmpty() || !Lex.isIdentStart(name.charAt(0))) return null;
        if (JsTsExtractor.TYPE_KW.contains(name) || JsTsExtractor.NOT_CALL.contains(name)) return null;
        for (int i = 0; i < toks.length - 1; i++) {
            if (JsTsExtractor.MODIFIERS.contains(toks[i])) d.modifiers.add(toks[i]);
        }
        // must look like a field: has modifier or type annotation or is simple name in class
        d.name = name;
        if (typePart != null) d.typeName = JsTsSyntax.baseType(typePart);
        d.isMethod = false;
        return d;
    }
    static JsTsExtractor.Decl parseVarOrFunction(String head, String rawHead) {
        JsTsExtractor.Decl d = new JsTsExtractor.Decl();
        String t = head.replace('\n', ' ').replace('\r', ' ').trim();
        if (t.isEmpty()) return null;
        t = JsTsScan.stripExportPrefix(t, d);

        // function foo(...)  (no brace — shouldn't happen often)
        int fk = JsTsSyntax.findWord(t, "function");
        if (fk >= 0 && JsTsSyntax.indexOfTop(t, '=') < 0) {
            String after = t.substring(fk + 8).trim();
            if (after.startsWith("<")) after = JsTsSyntax.stripLeadingGenerics(after).trim();
            String name = JsTsSyntax.firstIdent(after);
            int lp = after.indexOf('(');
            if (name.isEmpty() || lp < 0) return null;
            int rp = JsTsSyntax.matching(after, lp);
            if (rp < 0) return null;
            for (String p : JsTsSyntax.splitTop(after.substring(lp + 1, rp), ',')) {
                if (!p.isBlank()) d.params.add(p.trim());
            }
            d.name = name;
            d.isMethod = true;
            return d;
        }

        // const/let/var name: Type = ...
        int kwPos = -1;
        String kw = null;
        for (String k : new String[]{"const", "let", "var"}) {
            int p = JsTsSyntax.findWord(t, k);
            if (p >= 0 && (kwPos < 0 || p < kwPos)) { kwPos = p; kw = k; }
        }
        if (kwPos < 0) return null;
        String after = t.substring(kwPos + kw.length()).trim();
        int eq = JsTsSyntax.indexOfTop(after, '=');
        String lhs = eq >= 0 ? after.substring(0, eq).trim() : after;
        String rhs = eq >= 0 ? after.substring(eq + 1).trim() : "";

        // name: Type
        int colon = JsTsSyntax.indexOfTop(lhs, ':');
        String nameStr = colon >= 0 ? lhs.substring(0, colon).trim() : lhs;
        String typeStr = colon >= 0 ? lhs.substring(colon + 1).trim() : null;
        // destructuring skip
        if (nameStr.startsWith("{") || nameStr.startsWith("[")) return null;
        String name = JsTsSyntax.firstIdent(nameStr);
        if (name.isEmpty()) return null;
        d.name = name;
        if (typeStr != null) d.typeName = JsTsSyntax.baseType(typeStr);

        // arrow or function expression on RHS?
        if (JsTsScan.isFunctionExpr(rhs)) {
            d.isMethod = true;
            d.params.addAll(JsTsScan.extractParamsFromFn(rhs));
        } else {
            d.isMethod = false;
        }
        return d;
    }
    static JsTsExtractor.Decl parseTypeAlias(String head) {
        JsTsExtractor.Decl d = new JsTsExtractor.Decl();
        String t = head.replace('\n', ' ').replace('\r', ' ').trim();
        t = JsTsScan.stripExportPrefix(t, d);
        int p = JsTsSyntax.findWord(t, "type");
        if (p < 0) return null;
        // avoid `import type` already handled; here `type Name =`
        String before = t.substring(0, p).trim();
        if (before.contains("import")) return null;
        String after = t.substring(p + 4).trim();
        String name = JsTsSyntax.firstIdent(after);
        if (name.isEmpty()) return null;
        // must have = somewhere for alias
        if (JsTsSyntax.indexOfTop(after, '=') < 0) return null;
        d.typeKeyword = "type";
        d.name = name;
        return d;
    }
    static void bindParams(JsTsExtractor.Scope sc, JsTsExtractor.Decl d) {
        for (String p : d.params) {
            String[] kv = JsTsScan.splitTsParam(p);
            if (kv == null) continue;
            if (kv[0] != null && !"any".equals(kv[0]) && !"unknown".equals(kv[0])) {
                sc.vars.put(kv[1], JsTsSyntax.baseType(kv[0]));
            }
        }
    }
}
````

## template/.claude/df/repo-intel/JsTsEmit.java

````java
import java.util.ArrayList;
import java.util.List;

/**
 * Node emission for TypeScript and JavaScript declarations: top-level declarations, class
 * members, fields and enum members, with their containment edges and the export mapping the
 * resolver later chains re-exports through.
 */
final class JsTsEmit {

    private JsTsEmit() {}

    static JsTsExtractor.Scope emitMethod(Extractor.FileFacts f, String path, String fileLang, JsTsExtractor.Decl d, int line,
                             JsTsExtractor.Scope cur, Integer off, boolean testFile) {
        boolean ctor = "constructor".equals(d.name);
        String kind = ctor ? "constructor" : "method";
        String qn = cur.qname + "." + d.name;
        int arity = d.params.size();
        GraphModel.Node node = new GraphModel.Node(
                GraphModel.symbolId(fileLang, kind, path, qn, arity),
                kind, d.name, qn, fileLang, path);
        node.startLine = line;
        node.endLine = line;
        node.visibility = JsTsSyntax.visibility(d.modifiers);
        node.signature = d.name + "(" + String.join(", ", d.params) + ")"
                + (d.typeName != null ? " : " + d.typeName : "");
        if (d.modifiers.contains("static")) node.attrs.put("static", true);
        if (testFile) node.attrs.put("test", true);
        f.add(node);
        f.contains(cur.id, node.id, line);

        // parameter properties: constructor(private svc: CaseService)
        if (ctor) {
            for (String p : d.params) {
                String[] kv = JsTsScan.splitTsParam(p);
                if (kv == null) continue;
                if (kv.length >= 3 && kv[2] != null) {
                    // access-modifier parameter property -> field
                    JsTsExtractor.Decl fd = new JsTsExtractor.Decl();
                    fd.name = kv[1];
                    fd.typeName = kv[0];
                    fd.modifiers.add(kv[2]);
                    emitField(f, path, fileLang, fd, line, cur, testFile);
                }
                if (kv[0] != null && !"any".equals(kv[0]) && !"unknown".equals(kv[0])) {
                    // bound on method scope below
                }
            }
        }

        if (off == null) {
            // abstract / signature-only
            return null;
        }
        JsTsExtractor.Scope sc = new JsTsExtractor.Scope();
        sc.id = node.id;
        sc.qname = qn;
        sc.type = kind;
        sc.node = node;
        sc.parent = cur;
        JsTsDecl.bindParams(sc, d);
        // this -> enclosing class for receiverType lookups
        sc.vars.put("this", cur.qname);
        return sc;
    }

    static void emitField(Extractor.FileFacts f, String path, String fileLang, JsTsExtractor.Decl d, int line,
                           JsTsExtractor.Scope cur, boolean testFile) {
        String qn = cur.qname + "." + d.name;
        GraphModel.Node fn = new GraphModel.Node(
                GraphModel.symbolId(fileLang, "field", path, qn, -1),
                "field", d.name, qn, fileLang, path);
        fn.startLine = line;
        fn.endLine = line;
        fn.visibility = JsTsSyntax.visibility(d.modifiers);
        if (d.typeName != null) fn.signature = d.typeName + " " + d.name;
        if (testFile) fn.attrs.put("test", true);
        f.add(fn);
        f.contains(cur.id, fn.id, line);
        if (d.typeName != null && !"any".equals(d.typeName) && !"unknown".equals(d.typeName)) {
            cur.vars.put(d.name, JsTsSyntax.baseType(d.typeName));
        }
    }

    static GraphModel.Node emitTopDecl(Extractor.FileFacts f, String path, String fileLang, JsTsExtractor.Decl d, int line,
                                        JsTsExtractor.Scope cur, boolean testFile, boolean exportedOk) {
        if (d.name == null || d.name.isEmpty()) return null;
        String kind;
        int arity = -1;
        if (d.typeKeyword != null) {
            kind = switch (d.typeKeyword) {
                case "interface" -> "interface";
                case "enum" -> "enum";
                case "type" -> "type";
                default -> "class";
            };
        } else if (d.isMethod) {
            kind = "function";
            arity = d.params.size();
        } else {
            kind = "constant";
        }
        String qn = d.name;
        GraphModel.Node node = new GraphModel.Node(
                GraphModel.symbolId(fileLang, kind, path, qn, arity),
                kind, d.name, qn, fileLang, path);
        node.startLine = line;
        node.endLine = line;
        node.visibility = JsTsSyntax.visibility(d.modifiers);
        if (d.isMethod) node.signature = d.name + "(" + String.join(", ", d.params) + ")";
        if (testFile) node.attrs.put("test", true);
        f.add(node);
        if (JsTsSyntax.isTopLevel(cur)) f.defines(GraphModel.fileId(path), node.id, line);
        else if (cur != null && cur.id != null) f.contains(cur.id, node.id, line);

        if (exportedOk) {
            if (d.isExport) f.exports.put(d.name, node.id);
            if (d.isDefaultExport) f.exports.put("default", node.id);
        }
        return node;
    }

    static void emitEnumMembers(Extractor.FileFacts f, String path, String fileLang, String head,
                                 String rawHead, int line, JsTsExtractor.Scope cur) {
        for (String part : JsTsSyntax.splitTop(head, ',')) {
            String p = part.trim();
            if (p.isEmpty()) continue;
            // Name = value  or  Name
            String name = JsTsSyntax.firstIdent(p);
            if (name.isEmpty() || JsTsExtractor.MODIFIERS.contains(name)) continue;
            String qn = cur.qname + "." + name;
            GraphModel.Node c = new GraphModel.Node(
                    GraphModel.symbolId(fileLang, "constant", path, qn, -1),
                    "constant", name, qn, fileLang, path);
            c.startLine = line;
            c.endLine = line;
            c.visibility = "public";
            f.add(c);
            f.contains(cur.id, c.id, line);
        }
    }
}
````

# Language support

All languages share one extension and renderer. Structure and calls come from
the built-in source index, which reads every supported file's packages,
declarations, imports and call sites without a language server: TypeScript and
JavaScript through the official TypeScript syntax API, the other languages
through a fast declaration scanner. Calls are matched by name, the declared
types of parameters, locals and fields, imports, the package and supertypes; it
is not a compiler, so dynamic dispatch, reflection and same-name overloads can
be missing or point at an overridden declaration. Set `codebase.calls.resolver`
to `languageServer` to use the language extensions below for calls instead.

Program flow and Modules are built in for all 13 languages. For some languages an
installed tool makes Program flow more precise; the last column names it. Codebase
reads the current buffer, including unsaved changes; it does not run the analyzed
program, import its modules or invoke its build scripts.

Names, types and imports are matched only within one language family:
TypeScript with JavaScript, Java with Kotlin, C with C++, and every other
language alone. A `.h` file is read as C or C++ by its content. The call graph
does not read `tsconfig.json`: it takes an alias such as `@/util/date`, `~lib` or
`@acme/shared` for the only file whose path ends that way, with or without a `src`
folder. An alias that names a different path is found by Modules only, which
reads the configuration itself.

Go calls follow the rules of the language. A type or function of another package
is only found through the import that names it, and a variable that an inner block
declares again has its own type. A call of a method of an embedded type leads to
the type that declares it, and Structure shows embedded types behind the name, as
in `struct : Base`. Embedding is not inheritance, and the interfaces that a type
satisfies are not shown. Import paths follow the `go.mod` and
`go.work` files of the project, with `replace`, workspaces and `vendor` folders, so a
module can lie in a folder of any name and a library is never taken for a folder that
has the same name. A project without these files matches the end of an import path
with its folders. A method of an interface is connected with the methods of types
that have the same parameters.
Variables of a package and later results of a function, such as `b` in
`a, b := load()`, have no known type.

| Language | Editor IDs and closed-file suffixes | Calls with `codebase.calls.resolver` set to `languageServer` | Program flow |
| --- | --- | --- | --- |
| TypeScript / JavaScript | `typescript`, `typescriptreact`, `javascript`, `javascriptreact`; `.ts`, `.tsx`, `.mts`, `.cts`, `.js`, `.jsx`, `.mjs`, `.cjs` | Built-in TypeScript and JavaScript Language Features | Built in: the TypeScript compiler shipped with VS Code, with a bundled fallback |
| Python | `python`; `.py`, `.pyi`, `.pyw` | Pylance or basedpyright | Built in; more precise with CPython **3.10+**, standard-library `ast.parse` |
| Java | `java`; `.java` | Red Hat Java (`redhat.java`) | Built in; more precise with a full **JDK 21+**, `JavacTask.parse` |
| Kotlin | `kotlin`; `.kt`, `.kts` | Kotlin by JetBrains (`JetBrains.kotlin-server`) | Built in; more precise with the standalone Kotlin SDK, **tested with 2.2.21 and 2.5.0**, and JDK 21+, official PSI API |
| C | `c`; `.c`, `.h` | clangd or Microsoft C/C++ | Built in; more precise with an active clangd that advertises `astProvider` |
| C++ | `cpp`; `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh`, `.hxx`, `.ixx`, `.cppm`, `.inl` | clangd or Microsoft C/C++ | Built in; more precise with an active clangd that advertises `astProvider` |
| Rust | `rust`; `.rs` | rust-analyzer (`rust-lang.rust-analyzer`) | Built in; more precise with rust-analyzer's recognized `viewSyntaxTree` JSON schema |
| C# | `csharp`; `.cs`, `.csx` | C# (`ms-dotnettools.csharp`) | Built in; more precise with the **.NET SDK 8+**, official Roslyn syntax assemblies |
| Go | `go`; `.go` | Go (`golang.go`) with gopls | Built in; more precise with the **Go SDK 1.23+**, standard-library `go/parser` and `go/ast` |
| Dart | `dart`; `.dart` | Dart (`Dart-Code.dart-code`), with symbols and calls observed independently | Built in: bundled official analyzer **14.6.0**, compiled to JavaScript; no end-user Dart SDK |
| PHP | `php`; `.php`, `.phtml` | PHP Tools (`DEVSENSE.phptools-vscode`) or another installed public provider; capabilities observed independently | Built in; no other tool is used |
| Ruby | `ruby`; `.rb`, `.rake`, `.gemspec` | Ruby LSP (`Shopify.ruby-lsp`) or Solargraph (`castwide.solargraph`) for available symbols; call-hierarchy capability is separate | Built in: bundled official Prism **1.9.0** WebAssembly parser; no end-user Ruby runtime |
<!-- language-rows -->

Syntax tools and providers have different jobs. Python, Java, Kotlin, C# and Go
helpers can parse statements independently of a provider. The source index
and the inline **Show diagram** hints need neither; only `languageServer` calls
need the VS Code language extension. In that mode, finish its project setup and
indexing before refreshing calls.
The editor must also recognize the file's language mode. Codebase registers the
Kotlin mode for `.kt` and `.kts`, without a grammar, so Kotlin diagrams need no
other extension; install one for syntax colors. It registers no other language.
If a file opens as Plain Text, install its language support and select the
correct language mode before requesting flow.
Codebase reuses an active suggested provider or activates one installed candidate,
rather than starting competing alternatives together.
Dart and Ruby also parse statements independently through bundled official
parsers. Their syntax availability does not establish that an installed provider
can supply document symbols or calls. Ruby LSP or Solargraph being installed
must not be read as a call-hierarchy promise. Closed-file discovery uses the
suffixes above; special names such as `Gemfile` and `Rakefile` are not additional
closed-file patterns. An open buffer already recognized as Ruby still follows
its editor language mode.

## What Program flow represents

Program flow shows **static paths within the selected function**, rather than a
recording of a program run. The shared builder understands statement order,
condition branches and joins, loops, selection alternatives, abrupt completion,
handlers and cleanup. Frontends supply the constructs their syntax contains.

| Syntax family | Language-specific handling |
| --- | --- |
| Branches and loops | The condition of every decision and loop as written, up to 600 characters; a card shortens a long one and shows the rest when you point at it; while/do/for/iteration loops, initializers and updates; Ruby blocks of methods such as `each`, `times` and `map` as loops; literal truth facts come from syntax. A callback with a single expression stays in the condition, other callback bodies are shown as `{ … }` |
| Selection | Java/C/C++ switch fallthrough; nonfallthrough rule, match and when arms; Go's explicit fallthrough. Empty cases that fall through are drawn as one case with all its values. A `break` that only ends its case has no step; it stays visible where the case could otherwise fall through or a `finally` block runs first |
| Abrupt completion | Returns, explicit throws, break/continue and named targets; terminal paths do not connect to following statements. `goto` in C, C++, Go and C# is a visible step without its jump when the installed tool reads the file; [the built-in reader](#the-built-in-syntax-reader) draws forward jumps |
| Cleanup | try/handler/finally completions; Python loop/try else, with, Java resources, C# using and Go defer have language-specific handling and notices. A Java try-with-resources is one try step with its resource declarations, and a `synchronized` block is one labelled block |
| Nested declarations | Nested functions, methods and supported lambdas have separate targets; declaring them does not run their bodies |
| Unsupported or implicit behavior | Visible unsupported nodes and notices disclose summarized effects such as implicit exceptions, expression-level short circuit, scheduling, generators, dynamic dispatch, macro expansion and resource exception suppression |

Every language records each statement's enclosing construct and its place in it
(body, branch, handler, case or cleanup), so the same arrangement applies to all
of them: sequences are stacked, branch alternatives sit side by side, and loops,
try/catch/finally (or the language's handler and cleanup forms), switch, match
and when selections and labelled blocks are drawn as boxes around their bodies,
at any depth. Only break, continue, return and throw paths may cross other
connections. A flow whose nesting cannot be arranged uses the general
arrangement with a notice and keeps every statement. Call-site flow lists calls
without boxes.

**Show called flow** and the **Calls** sequence use the source index for every
language: a step's calls are matched to indexed functions as in the call graph,
and the called function's own flow is then built for that function's language. A
call the index cannot match, such as a library or dynamic call, cannot be shown
inside a step and is counted in the sequence's notice rather than drawn.

This is not whole-program execution, complete data flow or proof of reachability.
Read the diagram's notices. Syntax errors, unknown tree schemas and size/depth
limits must not silently become apparently complete detailed diagrams.

Dart functions, methods, constructors and closures have separate targets;
top-level/static initialization is not treated as a sequential entry flow.
Async/generator scheduling, implicit exceptions and expression effects retain
notices. Assertions, unsupported constructor/pattern forms and transfers to
switch-case labels remain opaque. Ruby methods and arrow lambdas are separate
targets, with syntax-directed branches, loops and rescue/else/ensure. Literal
blocks of iterating methods such as `each`, `times` and `map` are drawn as loops;
other call blocks, safe navigation, pattern matching, redo/retry/yield and
dynamic eval/catch/throw behavior remain opaque. An assignment such as
`@totals ||= orders.map { … }` is a decision, because the block runs only without
a value. Ruby `raise` and `fail` without a receiver are drawn as throws; a class
that overrides them is not recognized. Non-UTF-8 Ruby magic encodings are
rejected instead of guessing coordinates.

### The built-in syntax reader

For Python, Java, Kotlin, C#, Go, C, C++ and Rust, Codebase reads the flow with
its own syntax reader when the installed tool is missing or fails, or may not
run because the workspace is not trusted. PHP always uses it, and Dart when its
bundled parser cannot answer. While a tool is still starting, the built-in flow
appears first and is updated in place when the tool answers. A note in the
diagram says so.

The reader covers decisions, loops, `switch` and `match`, exception handling and
jumps with labels. It works from the text of the file alone, which has limits:

- It does not expand macros, and does not see functions that a macro defines.
- Where the branches of an `#if` open or close blocks differently, it reads only
  one of them.
- Lambdas and the methods of anonymous classes are part of their statement and
  have no flow of their own.
- A forward `goto` is drawn as a way out of the statements it skips. A backward
  `goto` and C#'s `goto case` are shown as a step without their target.
- Code it does not recognize or that is unfinished stays one plain step.

TypeScript, JavaScript and Ruby do not use this reader: their own parsers are
always available.

### Call-site flow

**Call-site flow** lists only the function's calls in source order, with separate
caller and callee links. It appears when `codebase.analysis.statementFlow` is off,
when the source exceeds 2 million characters, or when a Ruby file cannot be
parsed. It does not invent branches or returns; source order is not execution
order. Empty results do not prove that a function performs no work.

## Complexity

The source index records, for every function, method and constructor with a body,
one plus the decision points of its own body. Lambdas, closures and callbacks
count toward the function that contains them; named nested functions and methods
of nested classes count separately; module-level code and field initializers
count for no declaration. Words and operators inside strings and comments never
count. `default`, `else` and wildcard arms, nullable or generic `?` and C++
reference declarators (`T&& x`) are not decision points.

| Language | Counted from | Decision points |
| --- | --- | --- |
| TypeScript / JavaScript | Syntax tree | `if`, conditional `?:`, `for`, `for…in`, `for…of`, `while`, `do`, `case`, `catch`, `&&`, `\|\|`, `??`, `&&=`, `\|\|=`, `??=` (tokens when the bundled syntax is unavailable) |
| Java, C, C++ | Tokens | `if`, `for`, `while`, `case`, `catch` (Java, C++), `&&`, `\|\|`, ternary `?` |
| PHP | Tokens | `if`, `elseif`, `for`, `foreach`, `while`, `case`, `catch`, `&&`, `\|\|`, `and`, `or`, `??`, `?:`, ternary `?`, each non-default `match` arm |
| C# | Tokens | `if`, `for`, `foreach`, `while`, `case`, `catch`, `&&`, `\|\|`, `??`, each non-discard switch-expression arm |
| Kotlin | Tokens | `if`, `for`, `while`, `catch`, `&&`, `\|\|`, `?:`, each non-`else` `when` arm |
| Go | Tokens | `if`, `for`, `case` in `switch` and `select`, `&&`, `\|\|` |
| Rust | Tokens | `if`, `while`, `for`, `&&`, `\|\|`, each non-wildcard `match` arm |
| Dart | Tokens | `if`, `for`, `while`, `case`, `catch`, `&&`, `\|\|`, `??` |
| Python | Logical lines | `if`, `elif`, `for`, `while`, `except`, `and`, `or`, including comprehension and conditional-expression forms, and non-wildcard `case` |
| Ruby | Logical lines | `if`, `unless`, `elsif`, `while`, `until`, `for`, `when`, `rescue`, `&&`, `\|\|`, `and`, `or`, ternary `?` |

Token-based counting is a close approximation of the language's syntax; it is a
count of source paths, not a quality verdict.

## Local syntax tool setup

TypeScript/JavaScript, Dart and Ruby use bundled official syntax. Dart and Ruby
need no user SDK or runtime setting and can parse source in untrusted workspaces.
They run extension-owned parser code in a bounded local worker; source remains
data, and its imports, packages, initializers and programs are not executed or
resolved. A development Dart SDK is required to build the extension's parser,
separately from installing or using Codebase. PHP uses the built-in syntax reader
and has no SDK setting.

External helpers require a **trusted workspace**; an untrusted one never starts
them and uses the built-in syntax reader. Configure machine-scoped tool
settings on the extension host. For SSH, WSL or containers, use remote paths and
install the tools there. Choose trusted installations; Codebase does not select
project wrappers, workspace compiler plugins or build scripts as syntax backends.

| Setting | Value |
| --- | --- |
| `codebase.analysis.pythonPath` | CPython executable, 3.10+ |
| `codebase.analysis.javaPath` | Java executable from a full JDK 21+ |
| `codebase.analysis.kotlinHome` | Standalone Kotlin SDK home containing `lib/kotlin-compiler.jar`, tested with 2.2.21 and 2.5.0 |
| `codebase.analysis.dotnetPath` | dotnet executable with a .NET SDK 8+ |
| `codebase.analysis.goPath` | Go executable from an SDK 1.23+ |
| `codebase.analysis.statementFlow` | Resource-scoped boolean, default `true`; disable to list calls instead of statements in languages other than TypeScript and JavaScript |

An empty tool setting uses installed-tool discovery on the host. Codebase does
not download SDKs or language servers. Helper code and build inputs belong to
the extension; source travels as JSON over local stdin. Python uses isolated
mode with site initialization disabled. Java parses with annotation processing
disabled and never invokes analyze/generate. C# uses the SDK's Roslyn assemblies;
Go uses its standard library. Project restore or compilation is unnecessary.
Incompatible Kotlin PSI versions produce setup guidance and the built-in flow.

At most two helper children run, with sixteen queued requests, finite 30-second
analysis waiting/running deadlines, 8 MiB input/output and 64 KiB stderr budgets.
First preparation of an extension-owned compiled helper can take up to sixty
seconds; later requests reuse its source/tool-keyed artifact in extension storage.
Cancellation detaches a caller from shared helper preparation; its finite
build can continue for other requests. Cancellation of an analysis child,
timeout and runtime shutdown terminate the applicable owned process trees;
an actual slot remains occupied until the child closes. Runtime shutdown also
stops shared builds. Source and syntax limits fail explicitly rather than
silently clipping a diagram.

Bundled Dart/Ruby syntax has a separate worker owner: one actual worker, four
queued requests and a 30-second caller deadline. Input and output are explicitly
bounded: source has at most 2,000,000 UTF-16 code units, the URI 10,000
characters, and input/output messages 8 MiB. Cancellation, timeout and disposal
terminate the worker, and its actual lease remains occupied until exit. A
following request waits for that exit within its own deadline. Engine
old/young-generation and stack limits are 128 MiB, 32 MiB and 4 MiB; these
settings do not bound the entire extension process or all native/WebAssembly
memory. Unsupported constructs remain visible with exact source ranges and
notices. Parser/schema failures are disclosed and use the built-in syntax reader
for Dart or call-site flow for Ruby.

## Provider notes

- **Python:** Pylance (`ms-python.vscode-pylance`, with its Python dependency) or
  basedpyright (`detachhead.basedpyright`) resolves calls. Its selected project
  environment is separate from Codebase's trusted syntax-helper executable.
- **Java:** the source index groups types by their declared package and needs
  no Java extension. With `codebase.calls.resolver` set to `languageServer`,
  finish project import and use Standard mode for resolved calls.
  Lightweight mode is limited. The syntax helper needs a full JDK even when the
  provider launches with a bundled runtime.
- **Kotlin:** the language server supplies symbols/calls; the standalone SDK
  supplies PSI. Codebase does not access private server bundles. Scripts,
  multiplatform and project support depend on installed tool versions.
- **C/C++:** use one active service and configure compiler/build flags, such as
  compile_commands.json. clangd exposes its client and AST request publicly.
  Microsoft C/C++'s public API exposes no statement AST, so with cpptools alone
  Program flow comes from the built-in syntax reader. Implicit and expanded macro
  nodes may lack source ranges.
- **Rust:** the JSON tree request is a debug extension rather than a standard
  CFG API. Codebase checks recognized schemas and offsets against the buffer.
  Rust-looking string contents and opaque macro/token trees are excluded from
  executable flow. Unknown versions/schemas fall back to the built-in syntax
  reader with an explanation.
- **C# / Go:** configure C# or Go/gopls and wait for its index to resolve project
  symbols/calls. A working syntax helper does not replace that language service.
  C# `.csx` snapshots use Roslyn Script syntax mode; script declarations and
  top-level statements are parsed without resolving reference directives or
  executing the script. Available C# syntax depends on the installed SDK.
- **Dart:** wait for the installed Dart language service to index the project for
  symbols and resolved calls. Bundled statement parsing reads the unsaved string
  without running `pub get`, resolving imports or requiring the project's SDK.
- **PHP:** Program flow is built in and needs no provider. Provider symbols and
  calls depend on the installed service.
- **Ruby:** bundled Prism supplies statement syntax. Ruby LSP and Solargraph
  prerequisites belong to their respective language services; Codebase does not
  install them or assume they expose call hierarchy. Dynamic dispatch,
  metaprogramming and unsupported syntax retain explicit limitations.

Workspace discovery includes registered suffixes when files are closed and
respects custom file associations. The actual editor language chooses the
adapter. Included files remain visible when a provider is missing.

## Syntax tool references

[Python AST](https://docs.python.org/3.14/library/ast.html),
[JDK parsing](https://docs.oracle.com/en/java/javase/21/docs/api/jdk.compiler/com/sun/source/util/JavacTask.html),
[Kotlin Analysis API](https://github.com/Kotlin/analysis-api),
[clangd AST](https://clangd.llvm.org/extensions.html#ast),
[clangd extension API](https://github.com/clangd/vscode-clangd/blob/master/api/vscode-clangd.d.ts),
[rust-analyzer syntax](https://github.com/rust-lang/rust-analyzer/blob/master/docs/book/src/contributing/lsp-extensions.md#view-syntax-tree),
[Roslyn syntax](https://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/get-started/syntax-analysis),
[Go parser](https://pkg.go.dev/go/parser),
[Dart analyzer](https://pub.dev/packages/analyzer),
[Dart JavaScript compilation](https://dart.dev/tools/dart-compile#javascript-js)
and [Ruby Prism](https://ruby.github.io/prism/rb/docs/javascript_md.html).

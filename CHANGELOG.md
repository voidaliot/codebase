# Changelog

## Unreleased

## 0.17.0 (2026-12-23)

- All controls of a diagram are in one toolbar. It names the file and the function that are shown, and lets you choose others there. The row above the diagram and the status bar are gone, so the diagram has more room. **Review changes**, **Module review**, **Language health** and the new **Diagram details**, with counts and notes, open from the right end of the toolbar.
- **Sequence** shows how the parts of your program work together when a function runs. Choose modules, classes or functions as the vertical lines. Conditions, loops, error handling, callbacks and early returns are frames around the calls they decide on, named in their corner, every arrow shows its arguments, and calls that nobody waits for look different. It works in all 13 languages and replaces **Calls** in Program flow.
- Events, commands and messages now connect the code that sends them with the code that receives them, by name, constant or message type, in every language except Ruby. A sequence goes on in the receiver.
- Coding agents can show you a diagram: a sequence, a program flow, the calls around a function, a structure, or the folders of a project. Clients with support for MCP Apps show it in the chat. In every other client the agent gives you a link that opens the live diagram in your editor, or a page for your browser.
- Coding agents get answers that lists of callers do not give: what happens when a function runs and under which conditions, who receives a message, how folders depend on each other, and what a change brings with it, such as a new dependency, a broken module rule or a file that usually changes too.
- Agents on the same project share one index. It is in memory once, and a second agent has its first answer at once.
- Go imports follow `go.mod`, `go.work`, `replace` and `vendor`. Modules in folders with other names are connected, and a library is no longer taken for a folder with the same name.
- TypeScript calls after an `instanceof` check and calls of functions in object literals lead to their declaration, and methods of a Go interface are connected only with types that have the same parameters.
- With calls from language servers, a workspace opened through a symbolic link no longer shows calls that lead back into it from a package as calls to files outside of it.
- The source index of each workspace is read once again after this update.

## 0.16.0 (2026-12-23)

- Lines are long, soft curves that keep clear of cards and frame titles. Texts sit on their own line, clear of cards and other texts; one without room appears when you point at its line. Exported images look the same.
- The canvas fills the whole panel up to its edges. Large diagrams open at a readable size where reading starts, such as the first step of a flow or a declaration of the shown file. Fit still shows the entire diagram.
- Call graphs and Modules draw a line stronger the more calls or imports it stands for, and in busy diagrams the weaker lines step back. Cards without connections stand below the map.
- Open folders are frames around their files, and closing one keeps it in place on the screen. **Expand one level** opens a large workspace step by step, the smallest groups first. **Collapse entire hierarchy** keeps the outermost group open instead of leaving a single card.
- Selecting a diagram element highlights its outgoing connections in red and incoming connections in blue. Different strokes and arrowheads distinguish their directions in both diagram detail and overview.
- Modules opens the largest folders first, as far as the map stays readable. Structure of a small workspace opens with its files, and Program flow of a workspace lists functions the same way, each with a button that opens its flow.
- Cards no longer repeat the class or file that the frame around them names, so signatures have room.
- Program flow shows decisions, loops, cases, exception handling and jumps in all 13 languages without installing any tools. PHP now has statement flow too. Installed language tools make the flow of Python, Java, Kotlin, C#, Go, C, C++ and Rust more precise.
- While a language tool is still starting, Program flow shows a first diagram and then updates it in place. If a tool is missing or fails, one note says why and what gives a more precise result, and so does **Language health**.
- Decisions in Program flow are wide shapes with room for several lines of text, and the outcomes stand on their lines in two colours. The main path runs straight down, and a short `return`, `break` or `continue` stands beside its decision.
- Every decision and loop shows its condition in the form of its language, and never the statements inside it. Point at a step to read a long condition in full, up to 600 characters. Short callbacks such as `orders.some(order => order.vip)` stay readable.
- `switch` flows are shorter: a `break` that only ends its case has no step, and empty cases that share statements are drawn as one case.
- Program flow opens the function at the cursor, also from the start of its first line, or the nearest function when the file only declares things there. Choose any function of the file from the list above the diagram.
- Labelled jumps in Rust, `throw` in C++ and `raise` in Ruby lead where the program continues. Ruby blocks such as `each` and `times` are drawn as loops.
- Modules shows imports, cycles and dependency rules for every supported language, not only TypeScript and JavaScript. Imports from outside the workspace appear once per package instead of once per imported name.
- Call graphs find more calls: on loop elements, on the result of another call, in interpolated strings, to JSX components and through path aliases and packages of the same repository, such as `@/util/date` or `@acme/shared`. A function that calls itself has a loop.
- Calls also reach their target through `super()` and `base`, `Outer.this` in Java and Kotlin, `super::` in Rust, named constructors in Dart, Ruby modules opened in several files and C# partial classes. With two copies of a library in a workspace, a call leads to the closest one.
- Functions and packages of unrelated languages that share a name are no longer connected or merged.
- Diagrams no longer connect a call to a function that only has the same name in another file. Parameters, local functions and variables hide equal names elsewhere, and a name of another TypeScript, JavaScript, Python, Rust or Dart file counts only if it is imported.
- A type imported from a package, such as `vscode.Position`, is no longer mistaken for a class of the project with the same name.
- More calls are found: in default values of parameters and in decorators, to functions declared inside functions, through `require` and `await import`, and on constants, destructured fields and callback parameters whose type the source states.
- Calls in Go lead to the right declaration far more often. Codebase follows types of other packages, variables that an inner block declares again, type switches and type assertions, and methods of embedded types. Go structs and interfaces show the types they embed.
- Structure lists enum constants, every variable of a shared declaration, PHP constructor properties, Ruby attributes and fields set in JavaScript constructors. Fields show their type as written, and C++ headers named `.h` show their classes.
- Kotlin files are recognized without another extension. Precise Kotlin program flow works with Kotlin 2.5.0 while retaining support for 2.2.21.
- Workspace analysis skips hidden files and folders and everything matched by `.gitignore`. Use `codebase.files` to ignore additional paths or parse only selected paths per project.
- A command on a file without diagram support says so in the panel instead of leaving another file's diagram on screen, and offers the whole workspace. **Whole workspace** is also the first entry of the file list. File commands open the workspace diagram when no editor is open, and use the file in the editor area while an Output channel has the focus. Changing a file's language mode updates its diagram.
- Large workspaces show their complete diagram much sooner, on the first read and when they are opened again. While files are read the first time, the diagram grows and the button below it shows how many have been read.
- Workspaces whose files pass many names on, such as Rust crates with a prelude, no longer keep the editor busy for minutes or run it out of memory.
- Closing a window during or soon after the first read keeps what has been read, so the next start does not read those files again.
- Coding agents can use the source index with the editor closed. Eight read-only MCP tools find declarations, read source, follow callers and callees, compare changes with a commit and collect context for a task, in every supported language and with file and line references. Every answer follows the files as they are saved, and most take less than a tenth of a second even in projects with ten thousand files.
- For TypeScript and JavaScript, coding agents also get the references, implementations and definitions of a name from the compiler. Uses that depend on installed packages are listed separately as unresolved.
- Long lists for coding agents can be read to the end page by page, every call can have a time limit, and the status says which relations each language has. Answers say where callers may be missing.
- **Codebase: Connect Coding Agent** can install a small plugin for Claude Code or Codex. It connects the tools for all your projects and adds short guidance on when to use them. The command also copies the setup of the tools alone for Claude Code, Codex or another agent, or writes a project configuration file after you confirm it. Recent versions of VS Code find the tools by themselves.
- A bundled discovery command searches saved files from any shell. It follows a TypeScript or JavaScript export through renamed imports, re-exports and path aliases to its calls and possible tests.
- The command in the editor toolbar and the Explorer is now called **Codebase: Open File Diagrams**. Settings are grouped into Diagrams, Files and index, Program flow tools, and Calls from language servers.
- New files appear in diagrams at once even while the workspace is being listed, and renaming, moving or deleting a folder with a dot in its name, such as `Acme.Core`, updates them. Methods of a Go or Rust type that you rename stay in workspace diagrams.
- A Codebase command keeps a visible panel in its editor group. A diagram that is shown whole stays whole when the panel changes its size, until you move the view.
- With calls from language servers, larger TypeScript projects are resolved quickly inside the extension: the limit of text per project is 20 instead of 16 MiB.
- With calls from language servers, an edit no longer drops the calls between files of different TypeScript projects or the module-level calls of the edited file.
- Diagrams stay live after you close and reopen their source file, and a chosen function stays selected after a refresh. Changes on disk are picked up even when file size and modification time match.
- Methods named like a keyword of another language, such as `delete` or `lock` in Java and `assert` in Go, are listed and their calls are linked.
- Kotlin members after a nullable type, classes with an annotated constructor, `fun interface` and calls in expression bodies are complete. So are Go functions with `struct{}` or `interface{}` types, C++ constructors with braces in their initializers, C++ types with attributes, C# members written with `=>`, and Dart raw strings, older typedefs and unnamed extensions. Dart constructors written without the class name, such as `new(…)`, and those named like `Store.internal` are listed, and a constructor keeps its body when its initializers contain lambdas, casts or `switch` expressions.
- Functions after file-level blocks, macros, C++ operators, template defaults and multi-line PHP or Rust strings are no longer missing from diagrams. Ruby classes keep their methods after a setter such as `def name=(value)`.
- Precise program flow works for C files with several declarations, Rust files with Windows line endings and unfinished Go code. Java and Kotlin flows show umlauts and other non-ASCII text correctly on every system. Dart and Ruby flows no longer turn into a list of calls right after a cancelled analysis.
- On Windows, newly indexed files stay under their workspace folders and match module dependency rules even when drive letter casing differs.
- The source index of each workspace is read once again after this update.

## 0.15.1 (2026-12-08)

- Large saved indexes respect the workspace limits. Files that grow past the source limit no longer leave stale symbols in diagrams.

## 0.15.0 (2026-11-21)

- Diagrams follow your edits as you type, including function flow: no loading screen, and your selection, zoom, scroll position, expanded groups and open panels stay in place. Changed items are briefly highlighted, with a static outline when reduced motion is on.
- Adding, renaming or removing declarations, or changing imports and base types, now updates only the affected files instead of re-reading the workspace.
- File diagrams open at once from the file itself while the workspace is still being read, and calls to other files fill in automatically.
- Large workspaces open and stay responsive: files are first read in the background without pausing the editor, saving the index rewrites only the changed part, and workspace diagrams load only the levels you see. A file picker listing thousands of files no longer slows opening diagrams. Expanding, searching and focusing use the complete index; when a request would show too many items at once, a message explains it and suggests searching or expanding a smaller group. JSON export still contains everything.
- Program flow shows loops, try/catch/finally and switch statements as boxes around their bodies, places if/else branches side by side and keeps connections off the cards; only break, continue, return and throw paths may cross other lines. Collapse a box to a single card.
- Structure shows members as rows inside their class or file, in source order, instead of one long row of cards.
- Call graphs are arranged in layers grouped by class and file and wrapped to the panel, with far fewer crossing lines.
- Show a called function's flow inside the calling step, or open it as its own diagram.
- Program flow can show a function's call sequence, with one lifeline per class or file, up to the configured call depth.
- Functions show their complexity on Structure and call graph cards, member rows and in Properties: a count of decision points, not a verdict.
- The Modules view updates as you edit imports and keeps applying your dependency rules.
- After updating, each workspace's source index is read once again in the new format. A committed `.codebase/index.json` from an earlier version is ignored until a trusted workspace with `codebase.index.location` set to `repository` rewrites it; until it is recommitted, a fresh clone reads every file once.
- Saving a view or moving through history explains a diagram too large to save, or a view that cannot be stored, instead of asking you to wait for the layout.
- Fixed: a view saved or a history step taken while the diagram is still moving to a selected item keeps the position it moves to.
- Fixed: adding or removing a nested workspace folder now moves its files to the folder that owns them.
- Fixed: generated files excluded with `files.exclude` `when` conditions stay excluded whatever order a branch switch reports them in.
- Fixed: closing a file without saving right after it changed on disk, or clearing the index cache while a window is still restoring it, no longer leaves older facts in diagrams.

## 0.14.0 (2026-11-08)

- Build call graphs faster for types that share inherited members, avoiding repeated searches through the same inheritance paths.
- Keep cross-file calls current after changing imports. Filesystem refreshes now preserve newer unsaved edits and respect buffers closed with discarded changes.
- Respect the configured node limit when a file contains many functions, with a notice when its call graph is limited.

## 0.13.0 (2026-10-30)

- Keep workspace calls current after closing and reopening source editors, and resolve files against their nearest workspace folder when workspace roots are nested. Reduce retained memory when every TypeScript call project exceeds indexing limits.
- Refreshing or clearing the local index while it is loading now keeps discarded results from returning. Invalid cache files no longer discard newly indexed results.
- Keep workspace diagrams up to date when the workspace folder or one of its parent folders has a name such as `build`, `dist` or `node_modules`. Exclusions still apply to files inside the workspace.
- The Codebase sidebar is now a **Source index** of your code rather than a copy of the folder tree: Java, Kotlin, C#, PHP and C++ types appear under their package or namespace (no more `src/main/java` folders), Go methods appear inside their type, Rust `impl` blocks and C++ out-of-line definitions are merged into their type, and TypeScript, JavaScript, Python and other modules appear under their directory. Only supported source files are listed, and workspace diagrams, including Modules, no longer show other files. Files matched by `codebase.exclude`, `files.exclude` or `search.exclude` stay out of the index even when they are opened, edited or changed on disk; their own Structure diagram still opens.
- Structure and call graphs are built from that index inside the extension, without waiting for a language server, so large Java projects open in seconds instead of waiting for project import and thousands of call-hierarchy requests. Calls are matched by name, declared types, fields, parameters, imports and supertypes. Set `codebase.calls.resolver` to `languageServer` to ask your language extensions for every call instead, as before.
- No more loading screens when you switch files or views: file and workspace structure and call graphs appear as soon as they are laid out, the diagram follows the active editor at once, and an unchanged diagram keeps its layout while you edit other files.
- The index is saved between sessions and only changed files are read again, so the sidebar and diagrams appear immediately after reopening a window. Set `codebase.index.location` to `repository` to keep it in `.codebase/index.json` and commit it, so a fresh clone opens with a ready index.
- When a language's detailed statement flow is unavailable, for example Java without a JDK, Program flow lists the function's calls from the index instead of asking the language server.
- Edits show up in the diagram almost instantly, about a tenth of a second after you stop typing instead of seconds later: a change inside function bodies updates only that file's calls, and the diagram keeps its nodes because they no longer depend on line numbers. Adding, removing or renaming declarations in a very large workspace can still take a moment.
- Inline **Show diagram** links appear as soon as a file opens, for every language, without waiting for a language server.
- Diagram connections are curved by default. Set `codebase.diagram.edgeStyle` to `orthogonal` for the previous right-angled style; image export uses the selected style.

## 0.12.0 (2026-10-28)

- The Workspace browser now lists only source files, classes, type aliases, functions and the folders containing them, so each row opens a useful diagram. Its message counts the hidden files and declarations, and **Show All Items** in the view title lists everything again; the choice is remembered per workspace. Diagrams and export still include every file. TypeScript type aliases now show their own kind; a pin or saved view anchored on a type alias from an earlier version reports it as missing once and can be pinned again.
- Workspace call graphs finish sooner: call-site lookups now run only for module-level code, because calls inside functions are already found through their declarations. The new `codebase.calls.scope` setting can skip caller lookups; that call graph is marked partial and misses calls made through an interface or base type.
- After an edit, workspace diagrams re-read only the changed files and the call graph re-queries only them, keeping unchanged files' calls. Use refresh to re-read every file, for example to update inferred types shown next to declarations in other files.
- The Workspace browser lists workspace files immediately and fills in classes and functions as each file is read, with progress in its message and a stop action in the view title. Workspace call graphs show the workspace structure while calls are resolved, with a status strip that can cancel, instead of an empty canvas.
- Workspace call graphs resolve the calls of TypeScript and JavaScript files listed by a `tsconfig.json` or `jsconfig.json` inside the extension, with the TypeScript version that ships with VS Code, instead of one language-feature request per declaration, so they finish sooner. Files outside every such project are resolved too, together per workspace folder with VS Code's default options for such files, which finds their calls even while they are closed. A project whose files, including the declarations it reads, exceed 3,000 files or 16 MiB, or that would take the projects together beyond 48 MiB, uses the TypeScript language features instead, with a notice, which keeps the extension's memory and pauses bounded. Other languages still use their language extensions; set `codebase.calls.typescriptResolver` to `provider` to use the TypeScript language features for every file. Changing a `tsconfig.json` or `jsconfig.json` now re-reads every file's calls.
- TypeScript and JavaScript call indexing reuses unchanged compiler state between queries, reducing repeated project scans. Refresh retries projects that previously exceeded indexing limits, and provider fallback remains explained even when every project exceeds a limit.
- Call counts no longer count a method or library call twice when it is found from both the caller and the callee.
- Reopening a window reuses the declarations and call results of unchanged files from a local index kept in the extension's storage (no source text), so the workspace browser, structure and call graph fill in much sooner; files that changed, or whose calls reach a changed library file, are read again. It is ignored after a language extension or Codebase update. Use **Codebase: Clear Local Index Cache** to delete it.
- Bulk file changes, such as switching branches, now trigger one workspace refresh instead of one per changed file.

## 0.11.0 (2026-10-27)

- File diagrams no longer start hidden workspace indexing; the visible browser leaves provider capacity available for file requests. Keep explicit file-opening requests active when the previous diagram refreshes in the background.
- Reuse bounded workspace and syntax caches across diagram close/reopen, and revalidate retained sidebar declarations using only their source file.

## 0.10.0 (2026-10-26)

- Keep the toolbar on one row in narrow panels by showing diagram icons, with horizontal scrolling when needed. Simplify separators between the bottom control groups.
- Show the current zoom below the controls and click it to reset to 100%. Arrange nodes automatically without changing pan or zoom; Fit remains a separate action.
- Center condition labels within their decision diamonds, including labels that open source.

## 0.9.1 (2026-10-26)

- Keep restored and newly selected symbols synchronized with the sidebar while workspace indexing is in progress, without replacing a newer navigation choice.

## 0.9.0 (2026-10-25)

- Keep loop exits and return paths clear of intermediate branches, with separate return lanes and consistent routing in diagrams and image exports. Fit includes the outer paths, and dragging a node updates its connections.
- Navigate search matches with Enter, Shift+Enter or next/previous controls without leaving the diagram. Clear empty search results directly, and use arrow, Home and End keys on the view tabs.
- Preserve expanded sidebar declarations after source edits move them. Clicking a retained workspace item refreshes its target when needed, including with automatic refresh disabled.
- Retry failed connection routing without losing dragged positions. Keep dimmed edge labels and exported flow guards consistent, and prevent Unicode symbol identifiers from reusing another diagram's cached layout.

## 0.8.0 (2026-10-25)

- Browse the complete workspace from the Codebase Activity Bar icon. Open file, declaration and function diagrams directly from the sidebar while retaining expanded branches and following diagram selection.
- Use one compact toolbar for diagram types, file selection, symbol search, refresh and export, with zoom and layout controls together at the bottom of the canvas.
- Restore function flow through saved views and history without collapsing its body, and keep the sidebar selection on the restored function.

## 0.7.1 (2026-10-24)

- Preserve JSX branches and function targets in React-mode untitled files and custom file associations.
- Keep focused Structure diagrams and baselines distinct from whole-file views. Previously captured focused Structure baselines need a fresh capture.
- Retain manual node positions when expanding or refreshing, and center hidden findings after revealing them.
- Report changed call counts accurately in baseline comparisons and keep large workspace indexing and comparisons more responsive to cancellation.

## 0.7.0 (2026-10-23)

- Follow the refreshed installation and language guides, with full-size screenshots of workspace structure, calls and function flow.
- Find documentation, screenshots and issue reporting in the public Codebase repository.
- Use the Freeware License for personal, educational and commercial use; modification and redistribution of the extension are restricted. Third-party licenses are unchanged.

## 0.6.0 (2026-10-23)

- Use the new Marketplace artwork and a matching circular code symbol in the diagram header, diagram tabs and editor toolbar.
- Open the current file's diagrams with the **Codebase: Open Diagrams** editor toolbar action.
- Rename the extension listing to **Aliot Codebase**.

## 0.5.0 (2026-10-22)

### Languages and program flow

- Explore Python, Rust, Kotlin, Java, C, C++, C#, Go, Dart, Ruby and PHP alongside TypeScript and JavaScript, using installed language extensions for structure and calls.
- Inspect statement flow for Python, Java, Kotlin, C, C++, Rust, C# and Go when the required syntax tools are installed. Dart and Ruby statement flow works without an additional SDK.
- See assignments, conditions, loops, alternatives and early exits, including in functions with no calls. When statement flow is unavailable, diagrams explain the limitation and show reported call sites where available.
- Check language health for structure, calls, statement flow and imports, with setup guidance for missing tools.
- Open a declaration's diagram from its inline **Show diagram** link. Functions open their flow; classes and types open their structure. Disable these links with `codebase.codeLens.enabled`.

### Workspace exploration and review

- Explore discovered callers, callees and directed call paths, with source navigation and explicit search limits.
- Inspect TypeScript and JavaScript module dependencies, import cycles and configured forbidden import boundaries in the **Modules** view.
- Review current and unsaved source against a local Git commit, or compare a diagram with a captured baseline. Removed items remain available for read-only review, with comparison limits explained.
- Save named workspace views, pin symbols and move through diagram history while preserving layout, search and selection.
- Export the complete included graph as JSON, or the visible diagram or current viewport as SVG and PNG.
- Use a consistent directed Tree layout, with expandable hierarchy for large workspaces.

### Usability and reliability

- Refresh workspaces more efficiently by reusing unchanged analysis, with visible progress, elapsed time and reuse information.
- Open source in the requested editor and keep diagram context during navigation, including unsaved edits.
- Preserve the completed diagram when another navigation action interrupts an inline request.
- Follow the illustrated user guide for exploration, architecture review, source changes, saved views, exports, commands and settings.

## 0.1.0 (2026-10-17)

First public release, consolidating the unpublished development builds.

- Explore complete TypeScript and JavaScript workspaces with structure, call graph, and per-function program-flow diagrams.
- Expand or collapse folders, files, and classes; search the complete model and export diagrams with source locations.
- Open source at the exact line with a single click while preserving diagram context.
- Choose directed Tree or evenly spread Network layouts, with background layout and lightweight large-workspace overviews.
- Follow unsaved edits and use compact light/dark diagram styling shared with Aliot's tools.
- Keep large-workspace diagrams complete and responsive, including when language tools stall or diagrams are repeatedly closed and reopened.

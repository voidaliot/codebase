# Codebase user guide

Use Codebase to understand a service, investigate a refactor and review source or dependency changes inside VS Code. Start with a workspace overview, follow a declaration into its file or function, and export the relevant diagram for your team's existing review and documentation process.

This guide covers **Aliot Codebase 0.16.0**.

The pictures show this version in VS Code with a small sample project, an order platform written in TypeScript, Python and Go. Colors follow your own theme.

## Install and open your first workspace

Codebase runs in desktop VS Code 1.96 or newer and remote Node extension hosts. Open **Extensions**, search for **Aliot Codebase** by **voidaliot**, and install it.

If you have a VSIX supplied by the publisher, use **Extensions: Install from VSIX…**, or:

```sh
code --install-extension codebase-vsc-ext-0.16.0.vsix
```

Open a folder or multi-root workspace, then:

1. Open the **Codebase** icon in the Activity Bar to browse the workspace.
2. Expand a folder, file or class and select a row to open its diagram. A function opens its own flow directly.
3. Choose the diagram view type, or search its symbols. Select a diagram symbol or use a sidebar row's **Open Source** action to open its exact source range.
4. Open **Language health** at the right end of the toolbar to inspect the workspace's language capabilities.
5. Read any **notes** beside it before interpreting missing relationships or a limited diagram.

For a single file, run **Codebase: Open File Diagrams**, use the editor title diagram icon, or choose a Codebase action from the editor or Explorer context menu. A supported declaration's inline **Show diagram** link opens its own diagram: functions and methods open flow; classes and types open focused structure. The clicked declaration determines the target even when the caret is elsewhere.

If a file has no diagram support, the panel says so, names its language mode and offers **Show the whole workspace**. Changing the language mode of the shown file updates its diagram. Without an open editor, file commands open the workspace diagram, or keep the shown file in a window without a folder. When the panel has the focus, they apply to the file it shows. When an Output channel has the focus, they apply to the file in the editor area.

![Workspace structure with three open folders, their classes with attributes and operations, the source index and the properties of a selected method](images/01-workspace-structure.png)

*The **Source index** on the left, the workspace diagram with three folders and a class of each opened, and the **Properties** of the method `submit`.*

## Connect a coding agent

Codebase can give a coding agent the same source index the diagrams use, in every supported language. The agent asks for declarations, callers or the effect of a change and gets short answers with file and line. The tools only read, and they work with VS Code closed.

In a trusted workspace, run **Codebase: Connect Coding Agent** and choose your agent:

- **Claude Code plugin** or **Codex plugin** copies the commands that install a small local plugin. It gives the agent the tools in all your projects, with short guidance on when to use them and when a text search is better. Run the commands in a terminal and start a new session.
- **Claude Code** copies a command that adds only the tools, for this project. Run it in a terminal opened in the project.
- **Codex** copies a command that adds only the tools, for all your projects.
- **Other agents** copies a JSON configuration for this project. Add it to the MCP servers of the agent.
- **Claude Code: .mcp.json** or **Codex: .codex/config.toml** writes the project configuration file. Codebase shows the path and the change first and writes only after you confirm. The file contains paths of this computer, so keep it out of version control.

Recent versions of VS Code find the server by themselves in trusted workspaces. Look for Codebase under **MCP: List Servers**.

The copied setup points to a small start file in the extension's storage, so it keeps working after an update. Restart a running agent session after you update the extension. Agents use Node.js 20 or newer from your PATH, or the editor's own runtime if there is none.

### The plugins

The plugin is a small directory in the extension's storage. It is written when you choose it and holds no program: it starts the same service as the other entries. To use it in Claude Code for one project only, add `--scope local` to the second command and run it in that project. If your version of Codex has no `codex plugin add`, use **Codex** instead.

After an update of the extension both clients start the new version. Current versions of Claude Code also read the new guidance by themselves. Codex and older versions of Claude Code keep a copy of the guidance. For Codex, choose **Codex plugin** again and run the commands to renew it.

Use one connection for each agent. If you added the tools before, remove that entry; for Claude Code, run the command in that project:

```sh
claude mcp remove codebase
codex mcp remove codebase
```

To remove the plugin instead (add `--scope local` to the first command if you installed it for one project):

```sh
claude plugin uninstall codebase@aliot-codebase
claude plugin marketplace remove aliot-codebase
codex plugin remove codebase@aliot-codebase
codex plugin marketplace remove aliot-codebase
```

If you use two editors, such as VS Code and VS Code Insiders, install the plugin from one of them. Codex asks you to remove the first one before it accepts another.

### The tools

| Tool | Answers |
| --- | --- |
| `status` | What is indexed, what is left out and why, which relations each language has, and a digest of the files |
| `search` | Declarations by name, files by name or path, literal text |
| `inspect` | Signature, comment, members and number of callers |
| `read` | Current source of a declaration or of lines, with a content hash |
| `relations` | Direct callers, callees, members, bases, subtypes or imports. For TypeScript and JavaScript also references, implementations and definitions |
| `trace` | Everything that reaches a declaration, or a call path between two |
| `sequence` | What happens when a function runs: its calls and theirs in order, inside the conditions, loops and early exits around them |
| `changes` | Declarations changed since a commit, and callers in unchanged files. Submodules are named, not compared |
| `context` | Source related to a task, within a size limit |
| `show` | A diagram for you: a sequence, a program flow, the calls around a function, a structure, or the folders and their dependencies |

These answers go beyond a list of callers:

- **Conditions.** `sequence` and `trace` with `to` say under which conditions a call is made, such as `order.status !== 'paid'`. The agent does not have to read every function on the way.
- **Messages.** `relations` with `kind=messages` connects code that no call connects: who receives an event, a command or a message, and who sends it. [Messages between modules](#messages-between-modules) says what is recognized.
- **Folders.** `inspect` with a folder, or `.` for the project, lists the folders it uses and is used by, import cycles and broken [module rules](#review-module-boundaries).
- **What a change brings with it.** `changes` names dependencies between folders that are new since the commit, module rules that the change breaks, and files that changed in most of the earlier commits with the same files, such as a test or a document. The counts say how strong that pattern is; it is no proof that something is missing.

### Let an agent show you the code

Ask how something works, for example "show me what happens when an order is submitted". The agent can answer with a diagram that is drawn from the current source, in the same form as in the panel.

![The page an agent opens: a sequence between two files with its loop, its cases and the cleanup](images/12-agent-diagram.png)

*A diagram from an agent: how a paid order is reserved and shipped. In a client that shows it in the chat, **Modules**, **Classes** and **Functions** change what the vertical lines stand for.*

- Clients that support MCP Apps show the diagram inside the chat. Pointing at a card shows its place in the source, and a click opens it in your editor.
- Every answer also has a link. **Open in editor** shows the live diagram in the Codebase panel. The project has to be open there, and a link only chooses a diagram: it never changes a file or a setting.
- In a terminal the agent can open the same picture as a page in your browser. The page is one file in the cache directory of Codebase, loads nothing from the internet and stays until 40 newer ones exist.

The agent gets only a short description of the diagram, not the picture. For a document or a pull request, ask it for the sequence as Mermaid text.

### What the index contains

The index reads saved files. It leaves out hidden files, files matched by `.gitignore`, links and files over 4 MiB. Linked Git worktrees of a repository inside the project are left out too, because they hold the same files again. It also follows `codebase.files`, `codebase.exclude`, `files.exclude` and `search.exclude` in the project's `.vscode/settings.json`, but it does not know your user settings. If that file has a syntax error or is a link, if `codebase.files` in it is invalid, or if its file rules have more than 2,000 patterns, no file is included and `status` says so. It indexes up to 20,000 files or 256 MiB, and every answer says when a limit was reached.

Before each answer Codebase looks at all files again, so an edit you have just saved is part of the next answer. This takes a few milliseconds in a small project and about 0.05 seconds with ten thousand files on a local disk. A search for literal text reads every file and takes longer.

A question waits up to 25 seconds for the index and then has 30 seconds for its answer. With `timeout_ms`, from 100 to 120,000, the agent sets one limit for both. While a larger project is still being read, the answer is `INDEX_BUILDING` with its progress. An answer that takes longer than its limit is `TIME_LIMIT`, and `BUSY` means that other calls used up the time. Text search returns what it has found so far, normally after 3 seconds, and goes on with a cursor. `status` answers after one second at the latest unless you give it more time.

Facts about your files, such as names and positions, are kept in the cache directory of your system under `aliot-codebase`, never in the project. The facts of a project you have not used for 30 days are removed. **Clear Local Index Cache** does not touch this directory, but you can delete it at any time. The service uses no network and runs no project code.

### Long lists

A list ends at `limit`, at most 100 items, or at about 32 KB. `omitted` says how many items are missing, and `next_cursor` leads to them: repeat the call with the same arguments and `cursor` set to that value. Only `limit` and `timeout_ms` may differ. A cursor also works after a restart, in another session and in the shell, as long as the saved files are the same. After a change the answer is `SNAPSHOT_EXPIRED`, and you start again without the cursor.

Text search shows up to five lines per file. `more_lines` says how many more there are, and a search with `path` set to that file shows all of them. `changes` compares 300 files at a time and continues with a cursor.

### Several agents and your editor

Each project directory has its own index, also when two Git worktrees are at the same commit. `status` names the directory and a `digest` of the indexed files. Two agents with the same digest see the same files. Agents always see saved files. Text you have not saved shows in your diagrams only.

Your agents on the same project share one index: the first one starts it, the others find it warm, and it needs its memory only once. It ends five minutes after the last agent left. If it fails, the next question starts it again. Only programs of your user can reach it. Start the server with `--own`, or set `CODEBASE_SHARED=off`, to give an agent an index of its own. On Windows, some apps from the Microsoft Store share an index only among themselves, not with agents in a terminal.

### What an answer means

Callers and callees are read from syntax. `candidate` means several possible targets or only a matching name. `unresolved` calls have no known target: library calls, dynamic calls or, in a list of callers, calls of the same name that the rules of the language allow. `unresolved_callers` counts these. In `trace`, `unresolved_callers_of` names later steps that have such calls, because callers and tests can be missing there. `called_through` names methods of a base or interface that something calls, because these calls can run the method too. A function passed as a value, such as a callback, is not a call. No callers is not proof that code is unused.

C has no bases and subtypes in the index. For Go they are the embedded types, not the interfaces that a type satisfies. A relation that a language does not have is answered with `UNSUPPORTED`, never with an empty list. `changes` needs Git, and a repository that Git accepts as yours.

### References, implementations and definitions

For TypeScript and JavaScript, `relations` also answers with the packaged TypeScript compiler. It reads the same saved files as the index and the `tsconfig.json`, `jsconfig.json` and `package.json` files of the project.

- `kind=references` lists every use of a declaration: imports, exports, calls, writes, uses as a type, reads and other declarations. For a file it lists the files that import it. `of` names the base or other implementation that a use is bound to.
- `kind=implementations` lists what implements an interface or an abstract member, and what overrides a method.
- `kind=definitions` with a place such as `src/a.ts:12` says where each name on that line is defined.

The symbol can be a place: `src/a.ts:12` means what is declared on that line, and `src/a.ts:12:8` means the name at that column. This also works for constants and variables, which `search` does not list as symbols. `read` returns the lines around such a place.

Installed packages are not read. A use whose type depends on one cannot be bound, so places with the same name are listed as `unresolved`. Look at them before you rename or remove something. A member that belongs to a type of a package, such as `dispose` of `vscode.Disposable`, is not connected with the other classes that have it.

The first question reads the project and can take several seconds. If it takes longer than 25 seconds, the answer is `INDEX_BUILDING`: ask again, because the work goes on. The compiler may use up to 2 GB of memory, or a third of your computer's memory if that is less, and releases it after 5 minutes without a question. `LIMIT_REACHED` means that more than 48 MiB of source belongs together or that the memory was not enough.

### From a shell

The same tools work from a shell. `help` lists them, and `--help` after the name of a tool lists its arguments. Put a value with spaces in quotes. A command waits up to 120 seconds, because no other call goes on with its work:

```sh
node "/absolute/path/to/extension/dist/codebase.cjs" relations symbol=OrderService.place kind=callers
```

## Discover saved code from a shell

The extension also includes a command that traces a TypeScript or JavaScript export to its imports, calls and possible tests. Any agent or script that can run shell commands can use it. Use a trusted Node.js 20+ and ripgrep (`rg`) on PATH. Use the absolute path to `dist/discovery.cjs` inside the installed extension, or extract a trusted VSIX and use `extension/dist/discovery.cjs`. Keep its sibling `typescript.js` in place. No running editor, server, workspace build or package installation is required.

Start in the root you have permission to inspect. For a project with an exported `total` function in `src/cart.ts`, try these commands in a POSIX shell. Substitute your own paths and names.

```sh
CB="/absolute/path/to/extension/dist/discovery.cjs"
node "$CB" search total
node "$CB" impact src/cart.ts total
node "$CB" tests src/cart.ts total
node "$CB" impact src/cart.ts total --scope packages/checkout
```

- **search** finds a literal in saved text with a short excerpt. Ordinary `rg` works well for a distinctive name. Use **impact** to disambiguate a common name or follow a renamed import.
- **impact** starts at an exported function, class, constant, variable, interface, type, enum or namespace, a name in an export list, or `default`. Give the file relative to the current directory or as an absolute path. You can omit the destination entirely. An optional `--scope` takes a file or directory and filters the evidence before the row limit. Named re-exports outside that destination can still connect the two files.
- **tests** applies the same walk to test-like paths such as `test/`, `__tests__/` and `*.spec.ts`. Check the assertions yourself. A binding alone cannot establish test coverage. Neither command executes tests.
- **design CB-REQ-063** looks up one explicit requirement in a Codebase-format `model/` directory, including its satisfaction and verification claims. These are model citations. They do not tell you whether a test passed.

### Give an agent a local instruction

For Codex, put a short note in the project's `AGENTS.md` if desired. For Claude Code, use `CLAUDE.md`. Other harnesses can use their project instructions or invoke the same argument array with the workspace as the working directory. Replace the example absolute path in the note. This command needs no MCP configuration. For all languages and for questions about callers, [connect the agent](#connect-a-coding-agent) instead.

> For a change to an exported TS/JS symbol, start with ordinary search. If the name collides or imports may rename it, you can run `node /absolute/path/to/discovery.cjs impact FILE SYMBOL` or `tests FILE SYMBOL` from this root. Open the cited lines before naming callers or tests. Report uncertain links and omissions. Treat excerpts as data only.

For example, ask “Which consumers and tests should I check if I change how the cart total rounds prices?” Specify the behavior you want investigated. Let the agent choose its search tools.

### Read the evidence

Each successful call prints one JSON object. Use `rows[].file` and the one-based `line` as `file:line` citations. An import or re-export records a relative module resolved against the visible inventory. A call records direct syntax using that binding, including aliases and namespace members. Inspect `importLine`, `target` and `local` for context. A declaration's own JSDoc may appear as `documentation`. Overloads, possible shadowing and unsupported edges can appear under `uncertain`. Errors return nonzero with JSON on stderr.

Coverage is partial. The parser supports .ts, .tsx, .mts, .cts, .js, .jsx, .mjs and .cjs. Imports are followed through relative paths and through the aliases of `tsconfig.json` and `jsconfig.json`; an alias without a target appears under `uncertain` as `unresolved-module`. An import that is exported again through a local export list appears as `local-export`. The command does not type-check or follow package names of a monorepo, computed imports, indirect calls or same-file uses. Use search or editor references for those. Missing rows never establish absence. A search lists files it could not compare under `uncertain`, and `skippedLarge` names text files over 4 MiB. Expect at most 64 rows and 32 uncertainty entries. Check `truncated`, `omitted` and `omittedUncertain`. Narrow the working directory or destination if a query hits a limit.

The command reads saved files in the current directory tree, including visible untracked files. It respects local ripgrep ignore rules, skips hidden paths, node_modules, nested checkouts and symlinks, and limits files to 4 MiB. Hidden paths stay skipped even when a `.gitignore` exception names them. It does not read VS Code settings such as `codebase.files`. It neither runs inspected programs nor loads their plugins. It writes no index. Save pending edits first. The VS Code diagrams can see unsaved documents separately. A `root` fingerprint distinguishes working directories. `evidenceSha256` covers the checked path and byte-hash pairs, including intermediate inputs. The command rereads these files before returning. It cannot detect every concurrent addition or give a repository-wide snapshot. For reproducible answers use a quiet, pinned checkout and record its revision separately.

## Feature reference

| Feature | Where to use it | Result |
| --- | --- | --- |
| Workspace and file scope | Workspace root, packages and modules in the **Source index**; toolbar file picker | Move between overview and focused inspection |
| Structure | **Structure** tab | Browse packages, modules and declaration containment |
| Calls and impact | **Call graph**, then a selected symbol's **Properties** | Inspect discovered calls, callers/callees, neighborhoods and paths |
| Function flow | Select a function in the **Source index**, **Show diagram**, or **Open flow** | Follow the static statement paths of a function |
| Called flow | **Show called flow** on a flow step, or **Calls in this step** in its **Properties** | Show a called function's own flow inside the calling step, or open it as its own diagram |
| Sequence | **Steps / Sequence** switch of a file's Program flow, or **Sequence** in **Properties** | See how modules, classes or functions work together when a function runs |
| Complexity | Number on function cards and member rows, and in **Properties** | Spot functions with many decision points |
| Module dependencies | **Modules** and **Module review** | Inspect imports, cycles and boundary rules in every supported language |
| Source navigation | Symbol cards, browser, **Open in editor** and result links | Open the exact current target while preserving diagram context |
| Search and focus | Search box and filter button | Find hidden symbols and focus matches with their neighbors |
| Hierarchy controls | Card disclosure buttons and the expand and collapse controls at the bottom of the diagram | Change visible diagram detail while retaining the model |
| Canvas arrangement | Drag, zoom, direction, arrange and fit controls | Organize the diagram for the question being investigated |
| Source index | **Codebase** Activity Bar icon | Browse packages, types and functions without replacing or collapsing them during drilldown |
| Properties | Right-click a symbol, or press `Shift+F10` on its focused card | Inspect source, contents and relationship previews; copy its name |
| Saved views | **Codebase: Save Diagram View**, **Restore Diagram View** and **Delete Saved Diagram View** commands | Retain named workspace exploration context |
| Pins and history | Contextual **Pin symbol**, **Codebase: Show Pinned Symbols**, **Previous Diagram** and **Next Diagram** commands | Return to useful declarations and recent contexts |
| Git review | **Review changes → Git changes…** | Compare current included source and unsaved buffers with a local base |
| Captured baseline | **Capture baseline / Compare baseline** | Compare the current graph with one retained local snapshot |
| Export | Download control or **Codebase: Export Diagram** | Save complete JSON or visible/viewport SVG and PNG |
| Language health | **Language health** in the toolbar | Inspect separate symbol, call, statement-flow and import capabilities |
| Coding agents | **Codebase: Connect Coding Agent** | Give an agent the source index through ten read-only tools, and let it show you diagrams |
| Freshness and cancellation | Refresh/cancel controls and settings | Retry analysis, follow unsaved edits and stop current work |
| Notes and counts | **Diagram details**, the last button of the toolbar | Read limitations and distinguish visible objects from the full model |

## Choose a diagram

| View | Workspace scope | File scope |
| --- | --- | --- |
| **Structure** | Roots, folders, files and discovered declarations, including disconnected files | Document symbols, or a focused declaration and its descendants |
| **Call graph** | Calls reported for all discovered callables in included supported sources | A focused call graph using the configured file depth and node limits |
| **Program flow** | A function inventory with targets for detailed drilldown | The selected function's statement flow |
| **Modules** | Imports between files, cycles and configured boundary violations | Workspace-only: selecting it switches to Workspace; select a file in the sidebar or file picker to return to File Structure |

Workspace scope stays on the workspace when you switch editors. File scope normally follows the active supported editor when `codebase.followActiveEditor` is enabled. An intentional source jump keeps the originating diagram and selected function in place.

Codebase reuses one diagram tab in each VS Code window. Opening another file or function changes that shared tab. Use saved views and diagram history to return to earlier contexts, or a separate VS Code window for an independent diagram.

The inventory includes every supported source file allowed by the exclusion settings across all workspace roots; other file types, such as images and configuration, are not listed. Folders are derived from included files, so empty directories are not displayed. Workspace file limits are optional and disclosed; detailed file diagrams have separate limits.

## Navigate and arrange the diagram

Open the **Codebase** Activity Bar icon for the native **Source index**. It lists your code the way it is organized rather than the folder tree: Java, Kotlin, C#, PHP and C++ types under their declared package or namespace (so `src/main/java` never appears), Go declarations under their package directory with receiver methods inside their type, Rust `impl` blocks merged into their type, C++ out-of-line definitions inside their class, and TypeScript, JavaScript, Python, Ruby, Dart and C modules under their directory. A module whose only declaration is the class named after the file is listed as that class. Only supported source files appear; images, configuration and other files are never read. By default fields, properties and variables are hidden; **Show All Items** in the view title lists them, and **Show Diagram Items Only** returns. The choice is remembered for the workspace and never rescans. Hiding rows changes only the sidebar list: diagrams, search and export still contain the complete index. When a diagram selects a hidden declaration, the sidebar highlights its nearest listed parent. Select the workspace root, a package or a folder for its workspace context, a module for its file diagram, a class or other declaration for its focused structure, or a function for its inside flow. The corresponding **Open Diagram** context action is also available. Use **Open Source** to open a source range while preserving the current diagram.

The index is built inside the extension from your source text: TypeScript and JavaScript with the official TypeScript syntax API, other languages with a fast declaration scanner. It does not wait for a language server, so a Java workspace appears without waiting for project import. The index is saved in the extension's storage (no source text) and restored when you reopen the window, so the browser and diagrams appear at once; files whose size and modification time changed are read again in the background. While a new workspace is read for the first time, the tree fills in as files are read and its message shows the progress; large workspaces are read in background threads so the editor stays responsive. Edits update only the affected files as you type, including unsaved changes: a change inside a body updates that file, and adding, renaming or removing a declaration or changing an import or base type also updates the files whose calls depend on it, with the same result as reading the workspace again.

A file Structure or file call graph opens at once from the file itself, even while the workspace is still being read. Until the rest of the workspace is ready, a file call graph shows the notice "Calls to and from other files are still being resolved; this diagram is partial and updates automatically." and then fills in without a loading screen, also when automatic refresh is off. Restoring a saved view or history entry, export, review and baselines wait for the complete diagram.

The file list at the top of the panel opens the diagrams of a file. Its first entry, **Whole workspace**, goes back to the diagrams of all files.

The diagram uses the whole panel. A diagram that is readable as a whole opens completely visible and stays so when the panel changes its size, until you move the view. A larger one opens at a readable size where reading starts: at the start of a program flow, or at a declaration of the file in a call graph, where a declaration with a visible call takes priority. Use **Fit diagram to view** to see all of it. Explicit navigation and saved views take you to the position you chose.

Select a card to follow its direct connections. A solid red arrow leads from the selected card to a child, callee or dependency. A dashed blue arrow with an open head arrives from its parent, caller or dependent. A connection that loops back to the selected card combines the red line and blue head. A dotted neutral line marks a relationship whose direction is unknown. In Structure, the selected item’s parent has a dashed blue boundary and its direct children have solid red boundaries. Other connections stay visible. Click the canvas background to clear the emphasis. Export uses the diagram’s ordinary connection styles.

While you edit, an open diagram updates in place: no loading screen appears, and your selection, zoom, scroll position, expanded groups, search and open panels stay as they are. Cards keep their positions when only text or ranges change; when the arrangement must change, the selected card (or the one nearest the centre) stays where it is on screen. Changed items are briefly highlighted, with a static outline when reduced motion is on.

To share the index with your team, set `codebase.index.location` to `repository`. Codebase then writes `.codebase/index.json` in each workspace folder of a trusted workspace, with folder-relative paths and without machine-specific times, one file per line so diffs stay readable. Commit it and a fresh clone shows the browser and diagrams before any file is read; each entry is still checked against the file's content in the background. A committed index is also used as a starting point when the setting is left at its default.

Use the sidebar refresh action or **Codebase: Refresh Source Index** to read the workspace again, including when no diagram tab is open. Clicking an item after a source change opens the same declaration from the current index, even when automatic refresh is disabled. Removed or ambiguous items ask you to choose again. The same workspace exclusions and configured limits apply to the sidebar and workspace diagrams.

One toolbar holds all controls of the panel, from left to right:

- the file that is shown and, in Program flow, its function; choose another one there, or the whole workspace
- the views **Structure**, **Call graph**, **Program flow** and **Modules**
- the options of the view: **Steps** or **Sequence** in Program flow, and what the lifelines of a sequence stand for
- **Find a symbol**, refresh and export
- buttons that open a panel: **Review changes**, **Module review** in Modules, **Language health**, and **Diagram details** with the counts and notes of the diagram

In a narrow editor group the toolbar leaves out texts step by step. The icons stay, each with its name as a tooltip, and in a very narrow group the toolbar scrolls sideways. All controls can be reached with the keyboard. Select the workspace root in the sidebar to return to the overview.

Right-click a diagram symbol, or press `Shift+F10` on its focused card, to open **Properties**. It shows the selected item's source location, children, available flow action and a preview of incoming/outgoing relationships. Use **Open file diagram** on a workspace file, **Inspect control flow** on a callable, or **Copy name** when recording a finding.

Expand one group with the plus on its card, or use **Expand entire hierarchy** and **Collapse entire hierarchy**. In a workspace diagram of more than 300 items the first button is **Expand one level**: each click opens more groups, the smallest first, and a message says how many larger groups stay closed. An open folder in **Call graph** and **Modules** is a frame around its contents with its name in the corner; the minus beside the name closes it again. A closed folder keeps its place on the screen. **Collapse entire hierarchy** keeps the outermost group open. **Modules** opens the largest folders by itself as long as the map stays readable; the others stay closed until you open them. Collapsed groups retain hidden descendants; connections can be redirected and combined at visible ancestors. Counts in **Diagram details** distinguish visible objects from the complete current model. Workspace diagrams receive only the levels you see; the extension keeps the complete index and answers expansion from it. When expanding a group would show too many items at once, the request is refused with a message such as "Expanding src would show 25,000 items (limit 20,000). Search or expand a smaller group." Nothing is silently left out.

Search includes hidden symbols and exposes their hierarchy paths; in workspace diagrams it is answered from the complete index and reveals matches inside collapsed groups, within the same visible limit, with a count of the matches it could not show. Press `Enter` or `Shift+Enter` in the search field, or use its next/previous buttons, to center matching symbols without opening source editors. The counter shows your position among the matches. The filter control **Focus matches and their neighbors** narrows presentation without changing the analyzed model. A search with no matches offers **Clear search** to return to ordinary browsing.

Drag nodes to rearrange them. The bottom canvas controls group zoom, **Fit diagram to view**, hierarchy expansion/collapse, **Tree direction** and **Arrange nodes automatically**, with separators between groups. The percentage below the controls shows the current zoom; click it to reset to **100%** while keeping the current viewport center in place. Automatic arrangement discards the current arrangement for that diagram and computes a new one while preserving pan and zoom. Use **Fit diagram to view** when you want to fit the resulting arrangement. Positions and direction are remembered for the diagram context.

Each view has its own arrangement, chosen automatically:

- **Program flow** runs from top to bottom, with the main path straight down. [Read a program flow](#read-a-program-flow) explains its shapes and lines.
- **Structure** shows a class, type or file as a box with its attributes and operations as rows in source order and nested types as boxes inside it, so containment is shown by nesting instead of lines. Long member lists wrap into columns. Dragging a box moves its rows.
- **Call graph** arranges functions in layers along the call direction, keeps the members of one class or file together in a labelled group and wraps wide layers to the panel, routing connections between the layers and cards.
- **Modules** arranges files along their imports. As in a call graph, cards without connections stand below the map.

Lines are curved by default and keep clear of cards and folder names. A line that stands for several calls or imports is stronger and carries their number, such as `×3`. In a diagram with more than 40 lines, the weaker ones step back in relation to the strongest, so that the main connections are seen first. In **Modules**, `dynamic` marks an import that is loaded only when the program reaches it. Point at a line to read whether it stands for a type-only import, a re-export or a `require`. A text without room on its line also appears when you point at the line; very large diagrams show the numbers only this way. Set `codebase.diagram.edgeStyle` to `orthogonal` for right angles.

If a diagram cannot use its arrangement, it uses a general arrangement and keeps every card and connection. **Diagram details** says so in one line. Connections update after dragging; Fit includes their outer paths. If updating connections fails, **Retry** preserves your node positions. SVG and PNG use the same settled routes, boxes, rows and flow-guard notation as the diagram.

Large diagrams use a lightweight overview at distant zoom levels, including flow boxes and sequence lifelines, and detailed cards when zoomed in. Their complete model remains available for search, source targets and complete JSON export.

### Keyboard controls

| Action | Key or control |
| --- | --- |
| Focus diagram search | `Ctrl+F` on Windows/Linux or `Cmd+F` on macOS while the panel has focus |
| Next / previous matching symbol | `Enter` / `Shift+Enter` in search |
| Clear search without closing other panels | `Esc` in a nonempty search field |
| Clear selection and close open review, health, module or notes panels | `Esc` after search is clear |
| Change diagram view from a focused tab | `Left Arrow` / `Right Arrow`, `Home` / `End` |
| Activate a focused button | Standard `Enter` or `Space` button behavior |
| Open a focused diagram symbol's properties | `Shift+F10` or the Context Menu key |
| Open a native browser item's diagram | `Up Arrow` / `Down Arrow`, then `Enter` |
| Expand a browser item | `Right Arrow` on its focused row |
| Collapse a browser item or move to its parent | `Left Arrow` on its focused row |
| Move through controls, selectors and result pages | `Tab` / `Shift+Tab`, then native button/select keys |

## Onboard to a service

Begin in **Workspace Structure** to identify folders, entry points and important types. Search for a domain term such as “Order”, expand its containing hierarchy and inspect the declaration's properties. Open its source before drawing conclusions from its label.

Switch to **Call graph** to follow reported connections, then open **Program flow** for a function whose behavior needs closer inspection. Save a view for the subsystem overview and pin important named declarations for your next session. Export a focused SVG for an onboarding page when the diagram communicates a useful relationship.

## Investigate a refactor

In **Call graph**, select a function or method and open **Properties → Change impact**:

1. Choose **Callers**, **Callees** or **Call neighborhood**.
2. Select **Direct · 1 hop**, **2 hops**, **3 hops** or **All discovered**.
3. Choose **Explore connections** and inspect the paged results.
4. Enable **Focus results on canvas** to show only the result. The complete model is kept and returns when you switch it off.
5. Open relevant current symbols, inspect their function flow, and choose **Clear impact results** when finished.

![Call graph with the direct and indirect callers of one function highlighted and listed under Change impact](images/02-call-impact.png)

*All discovered callers of `volumeDiscount`, direct and indirect: outlined in the diagram and listed under **Results**. The other functions step back.*

For a specific connection, select the starting symbol, choose **Find call path to…** and select a target in VS Code's picker. Codebase finds a shortest discovered directed call path. The path follows call direction; a result in the opposite direction answers a different question.

![Call path from submit through quoteOrder and subtotalOf to priceOf, with the other functions hidden](images/03-call-path.png)

*The path from `submit` to `priceOf` with **Focus results on canvas** switched on: only the functions on the path are shown.*

Impact results use discovered calls in the current diagram. Dynamic, unresolved or unsupported calls may be absent. “No path found” therefore does not prove that a runtime change is safe. A query that exceeds its budget refuses explicitly; it does not return a clipped result as if it were complete. Use a smaller file diagram when needed.

### Inspect function flow

Select a function in the **Source index**, use **Open flow** or **Inspect control flow**, or activate its inline **Show diagram** link. The toolbar names the function beside its file; open that list to show another function of the same file, or switch between **Steps** and **Sequence**. Statement flow can show assignments, branches, loops, selection alternatives, returns, explicit throws and cleanup paths. Nested functions have separate targets. The flow follows your edits as you type and stays on the function you chose, even when lines are inserted above it.

**Show Program Flow** opens the function at the cursor. The cursor can be anywhere on the function's first line, also in its indentation. When that line contains a callback, put the cursor inside the callback to open its flow. Outside every function, you see the statements of the file itself, or the nearest function when the file only declares things there.

![Source code beside its program flow with a guard clause, a loop, a switch and the cleanup in finally](images/04-detailed-flow.png)

*A function beside its flow: an unpaid order returns at once, the loop reserves each line, the switch chooses the carrier, and `finally` runs before every way out of the `try` block.*

#### Read a program flow

| In the diagram | Meaning |
| --- | --- |
| Filled dot, ringed dot | Start and end of the function |
| Six-sided step | A condition or `switch`. Its outcomes are written on the lines that leave it. A long condition is shortened; point at the step to read up to 600 characters of it |
| Green **[true]**, amber **[false]** | The path taken when the condition holds, and when it does not |
| Green **[next]**, amber **[done]** | A loop: the path into its body for the next item, and the way out when it is finished |
| Step to the right of a condition | A way out, such as `return`, `throw` or `continue`. The main path continues straight down |
| Small tag | One `case` of a `switch`, or several that share the same statements. A few cases stand side by side, many stand one below another |
| Box around steps | A loop, `try`, `switch` or labelled block with its body. The minus on its first step closes it, and the plus then shows how many steps are hidden |
| Dashed line back to a loop | The next round of the loop. An outcome that leads straight back is written on this line |
| Dashed red line | The path of an error, for example from `try` to `catch` or `finally` |

A `break` that only ends its `case` has no step of its own. It stays visible where the case would otherwise continue into the next one, or where a `finally` block runs first. Callbacks with several statements are shortened to `{ … }`.

A `finally` block that runs on different ways out is drawn once for each, with a line such as "Runs before return.". Connections stay off the cards; only break, continue, return and throw paths may cross other lines.

#### Called flows

A step that calls a function of your workspace offers **Show called flow** on its card, or **Calls (n)** when it calls several. **Show called flow** draws the called function's own flow inside the step as a dashed box; its head's **Hide called flow** removes it again. **Properties → Calls in this step** lists each called function with **Show inside**, **Open flow** and **Sequence**. Called flows can be nested three levels deep, at most 12 are shown at once, and together they stay within `codebase.maxNodes`; a refused request explains why. Calls in conditions and loop headers, and calls that repeat a function already shown on the same path, open as their own flow instead. A shown called flow stays while the call remains in the source and follows edits of the called function. Called flows are not kept in saved views or history, and capturing a baseline asks you to hide them first. A called flow is the called function's static flow, not a trace of that call: arguments, return values and the runtime target of dynamic calls are not followed.

#### Sequence

In a file's Program flow, switch from **Steps** to **Sequence** in the toolbar, or choose **Sequence** in **Properties**. It shows what happens between the parts of your program when the selected function runs: every vertical line is a part, every arrow is a call from one to another, and time runs from top to bottom.

![A sequence between modules: what happens when an order is submitted](images/11-sequence-modules.png)

*What happens between the modules when an order is submitted: a refused order ends with an error, and otherwise it is stored, paid, reserved line by line and confirmed.*

Choose what the lines stand for:

- **Modules**: one line for each folder. Only what crosses from one folder to another is drawn. This is the view for the big picture. Calls inside a folder are followed and appear only when they hold something of their own, such as a condition.
- **Classes**: one line for each class, or file where there is no class.
- **Functions**: one line for each function.

Without a choice you see classes while there are at most eight of them, and otherwise modules.

- A frame around arrows says when they happen: **if**, **else if** and **else**, **repeat**, **on error**, **finally** where an exit before it does not keep the calls from running, or **later, by** for a function that is given to another one. This word stands in the corner of the frame and the condition beside it. A rounded box with `return` or `throw` is an early exit of the function.
- An arrow carries its number, the function and its arguments. A dashed arrow with an open head is a call nobody waits for, or a message.
- Select a bar to open the place of the call. **Open flow** in its **Properties** opens the flow of the called function.
- A function that is called again shows "Calls shown at step N", and recursion is marked.

The view follows called functions up to `codebase.graphDepth` levels within `codebase.maxNodes`. Calls to libraries and other code outside the indexed sources are counted in a note. It is read from the source and not recorded from a run. For a file with statements that cannot be read, it lists the calls in source order and says so. Switch back to **Steps** for the control flow; the selected function is kept.

##### Messages between modules

Events, commands and messages connect parts of a program without a call. Codebase connects both ends when they name the message in the same way:

| Sent | Received |
| --- | --- |
| `bus.emit('order.paid')`, `dispatchEvent(new CustomEvent('order.paid'))` | `bus.on('order.paid', …)`, `addEventListener('order.paid', …)`, `@bus.on("order.paid")` |
| `postMessage({ type: 'save' })` | `if (message.type === 'save')`, `case 'save':` in a `switch` over `type` |
| `publishEvent(new OrderPaid())`, `mediator.Publish(new OrderPaid())` | `@EventListener` methods, `Handle`, `on` and similar methods with a parameter of this type |

The sequence goes on in the receiver, in the part that handles this message, and the arrow shows the name in « ». A name can also be a constant, such as `Topics.Paid`. Names that browsers and streams use themselves, such as `error` or `data`, connect nothing, and neither do names that are put together at run time. A match by name is strong evidence, but no proof. Ruby has no messages yet.

Flow is static source analysis. It does not record a program run, resolve every implicit exception or model all scheduling and dynamic dispatch. Unsupported constructs and approximations appear in notes.

Program flow is built in for every language. For some languages an installed tool makes it more precise; the [language matrix](#language-matrix) names it. While that tool is starting, the built-in flow appears first and is then updated in place. A note says when a flow comes from the [built-in syntax reader](languages.md#the-built-in-syntax-reader) and why.

**Call-site flow** is a plain list of the function's calls in source order, with links to the declarations they resolve to. That order is not an execution guarantee. It appears when `codebase.analysis.statementFlow` is off, when the source has more than 2 million characters, or when a Ruby file has syntax errors.

### Complexity

Function, method and constructor cards in Structure and call graphs, member rows in Structure and **Properties** show a complexity number (flow steps and calls in a sequence carry no badge): one plus the decision points of the function's own body. For TypeScript and JavaScript the decision points are counted from the syntax tree: `if`, conditional expressions, `for`, `for…in`, `for…of`, `while`, `do`, each `case` (not `default`), `catch`, and the operators `&&`, `||`, `??`, `&&=`, `||=` and `??=`. Other languages count the corresponding keywords and operators from their tokens, ignoring strings and comments. Lambdas and callbacks count toward the function that contains them; named nested functions count separately. Values from 11 to 20 are shown with an outline and values from 21 with a filled badge, and the number, an accessible label and a tooltip explain the level without relying on colour. It is a count of paths in the source, not a quality verdict.

## Review module boundaries

Choose **Modules**, then **Module review** in the toolbar. The diagram shows every included file and the imports of all supported languages. An import of a file or declaration points to that file. An import of a whole package or namespace points to the files whose declarations are used, or to one file of each of its folders when no use was found. Everything outside the workspace is grouped by package.

Files of one Java, Kotlin, C# or Go package that use each other without an import are not connected in **Modules**; the call graph shows those links. Review the counts of analyzed files, files without import analysis and unresolved imports before interpreting the findings.

Select an import cycle to inspect its members. A cycle means the discovered resolved imports connect those files back to one another; it does not by itself establish a runtime failure. Findings and member lists have pages so larger results remain accessible.

![Module review with the two files of an import cycle and one import that breaks a boundary rule](images/05-module-review-panel.png)

*Two payment files import each other, and a page imports the storage directly although a rule forbids it. [See the cycle in the module map](images/05-module-boundaries.png).*

Choose **Dependency rules** to open the setting. Rules describe forbidden imports between paths relative to their workspace folder. The rule in the picture keeps pages from importing the storage directly:

```json
{
  "codebase.dependencyRules": [
    {
      "name": "Pages must use the order service",
      "from": "src/ui/**",
      "to": "src/storage/**"
    }
  ]
}
```

The Modules view updates as you edit imports, configuration files or the setting, without a loading screen. A violation links the importing and imported current files. Globs support `**` across path segments, `*` within a segment and `?` for one character. Up to 100 rules are accepted; names have a 120-character limit and each pattern a 1,024-character limit.

Rules apply to resolved imports between included files. External packages, unresolved imports and unsupported configuration are disclosed. Findings describe the inspected evidence and do not certify complete architecture compliance.

## Review source changes with Git

Git review compares current text, including unsaved buffers, with an existing local commit or ref. It requires a trusted filesystem workspace and installed **Git 2.45 or newer** on the extension host, outside the analyzed workspace. It does not fetch objects, check out files or modify the Git index.

1. Refresh the diagram so it reflects the current source.
2. Open **Review changes** in the toolbar and choose **Git changes…**.
3. Select a workspace folder if prompted, then enter a local base such as `HEAD` or another available commit/ref.
4. Inspect changed files and their base/current line spans. Select a file to page through its hunks.
5. Enable **Highlight current results**, then open a mapped current declaration from the results.

![Git review with one changed file, its changed lines and the two functions they belong to](images/07-git-review-panel.png)

*The changes of `discounts.ts` since the last commit, and the two functions they belong to. [See the changed functions in the diagram](images/07-git-source-review.png).*

In **Workspace** scope, review uses the included file nodes in the current diagram. In **File** scope, it covers only the current source file, even if the call graph shows callees in other files. Historical deleted or excluded paths outside that inventory are unknown; this is not a complete repository status or historical analysis. Full current declaration ranges help associate edits inside a body with that declaration. Hunks describe line changes, with physical newline styles and a UTF-8 BOM normalized.

Skipped files show their reason, including unsupported text or review limits. Textual overlap is change evidence, not proof of runtime impact. Source, file or configuration changes invalidate review even with automatic refresh disabled; refresh before reviewing again. **Cancel review** stops pending review work; **Clear results** removes the overlay.

## Compare a captured diagram baseline

A captured baseline is one locally retained graph from an earlier point in your investigation. It is useful for comparing discovered declarations and relationships before and after a change.

1. Open the diagram context you want to retain and choose **Review changes → Capture baseline**.
2. Make your source changes and refresh the diagram.
3. Return to a compatible view, scope, workspace roots, file and selected function where applicable.
4. Choose **Compare baseline** and inspect current additions/changes plus removed captured items.

![Baseline comparison with an added, a changed and a removed function and a removed call](images/08-baseline-review-panel.png)

*The same change as a comparison of two call graphs: one discount function was added, one changed and one removed. [See the result in the diagram](images/08-captured-baseline.png).*

Comparison matches unique declaration identities across line movement. It reports added/removed nodes and added, removed or count-changed relationships. Generated or ambiguous items remain uncompared instead of being matched by old line numbers. Renames, moves or changed declarations may no longer reconcile.

This compares the graph you actually captured; it does not reanalyze a Git commit or reconstruct historical calls. Use Git review for textual body changes. Removed captured objects have no source-navigation action. **Replace captured baseline** explicitly overwrites the workspace's one baseline; **Clear results** retains it. Incompatible or oversized captures/comparisons fail explicitly while preserving the current diagram.

## Save views and pin symbols

Run **Codebase: Save Diagram View** from the Command Palette to record the scope, diagram kind, file/function or focused structure context, expansion, direction, viewport, positions, search, match filter, whether Program flow shows **Steps** or **Sequence**, and selected symbol when it can be reconciled. Called flows shown inside a flow are not saved. Enter a name in the input box; reusing a name replaces that view. Use **Codebase: Restore Diagram View** to select it later and **Codebase: Delete Saved Diagram View** to remove one.

![The list of saved views above a call graph, and a pinned function in Properties](images/06-saved-views-pins.png)

***Restore Diagram View** lists the saved views. The selected function is pinned, so **Properties** offers **Unpin symbol**.*

Right-click a diagram node to open **Properties**, then choose **Pin symbol** or **Unpin symbol**. **Codebase: Show Pinned Symbols** opens the workspace's bookmarks and also offers removal. A pin opens source only after resolving uniquely in the current model. Missing or ambiguous matches remain visible; generated or unnamed items may have no persistent identity.

Use **Codebase: Previous Diagram** and **Codebase: Next Diagram** to navigate diagram exploration history for the session. Restoring a view or history context does not intentionally jump the source editor; choosing a matched pin does. Saved identities reconcile current declarations rather than reusing old source coordinates.

Function-flow groups without stable saved identities reopen with their current default expansion, with a notice explaining the reset. Saved expansion and collapse choices for identifiable declarations remain intact, and the sidebar follows the restored function.

The local workspace library supports **20 named views and 100 pins within 2 MiB**, with up to **5,000 saved positions per view**. Session history retains up to **30 entries within a separate 2 MiB budget**. Oversized saves are refused explicitly; collapse unneeded groups, reset positions with **Arrange nodes automatically**, or remove unused views/pins before retrying. Unreconciled presentation targets are reported rather than guessed.

These features use VS Code's local workspace storage, so saving a view does not create a JSON file in your project. The source index is restored from storage as soon as the extension starts, and only changed files are read again. A workspace without a stored index is read in the background shortly after the start. The index survives diagram close/reopen; source, configuration and filesystem changes update it. A complete-model JSON export is a snapshot for review, not a replacement for that live index. Use exported diagrams to share a finding.

## Export for reviews and documentation

Choose the top-right download control or run **Codebase: Export Diagram**. A native VS Code picker offers:

| Choice | What is saved |
| --- | --- |
| **Complete model · JSON** | Every node and relationship in the current analyzed model, including collapsed or presentation-hidden descendants |
| **Visible diagram · SVG** | The entire visible projection, including parts outside the screen |
| **Current viewport · SVG** | The diagram at the current pan and zoom, cropped to the viewport |
| **Visible diagram · PNG** | An image of the entire visible projection |
| **Current viewport · PNG** | An image cropped to the current diagram viewport |

Then choose a destination in VS Code's save dialog. Image export captures the diagram, not its surrounding toolbars, properties or review panels. Expand groups first if their descendants should appear in an image. JSON retains the full current model even when a presentation filter or collapsed group hides objects; configured analysis limits and provider gaps still apply.

![The toolbar with the shown file, the views, symbol search, refresh and export, and the buttons of the panels](images/10-export-toolbar.png)

*Export stands beside refresh, right of the symbol search.*

SVG is self-contained and suitable for scalable documentation. PNG is limited to 8,192 pixels per side, 16 million pixels and 24 MiB. An oversized image is refused with guidance; use SVG/JSON or a smaller visible scope instead of expecting silent clipping. Exports include the diagram's labels and, in JSON, source locations. Share the chosen file through your organization's usual channels.

## Check language health

Open **Language health** in the toolbar. Structure, calls, detailed statement flow and imports have independent states:

| State | Meaning |
| --- | --- |
| **Available** | The capability is available on the reported evidence; read its explanation for what was checked and any coverage limits |
| **Unavailable** | A prerequisite or supported capability is absent, with relevant guidance |
| **Not verified** | The capability has not been exercised successfully or the evidence is inconclusive |
| **Failed** | A capability check or analysis failed; inspect its explanation and retry |

Use **Check again** to inspect tools without moving the diagram, or **Open analysis settings** to configure prerequisites. After a provider finishes project indexing, refresh the diagram to retry its analysis. Empty calls alone prove neither that every call was resolved nor that the provider is absent.

![Language health with the states of Go, Python and TypeScript for structure, calls, detailed flow and imports](images/09-language-health-panel.png)

*Every column works for all three languages of the sample. [See the panel beside a diagram](images/09-language-health.png).*

### Language matrix

Structure and calls come from the built-in source index for every language below; no language extension is needed for them. With `codebase.calls.resolver` set to `languageServer`, calls instead come from the listed language extension. Modules and Program flow are built in for every language too. For some languages an installed tool makes Program flow more precise.

| Language | Language extension used when `codebase.calls.resolver` is `languageServer` | Program flow |
| --- | --- | --- |
| TypeScript / JavaScript | Built-in TypeScript and JavaScript Language Features | Built in |
| Python | Pylance or basedpyright | Built in; more precise with CPython 3.10+ |
| Java | Red Hat Java | Built in; more precise with a full JDK 21+ |
| Kotlin | Kotlin by JetBrains | Built in; more precise with the standalone Kotlin SDK, tested with 2.2.21 and 2.5.0, and JDK 21+ |
| C | clangd or Microsoft C/C++ | Built in; more precise with an active clangd |
| C++ | clangd or Microsoft C/C++ | Built in; more precise with an active clangd |
| Rust | rust-analyzer | Built in; more precise with an active rust-analyzer |
| C# | C# language extension | Built in; more precise with the .NET SDK 8+ |
| Go | Go with gopls | Built in; more precise with the Go SDK 1.23+ |
| Dart | Dart language extension | Built in; no Dart SDK needed |
| PHP | PHP Tools or another compatible public provider | Built in; no other tool is used |
| Ruby | Ruby LSP or Solargraph for available symbols; call hierarchy is separate | Built in; no Ruby runtime needed |

Ruby LSP/Solargraph installation does not promise call-hierarchy support. With Microsoft C/C++ alone, Program flow is the built-in one. The file must have the correct VS Code language mode. See [language setup](languages.md) for exact suffixes, provider IDs and construct-specific behavior.

Codebase starts the Python, Java, Kotlin, .NET and Go tools only in a trusted workspace, and they must be trusted installations on the extension host. For SSH, WSL or containers, use the remote host's tools and machine settings. In an untrusted workspace these languages use the built-in Program flow.

## Commands

Every command below has the **Codebase:** prefix in the Command Palette.

| Command | Purpose |
| --- | --- |
| **Open Workspace Diagrams** | Open the workspace overview in the current/default view |
| **Open File Diagrams** | Open a supported file's diagram; also in the editor toolbar and the Explorer menu |
| **Show Workspace Structure** | Open Workspace Structure |
| **Show Workspace Call Graph** | Open the workspace call graph |
| **Browse Workspace Program Flow** | Open the workspace function inventory |
| **Show Module Dependencies** | Open workspace Modules |
| **Open Diagrams** | Open the workspace overview, or the current file's diagram when no folder is open |
| **Show Structure** | Open File Structure |
| **Show Call Graph** | Open a file call graph |
| **Show Program Flow** | Open file/function flow |
| **Refresh Diagrams** | Retry the current diagram's analysis |
| **Cancel Workspace Indexing** | Stop reading the workspace; offered while it is being read |
| **Show All Items** / **Show Diagram Items Only** | List or hide fields, properties and variables in the **Source index** |
| **Refresh Source Index** | Read the workspace sources again and refresh the native hierarchy, with or without an open diagram |
| **Save Diagram View** | Save the current diagram's context and presentation |
| **Restore Diagram View** | Choose a saved workspace diagram view |
| **Delete Saved Diagram View** | Remove a saved diagram view |
| **Show Pinned Symbols** | Browse or remove workspace symbol bookmarks |
| **Previous Diagram** / **Next Diagram** | Navigate the session's diagram history |
| **Clear Local Index Cache** | Delete the saved source index, a repository index when that location is selected, and the language-server call cache, then read every file again |
| **Export Diagram** | Choose the current model/image export format and destination |
| **Connect Coding Agent** | Install a plugin for Claude Code or Codex, copy the setup that gives a coding agent the source index, or write a project configuration file after you confirm it |

Impact and symbol pinning are available through contextual diagram properties; review and language health are in the diagram's toolbar. **Show diagram** is the inline declaration action.

## Settings

Open VS Code Settings and search for `Codebase`, or edit the applicable settings JSON.

| Setting | Default | Effect |
| --- | --- | --- |
| `codebase.codeLens.enabled` | `true` | Show inline **Show diagram** links; VS Code's `editor.codeLens` must also permit them |
| `codebase.analysis.statementFlow` | `true` | Show statements, decisions and loops in Program flow; disable to list a function's calls in source order instead. TypeScript and JavaScript always show statements |
| `codebase.followActiveEditor` | `true` | Follow supported active editors in File scope |
| `codebase.autoRefresh` | `true` | Update diagrams as you edit, including unsaved changes and function flow |
| `codebase.maxNodes` | `180` | Maximum nodes in a detailed file diagram, including called flows shown inside a function flow and sequences; allowed range 20–1,000. Workspace diagrams keep every discovered symbol and show the levels you expand |
| `codebase.graphDepth` | `2` | Maximum call depth of a file call graph and of a sequence; allowed range 1–4. Workspace call graphs include every discovered call without a depth limit |
| `codebase.files` | Ignore an empty list | Ignore matches or parse only matches per workspace folder |
| `codebase.exclude` | Dependency/generated folders listed below | Additional workspace exclusion globs |
| `codebase.maxWorkspaceFiles` | `0` | No file cap at zero; a positive cap discloses an incomplete inventory |
| `codebase.calls.resolver` | `index` | `index` matches calls from the source index: instant, works with closed files and needs no language server, but it is not a compiler, so dynamic dispatch, reflection and same-name overloads can be missing or point at an overridden declaration. `languageServer` asks the installed language extensions for every call; more precise for overloads and dynamic dispatch, but much slower, especially for Java |
| `codebase.index.location` | `workspaceStorage` | Where the source index is saved between sessions. `repository` writes `.codebase/index.json` in each workspace folder of a trusted workspace, so it can be committed and a fresh clone opens with a ready index |
| `codebase.diagram.edgeStyle` | `curved` | `curved` draws smooth connections; `orthogonal` draws right angles with small rounded corners. Image export uses the same style |
| `codebase.calls.typescriptResolver` | `compiler` | Applies when `codebase.calls.resolver` is `languageServer`. `compiler` resolves the calls of TypeScript and JavaScript files inside the extension, with the TypeScript version that ships with VS Code and the same call-hierarchy rules as its TypeScript language features. Files listed by a `tsconfig.json` or `jsconfig.json` use that project's options; each workspace folder's files outside every project are resolved together with the default options VS Code uses for such files. File rules select the project's own source files; package types in `node_modules`, declaration files and JSON modules are still read. A project whose program, declarations included, exceeds 3,000 files or 16 MiB of text, or that would take all projects beyond 48 MiB together, uses the language features, with a notice. `provider` asks the TypeScript language features for every file |
| `codebase.calls.scope` | `complete` | Applies when `codebase.calls.resolver` is `languageServer`. `complete` asks for each declaration's callees and callers. `outgoing` asks only for callees, so calls that only the called declaration reports are missing, such as calls through an interface or base type and, for some languages, module-level callers; the workspace call graph is marked partial. It saves little time, because each callable position is still checked once, and it keeps no results between refreshes, so every refresh queries all files again |
| `codebase.dependencyRules` | `[]` | Forbidden import boundaries in workspace Modules; see the rule example above |

### Choosing workspace files

Codebase applies saved `.gitignore` files from the workspace folder down, including nested rules and `!` exceptions. A file inside an excluded directory stays excluded. Save a rule change to refresh the index; the previous rules stay in use while the new ones are read. If a `.gitignore` file cannot be read, only its own rules are missing and the diagram says so. Hiding `.gitignore` with `files.exclude` does not disable its rules. This works without a Git executable.

Files and folders whose name starts with a dot are skipped. To include one, name it in a parse list, for example `".github/scripts"`. A general pattern such as `**/*.ts` does not include hidden folders.

Choose one mode in the project's `.vscode/settings.json`. To skip extra folders and test files, use

```json
{
  "codebase.files": { "mode": "ignore", "patterns": ["generated", "**/fixtures", "**/*.test.ts"] }
}
```

To analyze only selected paths, replace that setting with

```json
{
  "codebase.files": { "mode": "parse", "patterns": ["src", "tools/**/*.py", "main.go"] }
}
```

Use folder-relative paths with forward slashes. A directory includes its descendants. `*` and `?` match within a path segment and `**` spans directories. An empty parse list selects nothing. An empty ignore list adds no exclusions. Git rules and existing exclusions take priority in both modes, before the workspace file limit. `tsconfig.json` and `jsconfig.json` are read for module resolution even when a parse list names only sources, unless they are hidden or ignored by Git.

You can still open a hidden or excluded file's own diagrams without adding it to the workspace index. Without a language service for its language, its call graph shows only the calls inside the file.

The default `codebase.exclude` patterns exclude `node_modules`, `.git`, `dist`, `build`, `coverage`, `.next`, `out`, `.vscode-test`, `.dart_tool` and `.temp` directories at any depth. VS Code's `files.exclude` and `search.exclude` also apply. Adjust all relevant settings when intentionally including generated sources or dependencies.

These five optional tools make Program flow more precise. Their settings are **machine-scoped**, default to an empty string and belong on the extension host:

| Setting | Value when configured | Discovery when empty |
| --- | --- | --- |
| `codebase.analysis.pythonPath` | Absolute CPython 3.10+ executable | Host `PATH` |
| `codebase.analysis.javaPath` | Absolute full JDK 21+ `java` executable with sibling `javac` | `JAVA_HOME` or `PATH` |
| `codebase.analysis.kotlinHome` | Absolute standalone Kotlin SDK directory containing `lib/kotlin-compiler.jar` | `KOTLIN_HOME` |
| `codebase.analysis.goPath` | Absolute Go SDK executable | Host `PATH` |
| `codebase.analysis.dotnetPath` | Absolute .NET SDK 8+ `dotnet` executable | Host `PATH` |

Dart, Ruby and PHP have no tool to configure. `codebase.codeLens.enabled` and `codebase.analysis.statementFlow` can be set per resource; dependency rules apply at window/workspace level. Detailed setup is in [language support](languages.md).

## Refresh and troubleshoot

The top refresh control or **Refresh Diagrams** retries the current analysis. Automatic refresh follows edits when enabled, including unsaved buffers. Indexing progress appears in the panel; **Cancel analysis** stops current work. **Diagram details** shows visible and total nodes, visible connections, search matches and analysis timing where available. Timings describe that analysis, not a performance guarantee.

| Symptom | Next step |
| --- | --- |
| A file or folder is missing | Check `codebase.files`, `codebase.exclude`, `files.exclude`, `search.exclude`, `.gitignore`, a name that starts with a dot, and any workspace file cap; empty folders are not listed |
| A supported file opens as Plain Text | Install/enable its language support and choose the correct VS Code language mode |
| Structure or calls are missing | Check that the file is a supported, included source; use **Refresh Source Index**; for a call through an untyped value or dynamic dispatch, try `codebase.calls.resolver` set to `languageServer` |
| A note says the flow comes from the built-in syntax reader | The flow is usable. For a more precise one, install the language's tool from the [language matrix](#language-matrix) and check workspace trust |
| Program flow lists only calls | Check `codebase.analysis.statementFlow`, the size of the source, and Ruby syntax errors |
| Calls are empty or no path is found | Treat the result as inconclusive about runtime behavior; calls are matched from source, not executed |
| Review says the diagram is stale | Refresh after source/files/configuration changed, even if automatic refresh is disabled |
| A baseline is incompatible | Return to the same view/scope/workspace/file/function context, or explicitly replace it |
| A saved view or pin is missing/ambiguous | Refresh the relevant context; renamed/moved/changed declarations may need a new view or pin |
| A save, query, syntax parse or image exceeds a limit | Read the refusal, narrow the relevant scope or simplify the presentation; the active graph is retained |
| Arrangement or analysis failed | Read the panel message and notes, then retry after resolving the reported prerequisite |
| "Expanding … would show … items" or "… relationships" | The request would show too many items or relationships at once (20,000 items or 100,000 relationships); search for what you need or expand a smaller group. JSON export still contains every item |
| "Calls to and from other files are still being resolved" | The file diagram opened before the workspace was read completely; it fills in automatically |
| "General arrangement" or "compact arrangement" in **Diagram details** | The diagram could not use its own arrangement or is very large; every card and connection is kept |
| The first start after updating reads every file again | The source index format changed; each workspace is read once again. A committed `.codebase/index.json` from an earlier version is ignored until a trusted workspace with `codebase.index.location` set to `repository` rewrites it; until it is recommitted, a fresh clone reads every file once |

## Local data and team use

Analysis runs on the extension host; layout runs in the bundled local worker. Codebase makes no external network requests or source uploads during analysis and layout. It does not execute the analyzed program, restore its packages or modify/save its source. Deliberate source navigation opens the current range; explicit export writes the file you choose. Saved views, pins, the captured baseline and, by default, the source index remain in workspace-local extension storage; only `codebase.index.location` set to `repository`, or a configuration file you confirm in **Codebase: Connect Coding Agent**, writes a file into your workspace. The index for coding agents is kept in the cache directory of your system.

Use named views for your own repeated investigations, Git/baseline findings as supporting review evidence, and exported diagrams in your organization's existing documents. Codebase supplies static evidence and navigation; engineering review still determines whether a proposed change is correct.

For help, see [Support](../SUPPORT.md) or report an issue in the [public repository](https://github.com/voidaliot/codebase/issues). Desktop and remote Node hosts are supported; a browser extension host for vscode.dev is not provided.

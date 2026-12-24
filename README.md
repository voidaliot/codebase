# Aliot Codebase

Explore your codebase through interactive diagrams of structure, calls, program flow and module dependencies, right inside VS Code. Start with a workspace overview, follow a connection, and jump to the exact source without losing your place.

[![Workspace structure with three open folders, their classes with attributes and operations, the source index and the properties of a selected method](docs/images/01-workspace-structure.png)](docs/images/01-workspace-structure.png)

*Open folders, files and classes in place, and see where a declaration is defined and what it is connected to. The screenshots show a small sample project. Select an image to view it at full size.*

## Get started

1. In **VS Code 1.96 or newer**, open Extensions, search for **Aliot Codebase** by **voidaliot**, and install it. Open a folder or multi-root workspace.
2. Open the **Codebase** icon in the Activity Bar to browse the source index, or run **Codebase: Open Workspace Diagrams** from the Command Palette.
3. Choose **Structure**, **Call graph**, **Program flow** or **Modules**.
4. Expand a package and select a class, module or function in the sidebar to open its diagram. Selecting a function opens its inside flow directly.

For a single file, use the **Codebase: Open File Diagrams** icon in the editor toolbar. You can also select **Show diagram** above a declaration to open its structure or function flow beside your code.

If the publisher supplies a VSIX, install it with `code --install-extension codebase-vsc-ext-0.17.0.vsix` or **Extensions: Install from VSIX…**.

Open **Language health** to check available capabilities and setup guidance. The [user guide](docs/user-guide.md) walks through each feature, command and setting.

## Explore with a coding agent

Run **Codebase: Connect Coding Agent** to give Claude Code, Codex or another agent the source index of your project. For Claude Code and Codex it can install a small plugin that also tells the agent when to use the tools. Ten read-only MCP tools find declarations, read source, follow callers and events, tell what happens when a function runs and compare changes, in every supported language and with VS Code closed. Ask how something works, and the agent can show you a diagram of it. For TypeScript and JavaScript they also list references and implementations. Answers cite file and line and say what is uncertain. See [setup, tools and limits](docs/user-guide.md#connect-a-coding-agent).

For TypeScript and JavaScript, the extension also includes a [shell command](docs/user-guide.md#discover-saved-code-from-a-shell) that traces an export to its imports, calls and possible tests.

## Explore from workspace to function

| View | Use it to |
| --- | --- |
| **Structure** | Understand how packages, modules, classes and functions fit together. |
| **Call graph** | Follow discovered calls, explore callers and callees, and find directed call paths. |
| **Program flow** | Browse workspace functions and inspect the statement flow of a selected function. |
| **Modules** | Inspect imports, cycles and configured dependency boundaries in every supported language. |

The **Source index** under the Codebase icon lists your code the way it is organized, not the way it is stored: Java, Kotlin, C# and PHP types under their package or namespace, Go declarations under their package with receiver methods inside their type, and TypeScript, JavaScript, Python and other modules under their directory. Only supported source files appear. Fields and properties are hidden until you choose **Show All Items**. The tree stays in place while you open files, classes and functions, its expanded branches are kept, and selection follows diagram navigation. Select the workspace root to return to the overview; use a row's **Open Source** action for its source range.

The index is built inside the extension from your source text, without waiting for a language server, and is kept between sessions, so the browser and diagrams appear at once when you reopen a window. Switching files shows the new file's diagram without a loading screen, even while the workspace is still being read, and diagrams update as you type, including unsaved edits, keeping your selection, zoom and expanded groups in place. Set `codebase.index.location` to `repository` to keep the index in `.codebase/index.json` in each workspace folder: commit it and a fresh clone opens with a ready index. **Codebase: Clear Local Index Cache** reads every file again. Diagrams follow your light, dark or high-contrast theme.

The diagram uses the whole panel, with views, file selection, symbol search, refresh and export in one row above it. Lines are curved and get stronger the more calls or imports they stand for. In a busy diagram the weaker ones step back. Open folders are framed groups; the minus in the frame closes them again. **Modules** opens the largest folders for you as long as the map stays readable.

Structure shows members as rows inside their class or file box, and call graphs are arranged in layers grouped by class and file. Function cards and member rows in Structure and call graphs, and **Properties**, show each function's complexity: one plus the decision points of its own body, such as conditions, loops, cases, catches and `&&`/`||`. It is a count from the source, not a quality verdict.

Workspace analysis skips hidden files and folders and respects saved `.gitignore` files. In `.vscode/settings.json`, set `"codebase.files": { "mode": "parse", "patterns": ["src", "tests"] }` to include only those directories, or use `"ignore"` to skip matching paths. [See file selection examples](docs/user-guide.md#choosing-workspace-files).

Workspace diagrams retain every included source file and discovered declaration. Collapsing groups and filtering the view control what you see; exclusions and configured file limits remain explicit. When a request would show too many items at once, a message says so and suggests searching or expanding a smaller group; JSON export still contains everything.

## Investigate a change

- **Explore impact:** follow direct or transitive callers and callees, or find a shortest discovered directed path between two symbols.
- **Review source changes:** compare current code, including unsaved edits, with a local Git commit.
- **Compare diagrams:** capture a baseline, make a change, then inspect added or removed declarations and relationships.

[![Call graph with the direct and indirect callers of one function highlighted and listed under Change impact](docs/images/02-call-impact.png)](docs/images/02-call-impact.png)

*What could a change of `volumeDiscount` affect? Its direct and indirect callers stay in the foreground, and the list leads to each of them.*

Call graphs come from the source index: each call is matched to a declaration by its name, the declared type of the variable, parameter or field it is called on, the imports of its file, its package and the supertypes of its class. This is instant and works with closed files, but it is not a compiler: calls through dynamic dispatch, reflection, overloads with the same name or untyped values may be missing or point at an overridden declaration, so an absent path does not prove that a change has no runtime impact. Set `codebase.calls.resolver` to `languageServer` to ask your language tools for every call instead; this is more precise for overloads and dynamic dispatch but much slower, especially for Java. In that mode, `codebase.calls.scope` and `codebase.calls.typescriptResolver` choose which queries run and how TypeScript and JavaScript calls are resolved. A captured baseline compares the diagram you saved; it does not reconstruct a historical call graph from Git.

## Look inside a function

Select a function in the **Source index**, open **Program flow**, or use a declaration's **Show diagram** link to inspect branches, loops, returns and cleanup paths. A condition is a six-sided step with its outcomes written on the lines: **[true]** in green, **[false]** in amber, **[next]** and **[done]** for loops. The main path runs straight down, and an early return stands to the right of its condition. Loops, try/catch/finally and switch statements are boxes around their bodies, and a box collapses to a single card. Pick another function of the file in the toolbar. Select a statement to return to its source.

When a step calls another function of your workspace, **Show called flow** draws that function's own flow inside the step, or opens it as its own diagram. Switch the flow from **Steps** to **Sequence** to see how the function works together with others: one line for each module, class or function, the calls between them in order, and the conditions, loops and events on the way.

[![Source code beside its program flow with a guard clause, a loop, a switch and the cleanup in finally](docs/images/04-detailed-flow.png)](docs/images/04-detailed-flow.png)

*Every path through a function beside its source: the early return, the loop, the three cases and the cleanup that always runs.*

Flow diagrams and sequences describe static source paths, not a recorded run. Unsupported or approximate behavior is explained in diagram notes.

## Save your place and share findings

- Save named views with their scope, layout, expansion, search and selection.
- Pin important symbols and use back/forward history to return to recent diagram contexts.
- Export the **complete included graph as JSON**, or the **visible diagram or current viewport as SVG or PNG**.

Saved views and pins stay local to the workspace. Share exported diagrams through your existing documentation and code review tools.

## Language support

Structure, call graphs and the source index are built in for every listed language; no language extension is needed for them. Program flow is built in for all 13 languages too. It shows decisions, loops, cases, exception handling and jumps without any installed tool. For some languages an installed tool makes it more precise:

| Languages | Program flow |
| --- | --- |
| TypeScript and JavaScript, including JSX and TSX | Built in |
| Dart, Ruby and PHP | Built in; no SDK or runtime needed |
| Python, Java, Kotlin, C# and Go | Built in; more precise with the installed Python, JDK, Kotlin, .NET or Go tools |
| C and C++ | Built in; more precise with clangd |
| Rust | Built in; more precise with rust-analyzer |

Without the installed tool, the flow is read from the text of the file alone. It does not expand macros, and code it does not recognize stays one plain step. See the [language setup guide](docs/languages.md) for required extensions, optional toolchains and language-specific limits.

## Local analysis

Codebase's analysis and diagram layout make no external requests, upload no source and do not run the analyzed program. Source navigation preserves unsaved buffers.

Codebase supports desktop VS Code and remote workspaces, including SSH, WSL and containers. Configure optional syntax tools on the machine where the extension runs. Browser-only hosts such as vscode.dev are not supported.

Optional external syntax tools require a trusted workspace. Git review requires a trusted filesystem workspace and **Git 2.45 or newer**; it reads local objects without fetching, checking out files or changing the Git index.

## Help and feedback

- [User guide](docs/user-guide.md): illustrated workflows, commands, settings and troubleshooting
- [Language setup](docs/languages.md): extensions, optional tools and capability limits
- [Changelog](CHANGELOG.md): features and fixes by version
- [Report an issue](https://github.com/voidaliot/codebase/issues): bugs, feature requests and questions
- [Support](SUPPORT.md): what to include when reporting a problem

## License

[Freeware License](LICENSE): free to use for personal, educational and commercial purposes. Modification and redistribution of the extension are restricted. Bundled third-party components retain their own licenses and notices.

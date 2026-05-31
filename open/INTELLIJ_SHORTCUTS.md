\# IntelliJ IDEA Shortcuts & Options — Reference and Pro Tips

This document is a practical reference for IntelliJ IDEA shortcuts (macOS and Windows/Linux), the main Preferences/Options panes and what they do, how to change keybindings, and how an experienced developer uses the IDE. It's a curated, actionable cheat-sheet — not literally every single keybinding shipped by IntelliJ, but the commands and options you'll use daily and the places to customize or discover further bindings.

> Note: macOS uses ⌘ (Command) and ⌥ (Alt / Option). On Windows/Linux replace ⌘ with Ctrl and ⌥ with Alt (or Ctrl+Shift where listed as such). Where the same shortcut differs, both variants are shown.

---

## How to use this file
- Quick lookup: scan the section headings (Navigation, Editing, Refactoring, Debugging, VCS, Tools).
- Want to customize a shortcut? See "Changing Keybindings" below.
- Want to learn by doing? Install the Key Promoter X plugin to get interactive hints that tell you the keyboard shortcut for actions you use with the mouse.

---

## Quick reference (most used shortcuts)
- Search / Navigation
  - Search Everywhere: Double Shift
  - Find Action / Run Command: ⌘⇧A (Ctrl+Shift+A)
  - Go to Class: ⌘O (Ctrl+N)
  - Go to File: ⇧⌘O (Ctrl+Shift+N)
  - Go to Symbol: ⌥⌘O (Ctrl+Alt+Shift+N)
  - Navigate to Declaration: ⌘B or ⌘Click (Ctrl+B / Ctrl+Click)
  - Back / Forward: ⌘[ / ⌘] (Ctrl+Alt+Left / Ctrl+Alt+Right)

- Searching in file / project
  - Find in File: ⌘F (Ctrl+F)
  - Replace in File: ⌘R (Ctrl+R)
  - Find in Path (project): ⇧⌘F (Ctrl+Shift+F)
  - Replace in Path: ⇧⌘R (Ctrl+Shift+R)

- Editing
  - Basic code completion: ⌃Space (Ctrl+Space)
  - Smart completion: ⌃⇧Space (Ctrl+Shift+Space)
  - Reformat code: ⌥⌘L (Ctrl+Alt+L)
  - Optimize imports: ⌃⌥O (Ctrl+Alt+O)
  - Duplicate line: ⌘D (Ctrl+D)
  - Delete line: ⌘⌫ (Ctrl+Y)
  - Move line up/down: ⌥⇧↑ / ⌥⇧↓ (Alt+Shift+Up/Down)
  - Toggle comment: ⌘/ (Ctrl+/)
  - Multi-caret: ⌥Click or ⌥⌘G (Alt+Click or Ctrl+G variants)

- Refactorings
  - Rename: ⇧F6 (Shift+F6)
  - Extract Method: ⌘⌥M (Ctrl+Alt+M)
  - Extract Variable: ⌥⌘V (Ctrl+Alt+V)
  - Inline: ⌥⌘N (Ctrl+Alt+N)
  - Change Signature: ⌘F6 (Ctrl+F6)
  - Safe Delete: ⌥⌘Delete (Ctrl+Alt+Delete)

- Running & Debugging
  - Run: ⌃R (Ctrl+R) or ⌃⌥R (Ctrl+Alt+R) depending on config
  - Debug: ⌃D (Ctrl+D) or ⌃⌥D
  - Toggle breakpoint: ⌘F8 (Ctrl+F8)
  - Step Over / Into / Out: F8 / F7 / ⇧F8 (F8/F7/Shift+F8)
  - Evaluate expression: ⌥F8 (Alt+F8)
  - Resume program: ⌥⌘R (Ctrl+Alt+R)

- Version Control (VCS)
  - Commit: ⌘K (Ctrl+K)
  - Update Project: ⌘T (Ctrl+T)
  - VCS Operations Popup: ⌘V (Ctrl+V) or ⌘9 (Ctrl+9 for tool window)
  - Show Diff: ⌘D (Ctrl+D) when comparing revisions

- Misc / Productivity
  - Recent files: ⌘E (Ctrl+E)
  - Recent edited files: ⇧⌘E (Ctrl+Shift+E)
  - Toggle terminal: ⌥F12 (Alt+F12)
  - Split/unsplit editor: ⌘⇧[ / ⌘⇧] (Ctrl+Shift+— variations)
  - Run context action / intention: ⌥Enter (Alt+Enter)

---

## Navigation (detailed)
- Search Everywhere (Double Shift)
  - Purpose: find files, classes, symbols, actions, settings — one place to jump anywhere.
  - Pro tip: press Double Shift and type className#method to jump directly to a method.

- Find Action (⌘⇧A / Ctrl+Shift+A)
  - Purpose: run any IDE action by name (find refactorings, toggles, plugins commands).
  - Use when you can't remember a shortcut but know the command name.

- Go to File/Class/Symbol
  - Purpose: fast keyboard-driven navigation.
  - Pro tip: use CamelHumps matching and wildcards (e.g., *ServiceImpl) and prefix with `#` to search members.

- Bookmarks: F11 / ⌘F3 etc.
  - Purpose: mark positions you come back to across files and projects.
  - Use mnemonic bookmarks (Shift+F11) to assign a quick-visit number.

- Navigation History and Context
  - Back/Forward, Recent Files (⌘E), Recently Edited (⇧⌘E) let you move fast without re-searching.

---

## Editing & Code Completion
- Basic vs Smart completion
  - Basic (⌃Space): language-aware suggestions.
  - Smart (⌃⇧Space): type-specific suggestions (e.g., methods returning required type).

- Intentions and Quick-fixes (⌥Enter)
  - Purpose: apply inspections, generate code patterns (convert loops, simplify expressions).
  - How an expert uses it: use Alt+Enter immediately when the IDE hints an inspection — it often applies a safe, well-tested transformation.

- Live Templates
  - Purpose: fast code generation (e.g. `sout` -> System.out.println()).
  - Pro tip: create templates with variables and contexts for your stack. Use prefix and Tab to expand.

- Code Folding and Structural Selection
  - Use ⌥⇧↑/↓ (Expand/Shrink selection) to select expression blocks quickly.

---

## Refactorings and Safe Changes
- Rename (⇧F6)
  - Purpose: rename symbol across references, files, tests.
  - Pro tip: press Preview when renaming across the project to review rename locations.

- Extract Method/Variable (⌥⌘M / ⌥⌘V)
  - Purpose: break down large methods; improve readability and reuse.

- Change Signature / Inline / Move
  - Purpose: keep codebase consistent when you restructure APIs.
  - Experienced approach: run Change Signature with the "Preview" and "Search in comments and strings" options on for public APIs.

---

## Running, Debugging & Profiling
- Run Configurations
  - Purpose: define how to run apps, tests, services.
  - Tip: use templates to create consistent run configs and share them with .idea/runConfigurations if needed.

- Breakpoints and conditional breakpoints
  - Toggle: ⌘F8
  - Conditional: right-click a breakpoint and set a condition or log expression; avoids stopping dozens of times.

- Logpoint style breakpoints
  - Use logging-only breakpoints to print state without stopping execution.

- Hot-swap / Reload code
  - With JVM debug, hot-swap replaces method bodies. For larger changes prefer restart or use Spring DevTools for hot reload.

- Evaluate Expression (⌥F8)
  - Inspect and change runtime values while debugging.

---

## Version Control (VCS) & Code Review
- Local Changes window (⌘9 or VCS menu)
  - Stage / Commit / Rollback changes. Use Shelve (temporary stashing) for quick context switches.

- Annotate (Blame) file: Right-click gutter -> Annotate
  - Purpose: see who changed lines and commit messages.

- Git operations
  - Update Project (⌘T), Push (⌘⇧K), Pull, Merge, Rebase available from VCS menu or keymap. Use interactive rebase from terminal or the Git tool window for complex history edits.

- Diff and Patch
  - Show Diff (select files or commits) and create patches for code review outside the VCS host.

---

## Important Preferences / Options (what they do and why you care)
Open Preferences: ⌘, (Ctrl+Alt+S on Windows/Linux)

- Appearance & Behavior
  - Purpose: Theme (Darcula), UI rendering, menus, quick documentation placement.
  - Pro tip: change IDE font and line spacing to reduce eye strain.

- Keymap
  - Purpose: customize and inspect all shortcuts.
  - How to change: search action, right-click -> Add Keyboard Shortcut, handle conflicts with "Replace" or "Remove".
  - Export/Import: use the gear icon to export keymap XML and reuse across machines.

- Editor
  - General (caret movement, virtual space), Code Style (formatting rules), Inspections (static analysis severity), Live Templates, File Types.
  - Pro tip: sync Code Style with your project (share .editorconfig or IDE settings in VCS).

- Plugins
  - Install productivity plugins: Key Promoter X, IdeaVim (if you use Vim bindings), Lombok plugin, Rainbow Brackets, Markdown support.

- Version Control
  - Configure Git, Mercurial; define commit behavior (sign-offs, auto-crlf), and background fetch.

- Languages & Frameworks
  - Configure language-specific settings (JDKs, SDKs, annotation processors, framework-specific options like Spring support).

- Build Tools (Maven / Gradle)
  - Importing, auto-sync, delegating build/run to Gradle, and configuring wrapper.

- Tools
  - Terminal: shell path, start directory; External Tools: run scripts from the IDE; SSH and Deployment settings.

- Database
  - Data sources, drivers, query console and schema viewer. Useful to run quick SQL and inspect DB from IDE.

- Experimental Features & Registry
  - Try cutting-edge features (but be careful on production-critical setups).

---

## How to change and customize shortcuts (step-by-step)
1. Preferences -> Keymap (⌘, -> Keymap)
2. Search the action name (e.g., "Reformat Code" or "Find Action").
3. Right-click the action -> Add Keyboard Shortcut.
4. When a conflict occurs, choose: Remove, Replace, or Add with different modifier.
5. Export your keymap via the gear icon so you can reuse or commit it.

Advanced: Add shortcuts for plugin actions or external tools; assign shortcuts to macros (record macro, then bind it in Keymap).

---

## Macros and Live Templates
- Macros
  - Record repetitive editor actions: Edit -> Macros -> Start Macro Recording.
  - Bind recorded macros to keys via Keymap.

- Live Templates
  - Create templates for common code idioms (unit tests, DTOs, logging statements).
  - Use variables like $END$, $SELECTION$ for placeholders and contexts to limit when a template is available.

---

## Experienced Developer Workflows and Tips
- Navigation-first workflow
  - Learn Double Shift, Go to Class/File/Symbol, and Recent Files; navigate instead of browsing the project tree.

- Keep your hands on the keyboard
  - Use Find Action when you forget shortcuts. Gradually memorize by using Key Promoter X.

- Refactor fearlessly
  - Use built-in refactorings (Rename, Change Signature, Extract) instead of hand-editing cross-file changes.

- Use inspections as a teammate
  - Turn on helpful inspections and configure their severity; fix issues proactively using Alt+Enter.

- Tests and TDD
  - Run tests from gutter icons, use hotkeys to rerun last run, and jump from failure to source quickly.

- Debug smarter
  - Use conditional breakpoints, evaluate expressions, step filters, and logging-only breakpoints to reduce noise.

- Keep IDE responsive
  - Turn off heavy inspections for very large files or mark folders as excluded.

- Use the integrated terminal and local run configs for quick cycles, but run CI builds from command-line when reproducing CI-specific failures.

- Learn a small set of high-leverage shortcuts well (Search Everywhere, Find Action, Navigate to Class/File, Run/Debug, Extract Method, Rename).

---

## Plugins that shorten the learning curve
- Key Promoter X — shows shortcuts for mouse actions
- IdeaVim — modal editing (if you use Vim)
- AceJump / QuickJump — super-fast single-key navigation
- GitToolBox — enhanced Git integration
- Save Actions — format/optimize imports on save
- Lombok Plugin — if using Lombok annotations

---

## Quick troubleshooting
- Keybinding not working? Check Keymap conflicts; OS-level shortcuts (e.g., global screenshot) might override — change macOS System Preferences.
- IDE slow? Increase heap in Help -> Change Memory Settings, disable heavy plugins, invalidate caches (File -> Invalidate Caches / Restart).
- Formatting differs between developers? Use .editorconfig or share IDE code style settings via VCS.

---

## Appendix: Useful menu paths (where to find things)
- Preferences: IntelliJ IDEA -> Preferences... (⌘,)  
- Keymap: Preferences -> Keymap  
- Live Templates: Preferences -> Editor -> Live Templates  
- Inspections: Preferences -> Editor -> Inspections  
- Plugins: Preferences -> Plugins  
- Version Control: Preferences -> Version Control  
- Terminal: View -> Tool Windows -> Terminal (Alt+F12)

---

If you want, I can:
- Export a printable 2-column cheat sheet PDF from this file.
- Generate a custom keymap file with your preferred mappings.
- Produce a condensed one-page cheat sheet image optimized for a desk printout.

File created: `INTELLIJ_SHORTCUTS.md` at the project root.


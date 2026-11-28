# Vera

A git-aware file editor for iOS, iPadOS and macOS, written in Swift and SwiftUI. Part of the Mira ecosystem.

I am an architect who builds. I make Vera with AI coding assistants, mostly [Claude Code](https://claude.com/claude-code): I design the app, review the result and test it, and the assistants write the code. Vera is on the App Store and in active development. It is provided as is, with no warranty (see the [license](LICENSE)). Keep backups of anything you care about, and do not rely on Vera as the only copy of your files.

**No vaults, no projects.** Vera works directly on the files in a folder you choose (iCloud Drive or local) and, opt-in, on files in your **GitHub repositories**. Any file Vera can open (Markdown, code, JSON/YAML, plain text) is editable, not just read-only.

**Open source.** The full source is public on GitHub: see the [repository](https://github.com/mabaeyens/vera-apps) to browse the code or read the [privacy policy](PRIVACY.md).

See [CHANGELOG.md](CHANGELOG.md) for recent changes.

## Download

- **macOS**: the `.dmg` on the [Releases page](https://github.com/mabaeyens/vera-apps/releases/latest) is signed with a Developer ID and notarized by Apple (the notarization ticket is stapled to the `.dmg`), so no App Store is needed.
- **iOS / iPadOS**: [Vera on the App Store](https://apps.apple.com/app/id6768027447). A public [TestFlight beta](https://testflight.apple.com/join/AyS6RfM8) is also available.

## Screenshots

<p>
<img src="AppStore/screenshots/iphone-6.9/02-markdown-preview.png" width="220" alt="Rendered Markdown with a table and code block">
<img src="AppStore/screenshots/iphone-6.9/04-outline.png" width="220" alt="The document outline sheet">
<img src="AppStore/screenshots/iphone-6.9/05-editor.png" width="220" alt="The syntax-highlighted editor">
</p>

## Features

These are what the code implements. I have not tested every one on every device, and bugs are tracked in [BACKLOG.md](BACKLOG.md).

- **Browse**: a recursive file tree of the files Vera can open in your chosen folder (Markdown, code, JSON/YAML, plain text, images); the local folder and each GitHub repo use the same disclosure chevron; folders load lazily; per-language icons
- **GitHub (opt-in)**: connect a repo with a fine-grained token; browse its file tree in the sidebar, open files in tabs next to your local files, create new ones, edit them, then **commit** to the branch or **open a pull request**; **What Changed** shows a diff and recent commit history when a file moved on. The token stays in the device Keychain and the list of connected repos syncs through iCloud. GitHub.com only; GitHub Enterprise Server is not supported
- **Read**: a native text view (UITextView/NSTextView) with cross-block selection and rich-text copy; syntax-highlighted code blocks and code files (Highlightr); table rendering; pinch-to-zoom on images, and zoom controls on macOS
- **Edit**: every supported file type is editable, with a syntax-highlighted editor and adjustable font size; the Edit button (or ⇧⌘P) switches modes; new empty files open in edit mode; the Markdown formatting bar (undo/redo, bold, italic, heading, Atlas, more) shows only for `.md` files
- **Open files**: there is no tab bar; open documents live in the sidebar's "Open Files" section; an open document keeps its editor, scroll position and mode when you switch away and back
- **Go to File**: a fuzzy file switcher over the open folder (⌘P with a keyboard, "Go to File…" in the ••• menu on a phone)
- **Outline**: a sheet of the document's headings with a jump to any of them
- **Links**: relative links, section links (`other.md#second-part`) and `[[wikilinks]]` open the target in the app. Links that point outside the opened folder are not followed
- **Rename**: rename a file from the sidebar context menu; open documents, pinned and recent entries follow it, and a rename does not overwrite an existing file
- **Lists**: bullet, numbered, task and quote lists continue on Return and an empty item ends the list; Tab and Shift-Tab indent and outdent list lines
- **Search**: search the open folder from the sidebar (filenames and content; skips `node_modules`, `.git` and anything in `.gitignore`); ⌘F finds and replaces inside a document
- **Safe saving**: if a file changes on disk while it is open (a `git pull`, another editor, iCloud), autosave does not overwrite it; the notice offers Reload or Overwrite
- **Atlas**: tap-to-insert Markdown syntax snippets for Markdown files
- **Linter**: Markdown syntax warnings while editing, with a toggle in Settings; **Auto-fix** repairs heading spacing, collapses blank lines, strips trailing whitespace and replaces smart quotes and dashes
- **Remove Formatting**: strip Markdown from selected text via the context menu
- **Focus Mode**: hides the formatting bar and linter (and the sidebar on Mac)
- **Icon Guide**: a reference of the icons in the app, from the ••• menu
- **New file**: create a Markdown, text, JSON or YAML file in a folder from the sidebar
- **Open file**: open a file directly without selecting a folder first, from the sidebar or Finder (macOS). A file opened this way has no folder tree around it until you grant its folder
- **Reset**: "Reset Vera" clears the folder selection without deleting files, from the About sheet
- **Offline**: edits to local files do not need a connection; iCloud sync is done by the system, not by Vera
- **Dark / light**: follows the system appearance

## Identity

| Field | Value |
|-------|-------|
| Bundle ID | `com.mab.Vera` |
| GitHub | `git@github.com:mabaeyens/vera-apps.git` |
| Swift | 6, Xcode 26+ |
| Minimum iOS | 26.4 |
| Minimum macOS | 26.4 |

For architecture, source layout, and technical decisions see [PROJECT.md](PROJECT.md).

## Testing

There is a UI test suite in `Vera/VeraUITests`. It runs on a simulator or a physical device against a throwaway fixture folder that a debug build seeds inside its own sandbox (`-VeraUITestSeed YES`), so it needs no access to your files:

```bash
SIM=<simulator-udid> bash scripts/ui-tests.sh                  # whole suite on a simulator
DEVICE=<device-udid> TESTS="FeatureUITests" bash scripts/ui-tests.sh   # one class on a device
```

`StoreScreenshotTests` regenerates the App Store screenshots from a sample docs repo (`-VeraUITestStore`); the current set is in `AppStore/screenshots`. I do not have a coverage figure or a record of the suite passing on every release. My last full run, on an iPhone 17 simulator, passed 23 of 24 tests; `testOutlineJumpInTheEditor` failed because the Outline button was not found.

## Privacy

Vera has no server of its own and no analytics or crash-reporting code. If you connect GitHub, it talks directly to `api.github.com` with your token. See [PRIVACY.md](PRIVACY.md).

## License

[MIT](LICENSE) © Miguel A. Baeyens. No account is needed to use Vera.

# Privacy Policy — Vera

_Last updated: 27 December 2026_

Vera is built privacy-first, and this policy is short because there is very little to say.

## The short version

- **No account. No sign-up. No tracking. No analytics. No ads.**
- **No servers of mine.** Vera has no backend. There is no "Vera cloud" to send anything to.
- **Your files stay yours.** Vera reads and writes the Markdown files in the folder you
  choose, in your iCloud Drive or on your device. They never pass through me.
- **Open source.** The full source is on GitHub, so you can verify every word of this:
  <https://github.com/mabaeyens/vera-apps>

## What data Vera collects

None. Vera does not collect, transmit, or sell any personal data. I couldn't if I wanted to:
there is no server and no analytics SDK.

## Data that stays on your device

- The folder you pick is remembered via a security-scoped bookmark stored in your device
  **Keychain**.
- Small preferences (font size, linter on/off, focus mode, last-opened files) live in the
  app's local settings.

Both stay on that device. Neither is synced, and neither reaches me.

## The only network activity

Vera makes no network calls of its own, with two honest exceptions:

1. **Remote images in your Markdown.** If a file you open references an image by URL
   (`![](https://…)`), Vera fetches that image to display it — exactly like a web browser.
   This goes directly to the image's host, not to me. If you never open such files, this
   never happens.
2. **GitHub (opt-in).** When you connect a repository, Vera talks directly to GitHub's API
   using an access token, obtained either by pasting a fine-grained personal access token
   **you** create, or by signing in through GitHub's own OAuth Device Flow (you approve a
   code on github.com and GitHub issues the token directly to the app). Either way, the
   token is stored only in your device Keychain — it never syncs anywhere, not even via
   iCloud, and never passes through any server of mine. The *list* of repositories you've
   added syncs across your own devices through iCloud's key-value store, under your Apple
   ID, never to me. Disconnecting a repository takes it off that list but does not delete
   the token, and there is no sign-out button yet. To cut Vera off, revoke the token on GitHub
   (under Settings: Applications if you signed in, Developer settings if you pasted your own).

## Children's privacy

Vera collects no data from anyone, including children.

## Changes

If this policy ever changes, the update will land in this file in the public repository,
with the date above.

## Contact

Questions or concerns: open an issue or discussion at
<https://github.com/mabaeyens/vera-apps>.

# Tab Vault

Drag your tabs into a vault and bring them back exactly as you left them: same page, same scroll position, same video time.

![icon](icons/icon128.png)

## Features
- **Drag and drop**: drag a tab card into the drop area and it is saved to *Quick Stash*.
- **Save all**: store every tab in the window as one dated stack.
- **Resume where you paused**: restores each page's scroll position and the playback time of any video or audio (paused at the same second).
- **Stacks**: expand a stack to open one tab or the whole set. Drag more tabs onto an existing stack.
- **Private**: everything stays on your device in `chrome.storage.local`. No accounts, no servers, no tracking.

## Install
Chrome can't load a `.zip` directly, so you have to unzip it first.

1. **Download** the extension: on this page click **Code → Download ZIP** (or download `tab-vault.zip` from **Releases**).
2. **Unzip it**: right-click the zip file and choose **Extract All** (Windows) or double-click it (Mac). You'll get a folder.
3. **Open the right folder**: go inside until you see `manifest.json` and `popup.html`. If you see another folder with the same name, open that one. This is the folder you need.
4. Open Chrome and go to `chrome://extensions`.
5. Turn on **Developer mode** (top right).
6. Click **Load unpacked** and select the folder that contains `manifest.json`.
7. Click the puzzle-piece icon in the toolbar and **pin** Tab Vault.

Works in Chrome, Edge, Brave and other Chromium browsers.

> Don't delete or move the unzipped folder afterwards. Chrome runs the extension from that folder.

## How to use
1. **Save a tab**: click the Tab Vault icon, then drag a tab card from the **Open tabs** list into the **Drop a tab here** area. It's saved to *Quick Stash*.
2. **Save everything**: click **Save all** to store every tab in your window as one stack.
3. **Keep or close**: the **Close tab after saving** switch controls whether saved tabs are closed.
4. **Open your vault**: switch to the **Vault** tab to see your stacks. Click a stack to expand it.
5. **Restore**: click **Restore** to reopen the whole stack, or **Open** on a single tab. Each page comes back at the same scroll position, and videos return to the same timestamp, paused.
6. **Add to a stack**: in the **Open tabs** view, drag a tab onto an existing stack in the Vault to add it.
7. **Delete**: use the ✕ button to remove a tab or a whole stack.

## How it works
| File | Job |
|---|---|
| `manifest.json` | Manifest V3 config and permissions |
| `popup.html / popup.css / popup.js` | The UI: tab list, drag and drop, vault, animations |
| `background.js` | Service worker that reopens tabs and re-applies scroll and media time |

When you save a tab, a small script reads `scrollX`, `scrollY` and the first playing media element's `currentTime`. On restore the tab is reopened, and once it finishes loading the state is applied again a few times to handle late-loading pages.

## Permissions
- `tabs`: list and open tabs.
- `scripting` + `<all_urls>`: read scroll position and media time from pages, and restore them.
- `storage`: save your stacks locally.

## Known limits
- Chrome doesn't let extensions accept drags from the browser's own tab strip, so you drag the cards inside the popup.
- Protected pages (`chrome://`, Web Store) are saved without scroll or media time.
- Form input is not saved yet.

## Roadmap
- [ ] Rename stacks
- [ ] Search across the vault
- [ ] Export / import backup
- [ ] Keyboard shortcut to save the current tab
- [ ] Save form input

## Privacy
Tab Vault collects nothing. Saved tabs never leave your browser.

## License
MIT

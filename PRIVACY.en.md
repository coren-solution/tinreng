# Your data

[Tiếng Việt](PRIVACY.md)

Applies to Tinreng 0.1.x.

| What Tinreng keeps | Where | How to delete it |
|---|---|---|
| Your last 20 results: title, answer, file paths, links, preview images | Only on your Mac, in `~/Library/Application Support/TrungKetQua/` | Open the recent list and clear it. Your original files are not touched |
| Clipboard history: text, images, links and files you copied in any app, up to 50 items | Only in the app's memory, never written to disk. Gone after 8 hours or when Tinreng quits | Open the clipboard list and clear it |
| Clipboard items you pin | `ghim.plist` in the same folder, **not encrypted**, readable only by your Mac account. Kept until you unpin them | Remove each pinned item. Clearing the list leaves pinned items alone |
| Saved for later: the title, one sentence, and the link or path of documents you ask Claude to save, not their contents | `xem-sau.json` in the same folder | Remove each item in the list |
| Usage log: time and type of action, no contents | `nhat-ky.csv` in the same folder | Delete the file |
| Icons of the apps shown on buttons | Same folder | Delete the `icon` folder |

- Tinreng has no server and no accounts, and sends no usage data to its maker.
- Tinreng does not read what you type. It only asks macOS how long ago the last key was pressed, so that cards do not appear while you are typing.
- **Clipboard history is off by default.** Until you turn it on, Tinreng does not read your clipboard. Once on, the list may hold private things. Tinreng skips items that the source app marks as concealed, as many password managers do. If an app copies a password without that mark, it will show in the list. Do not pin passwords. To turn it off, right-click Tinreng. Claude has no tool that can read this list.
- **Notes on images:** your note, the position of the box and the file's path on your Mac (which may contain your Mac account name) leave the card only when you press send. If the chat runs in the cloud and your Mac has Claude Code signed in, Tinreng asks Claude Code to send the note straight to that chat, using your Claude account. If that fails, Tinreng copies the note to the macOS clipboard for you to paste. Tinreng does not read or keep your sign-in details.
- **Screen Recording permission** is only needed for the area capture button, and macOS only asks the first time you press it. Refusing leaves the rest working. The permission is given to Tinreng, not to the Claude app. Captures go to the clipboard only; no file is created.
- **Folder access:** when Claude puts a file from Documents, Desktop, Downloads or an external drive on a card, macOS may ask you. Tinreng only reads that file to preview it and sends it nowhere.
- Tinreng does not ask for Accessibility permission. While a list is open, it watches for a click outside so it can close. When outlining a button, it checks where the Chrome window is and watches for scrolling or clicks to know when to remove the outline. It does not read the page or record those clicks.
- Buttons on a card open an app, file, website or chat only when you press them. From there, that place's own terms apply.
- Your chats with Claude remain under Anthropic's policies. Tinreng does not change that.
- Results appear on your screen, so people nearby may see them. When sharing your screen, press the bell to mute Tinreng.

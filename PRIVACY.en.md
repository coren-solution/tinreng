# Your data

[Tiếng Việt](PRIVACY.md)

Applies to Tinreng 0.1.x. The table and notes below describe the Mac version; see [the end of this page](#windows-version) for Windows.

| What Tinreng keeps | Where | How to delete it |
|---|---|---|
| Your last 20 results: title, answer, file paths, links, preview images | Only on your Mac, in `~/Library/Application Support/TrungKetQua/` | Open the recent list and clear it. Your original files are not touched |
| Clipboard history: text, images, links and files you copied in any app, up to 50 items | Only in the app's memory, never written to disk. Gone after 8 hours or when Tinreng quits | Open the clipboard list and clear it |
| Clipboard items you pin | `ghim.plist` in the same folder, **not encrypted**, readable only by your Mac account. Kept until you unpin them | Remove each pinned item. Clearing the list leaves pinned items alone |
| Saved for later: the title, one sentence, and the link or path of documents you ask Claude to save, not their contents | `xem-sau.json` in the same folder | Remove each item in the list |
| Usage log: time, type of action and the steps taken when pasting a note, no contents | `nhat-ky.csv` in the same folder | Delete the file |
| Icons of the apps shown on buttons | Same folder | Delete the `icon` folder |

- Tinreng has no server and no accounts, and sends no usage data to its maker.
- Tinreng does not read what you type. It only asks macOS how long ago the last key was pressed, so that cards do not appear while you are typing.
- **Clipboard history is off by default.** Until you turn it on, Tinreng does not read your clipboard. Once on, the list may hold private things. Tinreng skips items that the source app marks as concealed, as many password managers do. If an app copies a password without that mark, it will show in the list. Do not pin passwords. To turn it off, right-click Tinreng. Claude has no tool that can read this list.
- **Notes on images and videos:** only when you press send does Tinreng copy the note to the macOS clipboard and open the chat in the Claude app. A note holds what you typed, the position of the box and the file's path on your Mac (which may contain your Mac account name). Claude gets it only when you press Return.
- **Permission to control the Claude app (Accessibility)** is only used to paste that note into the chat box. macOS asks the first time you send one; if you refuse, you paste it yourself. While pasting, Tinreng reads only the page address, the position of the text boxes and the text in the box it is about to paste into, all in the Claude app, so that it does not paste in the wrong chat. It does not keep or send any of that, never presses send, and does not read other apps. From macOS 27.3 you can allow it for the Claude app alone, under **System & App Protection Override**. On earlier versions it covers every app, under **Accessibility**. Both are in **System Settings > Privacy & Security**, where you can also turn them off.
- **Videos:** to play a video and take notes on the card, Tinreng keeps a copy of it, and of the frames you comment on, in its own folder. They are deleted when that result is cleared or drops out of your last 20.
- **Screen Recording permission** is only needed for the area capture button, and macOS only asks the first time you press it. Refusing leaves the rest working. The permission is given to Tinreng, not to the Claude app. Captures go to the clipboard only; no file is created.
- **Folder access:** when Claude puts a file from Documents, Desktop, Downloads or an external drive on a card, macOS may ask you. Tinreng only reads that file to preview it and sends it nowhere.
- While a list is open, Tinreng watches for a click outside so it can close. When outlining a button, it checks where the Chrome window is and watches for scrolling or clicks to know when to remove the outline. It does not read the page or record those clicks.
- **Sounds:** before playing one, Tinreng asks the system whether an app is using the microphone or playing audio, so it knows when to stay silent. It never opens the microphone, listens or records.
- Buttons on a card open an app, file, website or chat only when you press them. From there, that place's own terms apply.
- Your chats with Claude remain under Anthropic's policies. Tinreng does not change that.
- Results appear on your screen, so people nearby may see them. When sharing your screen, press the bell to mute Tinreng.

## Windows version

- Data is kept in the `.tinreng` folder in your user folder (`%USERPROFILE%`). Delete that folder to remove it.
- The area capture button opens the capture tool built into Windows; Tinreng does not capture anything itself.
- There is no clipboard history, no outlining in Chrome and no automatic pasting: notes are copied and you paste them.
- The interface runs on WebView2, a Windows component covered by Microsoft's own policies.

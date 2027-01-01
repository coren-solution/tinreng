# Tinreng

When Claude finishes something, the result appears in the corner of your Mac screen, whatever app you are in.

[Tiếng Việt](README.md)

![Two finished images shown at the bottom right of the screen, with Tinreng below them](anh/hai-anh.png)

> **Trial build.** Expect bugs and changes. The interface is in Vietnamese only for now. Tinreng is an independent app and is not made by Anthropic.

**You need:** a Mac with Apple silicon, macOS 13 or later (tested on 15, 26 and 27), and the [Claude desktop app](https://claude.com/download).

**Install:** download the latest `Tinreng-….mcpb` from [Releases](../../releases), double-click it with Claude open, and confirm. Then ask Claude: `Use Tinreng to show "Hello" on my screen.`

**If macOS blocks it:** this trial build is not notarized by Apple, so some Macs may refuse to open it. Whether to go on is your call. Click **Done**, open **System Settings > Privacy & Security**, scroll to Security and click **Open Anyway** next to Tinreng. The button is there for about an hour after the block. Only do this for a file from this Releases page, and do not turn off macOS protection or run Terminal commands to "fix" it. See [Apple's guide](https://support.apple.com/en-us/102445).

**Permissions:** none at install. macOS asks when they are needed: folder access when Claude puts a file from Documents, Desktop or Downloads on a card, and Screen Recording when you first use the area capture button. Refusing either leaves the rest working. macOS may ask again after an update.

**Cloud chats:** Tinreng runs on your Mac, so each new cloud chat has to be connected to your computer once.

**Data:** Tinreng has no server and sends nothing to its author. Your last 20 results stay on your Mac. See [PRIVACY.md](PRIVACY.md).

**May break:** the button that returns to the right chat relies on undocumented Claude links.

**License:** free to try, for personal use and at work. No resale, redistribution or modified versions. The source is not open. See [LICENSE](LICENSE).

Claude is a trademark of Anthropic. Mac and macOS are trademarks of Apple Inc. Chrome is a trademark of Google LLC. Tinreng is not affiliated with or endorsed by them.

<p align="center"><img src="anh/tinreng.png" width="112" alt="Tinreng's face: a black circle with two white eyes and a purple wave at the bottom"></p>

<h1 align="center">Tinreng</h1>

<p align="center">
  Hand Claude a task and get on with something else.<br>
  Tinreng tells you when it needs you.
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#install">Install</a> ·
  <a href="#your-data">Your data</a> ·
  <a href="#when-something-is-off">Help</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="README.md">Tiếng Việt</a>
</p>

<p align="center">
  <img src="anh/n-thu-en.svg" alt="Trial build">
  <img src="anh/n-may-en.svg" alt="Apple silicon, macOS 13 or later">
  <img src="anh/n-phi-en.svg" alt="Free">
</p>

<p align="center"><a href="../../releases"><img src="anh/nut-tai-en.svg" alt="Download for Mac"></a></p>

<p align="center"><a href="#install-on-windows-beta">On Windows? Try the beta</a></p>

<p align="center"><img src="anh/dau-trang-en.jpg" width="880" alt="While you write in a notes app, two images Claude just finished appear at the bottom right of the screen, with Tinreng below them"></p>

Tinreng is a small app in the corner of your Mac screen. When Claude finishes, hits an error or needs an answer, Tinreng shows it right away, whatever app you are in.

> Expect bugs and changes. The interface comes in English and Vietnamese. Tinreng is made by Coren Solution and is not an Anthropic product.

## What it does

<table>
  <tr>
    <td width="50%"><img src="anh/xong-en.jpg" alt="A card saying a report is done, with a button to open it"></td>
    <td width="50%"><img src="anh/hong-en.jpg" alt="A card saying a website could not be deployed, with a button to open the faulty file"></td>
  </tr>
  <tr>
    <td valign="top"><b>Know when it is done.</b> A card with a button that opens the result. If you are typing, the card waits until you stop.</td>
    <td valign="top"><b>Know when it fails.</b> Cards for failed or waiting tasks stay until you look. Others close after 20 seconds, which you can change.</td>
  </tr>
  <tr>
    <td width="50%"><img src="anh/gop-y-en.jpg" alt="A box drawn around a picture frame in an image, with a typed note asking to remove it"></td>
    <td width="50%"><img src="anh/gan-day-en.jpg" alt="The recent list with four results and their times"></td>
  </tr>
  <tr>
    <td valign="top"><b>Mark up the image itself.</b> Draw a box around what is wrong, type a line, press send. Tinreng opens the right chat and pastes your note with its position, and you press Return. Without permission to paste, the note is still copied for you.</td>
    <td valign="top"><b>Catch up later.</b> Click Tinreng for your last 20 results, or the documents you asked Claude to save for later.</td>
  </tr>
</table>

### Let Claude present (experimental)

<p align="center"><img src="anh/bang-lon-en.jpg" width="880" alt="A large board zoomed in on the monitor and lamp in an image, with one sentence of explanation below"></p>

Ask Claude to explain or compare images and Tinreng opens a large board: one sentence per step, zoomed in on the part being discussed. You move on at your own pace.

There is more: leave notes on a video at the exact second, pick A or B right on the card (experimental), zoom images, go back to the right chat, mute everything during a meeting, and an optional clipboard history that is off until you turn it on.

Sounds are sparing: Tinreng plays one when it needs you or something failed, and a soft one for results only when you have been away for over a minute. It stays silent while the microphone is in use or the screen is locked. Change or mute it with the speaker button.

## Install

These steps are for Mac. On Windows, see [below](#install-on-windows-beta).

You need the [Claude desktop app](https://claude.com/download), signed in.

1. Download the latest `Tinreng-….mcpb` from [Releases](../../releases). The file with `Windows` in its name is for Windows.
2. Double-click it with Claude open and confirm. If that does nothing, use **Settings > Extensions > Advanced settings > Install Extension…**.
3. In a new chat, ask: `Use Tinreng to show "Hello" on my screen.`
4. To change the language, right-click Tinreng and choose **Language**.

<details>
<summary><b>If macOS blocks it</b></summary>

This trial build is not notarized by Apple, so some Macs may refuse to open it. Whether to go on is your call.

1. Click **Done**, not Move to Trash.
2. Open **System Settings > Privacy & Security** and scroll to Security.
3. Click **Open Anyway** next to Tinreng. The button is there for about an hour after the block.

Only do this for a file from this Releases page. Do not turn off macOS protection or run Terminal commands to "fix" Tinreng. See [Apple's guide](https://support.apple.com/en-us/102445).

</details>

<details>
<summary><b>Let Tinreng paste your notes (optional)</b></summary>

Without this, Tinreng copies the note and you press `⌘V`. To have it paste for you, allow it to control the Claude app. It only pastes; you always press Return.

**macOS 27.3 or later**

1. Open **System Settings > Privacy & Security > System & App Protection Override**.
2. Click the info button next to Tinreng, add **Claude**, set it to **At Any Time**, then click **Done**.

If you only click Allow in the macOS dialog, access is temporary and macOS asks again the next day. Do not choose **Bypass System Protections**; Tinreng does not need it.

**Earlier macOS:** turn on Tinreng under **Privacy & Security > Accessibility**. We have not tested this on older Macs.

</details>

<details>
<summary><b>Help Claude remember Tinreng</b></summary>

Claude sometimes forgets. Paste this into Instructions in Claude's Settings:

```text
When you finish something worth seeing (an image, a file, an answer I need), or a long task finishes, fails or cannot go on without me, show it on my Mac screen with Tinreng before you write your final reply: hien_ket_qua for images and short answers, hien_danh_sach_file for files, hien_viec_xong for long or waiting tasks. If you do not see the tools, search for them by name. Copy cloud files to my Mac first. Do not call it for clarifying questions, unfinished work or small talk. Never put passwords, codes or account numbers on a card.
```

</details>

<details>
<summary><b>Cloud chats</b></summary>

Tinreng runs on your Mac, so each new cloud chat has to be connected to your computer once. Your Mac must be awake with the Claude app open.

</details>

### Install on Windows (beta)

This build has only run in a Windows 11 virtual machine and **never on a real Windows PC**. Think twice before installing it on a computer you rely on.

1. Install the [Claude app for Windows](https://claude.com/download) and sign in.
2. Download `Tinreng-Windows-….mcpb` from [Releases](../../releases).
3. In Claude, go to **Settings > Extensions > Advanced settings > Install Extension…** and pick the file. Double-clicking it does nothing on Windows.
4. In a new chat, ask: `Use Tinreng to show "Hello" on my screen.`

The file is not digitally signed, so Windows may warn you or block it. Whether to go on is your call. Only use a file from this Releases page, and do not turn off Windows protection to install it.

Different from the Mac version: notes are copied and you press `Ctrl+V` to paste them. Clipboard history and outlining buttons in Chrome are not there yet.

## Uninstall

Right-click Tinreng and choose **Quit Tinreng**, then remove it in Claude under **Settings > Extensions**. To delete its data, remove `~/Library/Application Support/TrungKetQua`, or on Windows the `.tinreng` folder in your user folder (`%USERPROFILE%`).

## Your data

Tinreng has no server, needs no account and sends nothing to its maker. Your last 20 results stay on your computer. Full details: [PRIVACY.en.md](PRIVACY.en.md).

On a Mac, no permission is needed at install. macOS asks for folder access when Claude puts a file from Documents, Desktop or Downloads on a card, for control of the Claude app when you first send a note, so Tinreng can paste it into the chat, and for Screen Recording when you first use the area capture button. Leave control off if you are happy to paste yourself, especially before macOS 27.3, where it covers every app. While macOS is asking about a folder, the card waits for your answer. Refusing either leaves the rest working. macOS may ask again after an update.

## What you need

A Mac with Apple silicon and macOS 13 or later. Recent builds ran on macOS 15, 26 and 27; the newest build is tested on macOS 27 only, and 13 and 14 are untested. Intel Macs are not supported.

Or Windows 11, as a beta. Windows 10 is untested.

## When something is off

- **Claude does not call Tinreng.** Claude decides when to use it and sometimes forgets. Ask for Tinreng by name.
- **The chat button opens the wrong place.** It relies on undocumented Claude links and may break when Claude updates.
- **You sent a note and nothing happened.** Tinreng only pastes; you press Return. When it is not sure it has the right chat it does not paste, so press `⌘V` and send.
- **Anything else.** Open an [issue](../../issues/new/choose) and hide private details in screenshots.

Still experimental: the whole Windows version, the large board, picking an answer on the card, and outlining the button you need to press in Chrome.

## License

Free to try, for personal use and at work. No resale, redistribution or modified versions. The source is not open. See [LICENSE](LICENSE) and [THIRD-PARTY.md](THIRD-PARTY.md).

Pictures on this page show Tinreng's real interface over a sample desktop with sample data.

Claude is a trademark of Anthropic. Mac and macOS are trademarks of Apple Inc. Chrome is a trademark of Google LLC. Windows is a trademark of Microsoft. Tinreng is not affiliated with or endorsed by them.

<p align="center"><sub>Coren Solution</sub></p>

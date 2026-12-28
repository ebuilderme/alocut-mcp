<p align="center"><img src="icon.png" width="96" alt="Alocut"></p>

# Alocut

**Edit your videos by talking to your AI.**

Alocut lets your AI edit your talking-head videos on your Mac. Ask for cuts, captions, zooms and music in plain words. Your video never leaves your Mac.

Website: [alocut.com](https://alocut.com/?utm_source=github&utm_medium=directory)

## What it does

You film yourself talking. Alocut does the editing, and you steer it by chatting with the AI you already use, like Claude or ChatGPT. It works in Claude, ChatGPT, Codex, Cursor, Grok Build, Gemini CLI and Antigravity.

Open a video and Alocut removes the silences, the ums and the false starts. It adds word-by-word captions, a title, zooms and music, in one of 10 editing styles, or in a style of your own. Then you fix things the way you would with a human editor: "cut the bit at 0:42", "bigger captions", "make it punchier".

It also turns a long podcast or interview into several short clips, exports vertical for Reels, TikTok and Shorts or 16:9 for YouTube and LinkedIn, and can give a phone video a studio look with soft light and a blurred room.

Each of these is one sentence to your AI:

- Blur what's behind you, or put a photo, a color or a video there. No green screen.
- Show a photo, a screenshot or a clip on the words it goes with.
- Put the captions in another language, or export them as a subtitle file (.srt).
- Use your brand colors, your own music, or the sound of a separate mic.
- Copy the look of a video you like.
- Undo anything.

The editing runs on your Mac. Your video file is never uploaded. Your AI only receives the transcript and a few still frames, so it works on the AI plan you already pay for, with no credits to buy.

## Install

Requires a Mac with Apple silicon (M1 or later).

- **Claude Desktop**: download `alocut.mcpb` from [alocut.com](https://alocut.com/install/) or from the [latest release](../../releases/latest), then open it.
- **Other AI apps**: run this in the Terminal, then follow the steps for your app on [alocut.com/install](https://alocut.com/install/).

```sh
curl -fsSL https://alocut.com/install.sh | sh
```

The package is signed with an Apple Developer ID and notarized by Apple. Alocut updates itself from alocut.com.

## MCP server

- Type: local server (stdio), runs on your Mac. No online service to call.
- Main tools: open a video, read and change the edit, apply a style, make clips from a long video, change the background, studio look, preview frames, export.
- Data: the video stays on your Mac. Your AI receives the transcript and a few still frames. The speech model download, updates and the license check use the Internet.

## Pricing

Free, with a small badge and our logo at the end of the video. All the styles, music and edits are included, with no time limit.

Remove the badge and the logo for $99, once. It is yours for life, on up to 3 Macs, with every new style and all updates. No subscription. See [alocut.com/pricing](https://alocut.com/#pricing).

## About this repository

This repository holds the releases of Alocut and its entry in the MCP Registry. The source code is not public. Questions: hello@alocut.com.

Alocut is made by EBUILDER GROUP, France. Names and logos of the AI apps belong to their owners, who are not affiliated with Alocut.

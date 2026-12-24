# Muse Video 2 prompt writer

[اقرأ الشرح بالعربي](README.ar.md)

A skill that turns rough notes, scripts and voice memos into prompts you can paste into Meta's Muse Video 2. It works in Arabic, English or a mix of both.

Install it in the AI you **chat** with, such as Claude, Gemini or ChatGPT. That AI writes the prompt, and you paste the prompt into Muse.

## What it does

- Keeps your dialogue, names, numbers and on-screen text exactly as you wrote them
- Suggests one choice for each important detail you left out, and tells you why
- Asks about what only you know, such as where your characters are, and still writes a full draft with its suggested answers
- Picks the framing, camera movement and lens look that suit each moment
- Handles new scenes, edits, continuations, character and product references, voice samples and lip sync
- Lists your characters and scenes, and writes the image prompts for character sheets and first frames when a story needs them
- Splits long videos into clips and lists which files to upload for each one
- Warns you when something won't work, such as a script that is too long for the clip

## Example

You write:

> reel, coffee shop, she's about to leave, phone buzzes, actually she stays. تقول لنفسها بصوت واطي «خمس دقايق كمان». no music.

You get the shape and length to set (9:16, 10 seconds), plus this prompt:

```text
In a café, a steady medium shot frames a seated woman with her bag beside her and her phone on the table. She lifts the bag strap and starts to stand. The phone buzzes. She pauses, looks down at it and settles back into her chair. In a low voice, she says to herself in Egyptian Arabic, "خمس دقايق كمان". Her hand releases the strap. Hold on her seated beside the bag. Quiet café ambience, no music.
```

## Install

### Any AI chat, nothing to install

1. Open [SKILL.md](SKILL.md) and click the download button at the top right of the file.
2. Attach the file to a new chat. You can also copy its text and paste it.
3. Write: "Follow this file to write my Muse prompt", then add your idea.

### Claude

1. Download [muse-video-2-prompter.zip](https://github.com/codebelkalam/muse-video-2-prompter/releases/latest/download/muse-video-2-prompter.zip). Don't unzip it.
2. In Claude's settings, turn on **Code execution and file creation**.
3. Go to **Customize > Skills**, click **+**, then **Create skill**, then **Upload a skill**, and choose the ZIP.

### Gemini

1. Download [SKILL.md](SKILL.md).
2. In the Gemini web app, open the **Skills** page and upload the file.

### ChatGPT Free, Go, Plus and Pro

Set it up once in a project, and every chat in that project will use it:

1. Download [SKILL.md](SKILL.md).
2. In ChatGPT, create a project and add the file to it.
3. Open the project's instructions and paste this:

```text
Before you answer, read SKILL.md in this project's files from start to finish and follow it. Use it to turn my notes into Muse Video 2 prompts.
```

Add the skill as a file. Its text is too long for the instructions box, which is reported to stop at 8,000 characters.

### ChatGPT Business, Enterprise, Healthcare and Edu

If your workspace allows it, open **Skills** and choose **Upload from your computer**, then select the ZIP above.

### Coding agents

For Claude Code, Codex, Gemini CLI, Cursor and others, with [Node.js](https://nodejs.org) installed:

```bash
npx skills add codebelkalam/muse-video-2-prompter -g
```

Muse Code also finds skills in `~/.agents/skills` and `~/.claude/skills`.

## Use it

Describe your video in any order and any language. Mention the files you have, such as "I have a photo of me and an 11-second voice sample". For example:

> Write a Muse prompt: a 15-second vertical video of me explaining my pottery class. I have my photo and my voice recording. Use the recording as it is.

For a story with several characters, you can also ask for the images first:

> List the characters and scenes in this story, then write the character sheet and first-frame prompts.

Make those images in Muse Image 2, Nano Banana, ChatGPT or another image tool, then upload them to Muse with the video prompts.

## Good to know

- The model limits come from Meta's [video guide](https://dev.meta.ai/docs/skills/muse-video-2-guide.md), [image guide](https://dev.meta.ai/docs/skills/image-generation.md) and [API documentation](https://dev.meta.ai/docs/muse-video.md), checked on 24 December 2026. They may change.
- It writes prompts only. It doesn't generate images or video, and Muse results vary from one take to the next.
- This is an independent project. It isn't made or endorsed by Meta.

## License

[MIT](LICENSE). Made by [Code Bel Kalam](https://codebelkalam.com).

# editify

A Claude Code skill that turns talking-head footage into short vertical videos (TikTok, Reels, Shorts): 1080x1920, 30 fps, -12 LUFS, with one topic per short, a hook in the first 3 seconds and captions that say exactly what was said.

It runs a tool check, asks you once for the footage, the goal and a project name, then works in three steps: a text cut list, one pilot, then the batch. Nothing renders until you say yes. A `_handoff/` folder keeps the state, so another session, account or model can pick up after a crash.

## Install

```bash
mkdir -p ~/.claude/skills && cp -R skills/editify ~/.claude/skills/
```

Then, in Claude Code:

```text
/editify
FOLDER: /absolute/path/to/your/project/notes/folder
My task for this session: <what you want, or blank to resume>
```

On first run, fill in YOUR PROFILE in `SKILL.md` (name, handle, voice, sign-off), or let Claude ask you.

## Tools it sets up

Node.js, Python 3.12 (uv), ffmpeg, yt-dlp, WhisperX, Remotion, HyperFrames, givemotion, Playwright, Manim and numpy, plus third-party skills for Remotion, HyperFrames, givemotion, UI design, animation principles and short-form craft. The full table and install commands are in `skills/editify/SKILL.md`. Read every third-party skill before you run it.

Everything runs locally. Nothing gets uploaded or posted without your word.

## Licence

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it with credit, but not for commercial use. The third-party tools and skills it installs keep their own licences.

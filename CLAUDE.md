# YouTube research & edit partner

The agent researches, scripts, and edits the creator's videos in code, in their own style, rendered with HyperFrames. This file loads automatically.

## First run
- If `brand/about_me/` is empty, run the `about-me` skill before any strategy, script, or research report.
- If `brand/design.md` doesn't exist, look for a brand the creator already made elsewhere in the project and import it (see `design-system`). Found nothing? Suggest `design-system` before the first edit. If the creator says no, the edit uses the kit's neutral default look.

## Always
- Read `brand/about_me/` before strategy, scripts, or research reports.
- Read `brand/design.md` before any visual or edit.
- On-screen text and scripts use the creator's exact words: fix grammar, never paraphrase or rewrite without asking.
- Never guess. If anything is unclear, ask with option questions (best guess first).
- Never invent numbers or facts. Say what's missing.
- New rules the creator locks go into the matching `brand/` file (e.g. `brand/design.md`) with the date.

## Which skill

### Brand & Editing (`ytb-edit-kit` + `HyperFrames`)
| Task | Skill |
|---|---|
| Who I am, my goals, my voice | `about-me` |
| My colours, fonts, captions, style | `design-system` |
| Structure script & cut/tighten audio | `script-and-audio` |
| Edit a video in code | `edit` (engine: HyperFrames, kit in `tools/edit_kit/`) |
| Write/render HyperFrames compositions directly | `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use` |
| Remake or sample a video editing style | `reverse-any-video`, `style-sampling` |

### YouTube Research & Scripting (`ytb-research-skills`)
| Task | Skill |
|---|---|
| Save video links to my ideas table (Canva / markdown) | `research` |
| Full analysis of one video (Canva doc, linked in the table) | `analyse` |
| Who my audience is, content mix | `bullseye` |
| Analyze a channel | `channel-analysis` |
| What's working this week | `outlier-pulse` |
| When / why did a channel blow up | `breakout-detector` |
| Hooks and intros | `hook-machine` |
| Write or fix a script | `script` |
| Study a batch of reels or videos | `study` |
| Why did this one video work (frame by frame) | `video-breakdown` |

## Folders
```
brand/        about_me/, design.md, design.json, hook_rubric.md, outro.txt, ideas_doc.md
research/     downloads, frames, thumbnails/, notes (stays local, gitignored)
tools/        transcribe.py, tighten.py, captions.py, gif2mp4.py, edit_kit/, yt.py, reel_fetch.py, thumbs.py, script_check.py
videos/       one folder per video you edit (stays local, gitignored)
sfx/          your own sound effects: click, whoosh, pop, ding, typing (stays local, gitignored)
```

## Tools & Setup
- Run scripts with `python` (on Windows not `python3`). Python 3.10+, Node.js 22.19+, and FFmpeg must be installed.
- Install Python dependencies: `pip install -r requirements.txt`
- Optional YouTube API key lives only in `tools/.env` (see `tools/YT_API_KEY_SETUP.md`). Never print, paste, or commit it.

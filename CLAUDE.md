# Content Channels: rules

Animated story videos for TikTok, Instagram Reels and YouTube Shorts. Four channels, three starter videos each. Everything is drawn in code (three.js) and rendered to vertical video.

Read `docs/status.md` first to see what is done and what is next. Characters are in `docs/characters.md`, scripts in `scripts.md`.

## How to work with me

- Show me the characters before you start a video. Do not start until I say yes.
- Ask for my yes on the look, the script, the test frames and the finished video.
- Never post, publish or upload a video unless I say so. I create the accounts.
- Use plain words and short answers. Show me a picture whenever the question is about how something looks.
- Tell me honestly what is not finished or not checked.
- When I correct something, fix it and add the correction to "What I have told you" below.

## What I have told you

- Dee Dee's block must look like real people, not Roblox figures. Less blocky, human proportions.
- Dee Dee is a grown woman. She must never look short or childlike.
- Dee Dee has an hourglass shape: small waist, full hips, long legs. She is always stylish.
- Dee Dee's cast gets the same human style as Dee Dee.

## Originality

- The reference accounts teach pacing and format only. Never copy their characters, scripts, footage, frames, voices or audio.
- Every character, story and line is our own.
- Do not put downloaded reference videos or frames in this repository.

## Characters

- Keep each character's face, hair, outfit and colors the same in every video. Change them only when I ask.
- Tiny and Baby Moe are children. Always give them child proportions, child clothes and age-appropriate scenes.
- Each channel keeps its own look:
  - Dee Dee Boxley: human style.
  - Tired Terrence: round low-poly heads, classroom.
  - Oddville: blocky, bright town.
  - Baby Moe: low-poly family, nursery.

## Story

- Open on the hook. No intro, no greeting, no logo.
- The first line and the last line belong together. The last line twists the first.
- 120 to 160 spoken words, short sentences, one joke per beat.
- Keep each channel's opening line and catchphrase (see `docs/characters.md`).

## Picture

- 1080 x 1920, 30 frames per second.
- 60 seconds or less unless I ask for a longer cut.
- Change the shot often:

| Channel | Average shot |
|---|---|
| Dee Dee Boxley | 0.8 to 1 second |
| Tired Terrence | about 2.4 seconds |
| Oddville | about 1.6 seconds |
| Baby Moe | 0.7 to 2 seconds |

- Captions show the spoken words. They never cover a face or hands.
- Keep the bottom 250 pixels free, because the app's buttons and text sit there.
- Check moving shots, not only still poses: walking, sitting, talking, hands, hair.

## Sound

- One voice per character, the same in every video.
- Words and mouth movement must match the voice.
- Music stays quiet and simple, under the voice. Use only music we made or have the right to use.
- Loudness: -26 LUFS overall, no moment above -20 LUFS, true peak at or below -6 dBFS.

## Code

- The same time must always give the same frame. No `Math.random()` or `Date.now()` in `src/`.
- `window.renderFrame(t)` draws the frame at `t` seconds. `window.READY` turns true when the page can render.
- Fonts live in `src/fonts` with their licenses. Do not load fonts from the web.
- After any change to how something looks, render test frames and look at them before saying it works.
- Do not commit `node_modules`, `build`, `out`, `analysis`, voice models, or any key or password.

| File | What it holds |
|---|---|
| `src/human.js` | Dee Dee |
| `src/cast.js` | Reggie, Miss Loretta, Keisha, Tiny |
| `src/chars.js` | Blocky, round and baby characters, expressions, poses |
| `src/sets.js` | Street, classroom, town, nursery and props |
| `src/style.js` | Caption styles and the cast list |
| `src/episode.js` | The shots being rendered now |
| `src/main.js` | Renderer and cameras |

## Commands

```sh
npm ci
node shot.cjs build/test 0.3,1.3    # test frames at those seconds
bash sheet.sh                       # cast sheet, saved to build/cast.png
```

`shot.cjs` needs Playwright with Chromium. `sheet.sh` also needs ffmpeg.

## Before you call a video finished

- [ ] I approved the characters, script and test frames
- [ ] Every shot was looked at, including moving ones
- [ ] Captions match the voice and cover no face or hands
- [ ] Size, frame rate, length and loudness match the rules above
- [ ] Someone who has not seen the script (a fresh reviewer) can follow the story
- [ ] I watched it and said yes

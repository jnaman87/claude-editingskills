# Video and Image Skills for Claude

A shared bundle of Claude skills for editing video, building motion graphics, adding sound, and planning reels, carousels and posters.

Every skill here was made by someone else and is released under an open license that allows sharing it. Each one keeps its original license and credit (see [Credits](#credits-and-licenses) and the `licenses/` folder). Skills whose license could not be confirmed are **not** included; they are listed at the bottom with where to install them from the original source.

## What is inside

```
skills/                    46 skills, one folder each (SKILL.md plus its files)
plugins/video-shotcraft/   the Video Shotcraft plugin (cinematic product videos with Remotion)
licenses/                  license texts and notices for everything bundled
```

### Video editing and rendering

| Skill | What it does |
|---|---|
| `hyperframes` | Make, edit, animate and render videos as HTML pages with HyperFrames. Start here. |
| `hyperframes-cli` | The HyperFrames command line: scaffold, preview, check frames, render. |
| `hyperframes-registry` | About 450 ready-made blocks: transitions, titles, captions, charts, map overlays, 3D. |
| `reverse-any-video` | Rebuild an existing video as an editable HyperFrames project. |
| `remotion-to-hyperframes` | Bring Remotion, Lottie or Three.js work into HyperFrames and check it frame by frame. |
| `slideshow` | Build a live HyperFrames slideshow with presenter notes. |
| `media-use` | Find or make media for a video: music, sound effects, images, icons, voiceover, LUTs. |
| `ffmpeg` | Convert, resize, compress, trim and extract audio with FFmpeg. |
| `video-toolkit` | End-to-end video production with claude-code-video-toolkit (voiceover, music, Remotion). |
| `remotion` | Toolkit patterns for Remotion: custom transitions and shared components. |
| `playwright-recording` | Record browser walkthroughs as video for demos. |

### Motion and animation

| Skill | What it does |
|---|---|
| `motion-design` | Timing, easing and choreography principles for animation (by LottieFiles). |
| `framer-motion` | Disney's 12 animation principles applied with Framer Motion in React. |
| `lottie-bodymovin` | The same principles for Lottie animations exported from After Effects. |
| `gsap` | GSAP reference written for HyperFrames compositions. |
| `gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-plugins`, `gsap-utils`, `gsap-react`, `gsap-frameworks`, `gsap-performance` | Official GSAP skills for the core API, timelines, scroll animation, plugins, utilities, React, Vue/Svelte, and performance. |
| `threejs-fundamentals`, `threejs-geometry`, `threejs-materials`, `threejs-lighting`, `threejs-textures`, `threejs-shaders`, `threejs-postprocessing`, `threejs-animation`, `threejs-loaders`, `threejs-interaction` | Three.js for 3D scenes, materials, lighting, shaders, effects and animation. |

### Sound

| Skill | What it does |
|---|---|
| `earshot` | Generate sound effects and short loops, and have Claude listen to and judge them. |
| `real-sound` | Build realistic soundtracks from real licensed recordings. |
| `sound-effects` | Generate sound effects from text with ElevenLabs (needs `ELEVENLABS_API_KEY`). |
| `speech-to-text` | Transcribe audio or video and make subtitles with ElevenLabs Scribe (needs `ELEVENLABS_API_KEY`). |

### Reels, carousels and posters (planning and copy)

| Skill | What it does |
|---|---|
| `reel-analyzer` | Break down why a viral reel works, frame by frame plus transcript. |
| `reel-builder` | Turn an idea or teardown into a ready-to-shoot reel with on-screen text. |
| `reel-scripter` | Write a 30 to 45 second reel script with hook, beats and CTA. |
| `b-roll-shot-list` | Turn a script into a shot list of every clip to film. |
| `on-screen-text-writer` | Write the caption-style text overlays for a reel. |
| `cover-thumbnail-brief` | Write the cover text and visual brief for a reel thumbnail. |
| `carousel-builder` | Turn one idea into a swipeable carousel, slide by slide. |
| `viral-carousel` | Study carousels that went viral in a niche and build one on the same structure. |
| `cross-platform-reformatter` | Reshape one reel for TikTok and YouTube Shorts. |

### Plugin

| Plugin | What it does |
|---|---|
| `plugins/video-shotcraft` | Cinematic product videos with Remotion: shot recipes, motion previews, components and a template. |

## How to install

### Claude Code (Mac or Linux)

```bash
git clone https://github.com/jnaman87/claude-editingskills.git video-image-skills
mkdir -p ~/.claude/skills
cp -R video-image-skills/skills/* ~/.claude/skills/
cp -R video-image-skills/plugins/video-shotcraft ~/.claude/skills/video-shotcraft
```

Restart Claude Code. The skills load by themselves when a request matches them, or you can name one, for example "use the hyperframes skill to make a 15 second launch video".

To install only some skills, copy just those folders. To use them in one project only, copy them into that project's `.claude/skills/` folder instead.

### Claude app (claude.ai)

Zip one skill folder (the folder itself, with `SKILL.md` inside it), then upload the zip under **Customize > Skills** and switch it on. Code execution needs to be on in Settings.

### What the skills need

- **ffmpeg** for most video work: `brew install ffmpeg` on a Mac.
- **Node.js 22 or newer** for HyperFrames (Remotion and Video Shotcraft also need Node): `brew install node`.
- **Python 3** for some helper scripts (earshot, media-use, real-sound).
- **ElevenLabs API key** only for `sound-effects` and `speech-to-text`, set as `ELEVENLABS_API_KEY`.

## Media that was removed

A few bundled sound files are left out because their licenses do not allow sharing them on their own:

- `skills/media-use/audio/assets/sfx/*.mp3`: 19 Pixabay sound effects. The Pixabay license does not allow redistributing the files by themselves. Get them by installing `media-use` from [HyperFrames](https://github.com/heygen-com/hyperframes), or search Pixabay for the names in `CREDITS.md` and `manifest.json`.
- `plugins/video-shotcraft/assets/audio/bgm/*.mp3` and `plugins/video-shotcraft/template/public/audio/*.mp3`: Mixkit music and sound effects. Mixkit's license does not allow redistributing them, and the plugin says they are not covered by its Apache-2.0 license. `ATTRIBUTION.md` in each folder lists the source pages. The plugin's own sound workflow downloads fresh sounds from Freesound per project.
- `plugins/video-shotcraft/assets/readme/sponsors/` and two WeChat images: third-party logos and QR codes. The README still points to them, so a few images there will not show.

## Credits and licenses

| Skills | Original source | License |
|---|---|---|
| `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `slideshow`, `remotion-to-hyperframes`, `gsap` | [HyperFrames by HeyGen](https://github.com/heygen-com/hyperframes). These copies carry small packaging changes (relative paths) noted in `skills/gsap/NOTICE.txt`. | Apache-2.0 (`licenses/HYPERFRAMES-LICENSE`) |
| Fonts in `skills/hyperframes/assets/frame-presets/code-editorial/fonts/` | Inter, EB Garamond, JetBrains Mono | SIL Open Font License, texts in that folder |
| `gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-plugins`, `gsap-utils`, `gsap-react`, `gsap-frameworks`, `gsap-performance` | Official GSAP skills | MIT, as declared in each SKILL.md |
| `threejs-*` (10 skills) | [threejs-skills by CloudAI-X](https://github.com/cloudai-x/threejs-skills) | MIT |
| `video-toolkit`, `ffmpeg`, `playwright-recording`, `remotion` | [claude-code-video-toolkit by Digital Samba](https://github.com/digitalsamba/claude-code-video-toolkit) | MIT |
| `earshot`, `real-sound` | [earshot by Leon Lin](https://github.com/Leonxlnx/earshot) | MIT |
| `motion-design` | [motion-design-skill by LottieFiles](https://github.com/lottiefiles/motion-design-skill) | MIT, as declared in its SKILL.md |
| `framer-motion`, `lottie-bodymovin` | [animation-principles by Dylan Tarre](https://github.com/dylantarre/animation-principles) | MIT |
| `sound-effects`, `speech-to-text` | ElevenLabs agent skills | MIT, as declared in each SKILL.md |
| `reel-analyzer`, `reel-builder`, `reel-scripter`, `b-roll-shot-list`, `on-screen-text-writer`, `cover-thumbnail-brief`, `carousel-builder`, `viral-carousel`, `cross-platform-reformatter` | [claude-content-skills by Ootto](https://github.com/Ootto-AI/claude-content-skills) | MIT (`licenses/OOTTO-claude-content-skills-LICENSE`) |
| `plugins/video-shotcraft` | [Video Shotcraft by Wei Yihao](https://github.com/Vincentwei1021/video-shotcraft) | Apache-2.0 for code and docs (`plugins/video-shotcraft/LICENSE`) |

Full notices are in `licenses/NOTICES.md`. Remotion itself, which several skills use, has its own [license](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md): free for individuals and small teams, while larger companies may need a paid license.

## Not included, and where to get them

These skills were in use too but are left out because no license could be found for these copies, or their terms could not be confirmed. Install them from the source where one is known:

| Skills | Why left out | Where to get them |
|---|---|---|
| `remotion-best-practices`, `remotion-create`, `remotion-render`, `remotion-studio`, `remotion-captions`, `remotion-markup`, `remotion-maps`, `remotion-multimedia`, `remotion-interactivity`, `remotion-saas`, `remotion-docs`, `remotion-upgrade`, `remotion-license` | No license stated for the skills | `npx skills add remotion-dev/skills` ([Remotion docs](https://www.remotion.dev/docs/ai/skills)) |
| `create-video`, `video-translate`, `text-to-speech` | These copies have no license and differ from HeyGen's current published skills | HeyGen's MIT skills: [heygen-com/skills](https://github.com/heygen-com/skills) |
| `openverse-sfx` | No license in the skill (author: farizanjum) | Original author |
| `real-sfx` | No license, and it bundles a sound library | Original source unknown |
| `cut-silences`, `cut-mistakes`, `edit-video`, `video-edit`, `video-understand`, `short-form-edit`, `short-form-video`, `video-storytelling`, `hyperframes-video-beats`, `motion-showreel`, `motion-ad-studio`, `make-a-video`, `openfilm` | No license found | Original source unknown |

If you know the author of one of these and they publish it under an open license, it can be added later.

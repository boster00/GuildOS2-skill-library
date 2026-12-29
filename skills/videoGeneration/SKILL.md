# videoGeneration

<!-- GUILDOS-SKILL name="videoGeneration" -->

<!-- GUILDOS-DESC -->
Make English or Chinese presenter videos locally with a consenting speaker’s voice and likeness, lip sync, background removal and animated HTML slides.
<!-- /GUILDOS-DESC -->

## Files

<!-- GUILDOS-FILE: .claude/skills/videoGeneration/SKILL.md -->
```markdown
---
name: videoGeneration
description: "Generate video with a digital presenter: the operator's face and cloned voice talking over animated slides (talking head, AI avatar, Synthesia-style), in English or Chinese, locally with no paid service. Also lip sync, voice cloning, narrated report videos and video background removal. Sister skill of imageGeneration."
---

# Video Generation

Read libs/skill_book/videoGeneration/index.js for the five procedures. Start with refSetupAndLimits and addPresenter. Use only recordings authorized for this purpose. Keep the AI disclosure on screen.

## Setup

Extract the marked files at their relative paths. Use Windows, an NVIDIA GPU and Node.js 22+. Install Playwright in the workspace with npm install playwright and install its browser with npx playwright install chromium. Set AVATAR_LAB to a private folder outside version control. Prepare the Python environments, models and FFmpeg listed in refSetupAndLimits. Review the detector licence before commercial use.

Copy pipeline/example-cookies to a private project folder. From the workspace root run the following command with your project path. Use --langs en or --langs zh for a single language.

    node libs/skill_book/videoGeneration/pipeline/make.mjs "<projectDir>" --langs en,zh

## Actions

- **addPresenter** — Add or replace a presenter from a camera recording: recording scripts and setup, pick the steadiest stretch, cut the voice sample, fill profile.json.
- **generatePresenterVideo** — Make a narrated video of the presenter talking over animated slides from a script: one command runs voice clone, lip sync, slides, mix and sync check, in English or Chinese.
- **refSetupAndLimits** — Reference: the lab folder, models, rebuild steps, measured speed and memory, quality limits, and licences to clear before regular company use.
- **removeBackground** — Cut a person out of ordinary video footage without a green screen and put them on a plain color.
- **writeScriptAndDeck** — Write the two inputs of a presenter video: script.<lang>.json (one spoken line per slide) and deck.html (animations timed to the spoken words).
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/engineering_decisions.md -->
```markdown
# videoGeneration engineering decisions

## 2026-12-19: local stack
Qwen3-TTS 1.7B for the voice, LatentSync 1.5 for the lips, Robust Video Matting for the cut-out, HTML slides drawn frame by frame in headless Chrome. All fit an 8 GB card.

| Not chosen | Reason |
|---|---|
| MuseTalk 1.5 (MIT) | Untested here. Runs in 4 GB. First candidate if LatentSync's detector licence blocks us |
| LatentSync 1.6 | Sharper mouth, needs 18 GB |
| EchoMimicV3, InfiniteTalk (Apache 2.0) | Generate body motion too. EchoMimicV3 needs 12 GB; InfiniteTalk's low-memory mode is untested |
| Chatterbox (MIT) | Archived by its maintainer, no support |

## 2026-12-19: licences
- Qwen3-TTS: Apache 2.0. LatentSync code: Apache 2.0; 1.5 weights: OpenRAIL++, commercial use allowed with use restrictions.
- **Open:** LatentSync finds faces with InsightFace `buffalo_l`, whose weights are for non-commercial research only. Replace the detector or move to MuseTalk before regular company use.
- Robust Video Matting: GPL-3.0. Fine for making videos internally; do not ship its code in a product without review.

## 2026-12-19: sync is measured
synccheck.py correlates mouth opening with narration loudness and compares it with the untouched take. Good runs scored 0.32 to 0.45 at zero lag against -0.08 to 0.06 for the control. make.mjs fails unless the result beats the control by 0.15.

## 2026-12-19: likeness stays out of git
Takes, voice samples and profile.json live in the lab folder only.

## 2026-12-19: long videos are split at pauses
A 2:06 video needed about four times the frames of the first demo, and LatentSync holds all frames in memory. make.mjs now cuts at pauses between slides into parts of 30 s or less, over consecutive stretches of the take, and joins them. Frame differences at the joins were within normal movement. synccheck.py samples ten of every twenty seconds instead of only the first thirty.

## 2026-12-19: speed pass
Same 28.7 s video, each version alone on the card: 605 s to 292 s, 52% less time. Old: voice 109, cut 6, lips 313, slides 29, mix 25, check about 120. (The first recording of the old one, 968 s, had shared the card.)
- lips.py replaces LatentSync's own script, so the split into 30 s parts above is gone. Five DPM-Solver steps instead of 25 DDIM steps. Sync on a 12 s clip: 0.15 at both 5 and 8 steps, against 0.18 for the old way over 27 s. Full video: 0.36 against 0.02 for the control.
- Rejected: turning guidance off. It saves another 15 to 25 s per 12 s clip, but sync falls to 0.05.
- Batches of 2 or 3 windows drew no faster per frame than one window and stalled the first encode when memory ran short, so batch is 1.
- One voice take, with a retry only when the transcript differs from the script. Three takes scored within 0.001 of each other.
- Slides draw in four browsers while the lips run. The sync check uses the GPU and reuses the take's mouth openings.
- gpu.lock in the lab folder: two videos at once overflowed the 8 GB card and all runs crawled.
- The bundled ffmpeg 4.2.2 rejects the newer NVENC presets, so encoding stays on the processor.
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/index.js -->
```js
/**
 * Video Generation skill book — videos of a digital presenter (the operator's own face and cloned
 * voice) talking over animated HTML slides, made entirely locally. Sister skill of imageGeneration;
 * the methods are unrelated. Silent or Remotion-only video lives in slideDeckAndVideoGeneration.
 * Code: ./pipeline/. Decisions and licences: ./engineering_decisions.md.
 */

export const skillBook = {
  id: "videoGeneration",
  title: "Video Generation",
  description:
    "Generate a narrated video with a digital presenter (talking head, AI avatar, Synthesia-style): " +
    "cloned voice, lip sync, background removal and animated HTML slides, run locally with no paid service.",

  toc: {
    generatePresenterVideo:
      "Make a narrated video of the presenter talking over animated slides from a script: one command runs voice clone, lip sync, slides, mix and sync check, in English or Chinese.",
    writeScriptAndDeck:
      "Write the two inputs of a presenter video: script.<lang>.json (one spoken line per slide) and deck.html (animations timed to the spoken words).",
    addPresenter:
      "Add or replace a presenter from a camera recording: recording scripts and setup, pick the steadiest stretch, cut the voice sample, fill profile.json.",
    removeBackground:
      "Cut a person out of ordinary video footage without a green screen and put them on a plain color.",
    refSetupAndLimits:
      "Reference: the lab folder, models, rebuild steps, measured speed and memory, quality limits, and licences to clear before regular company use.",
  },

  generatePresenterVideo: `
**Make a presenter video.** Needs the lab folder (refSetupAndLimits) and a presenter profile (addPresenter).

1. Create a project folder with \`script.<lang>.json\` and \`deck.html\` (writeScriptAndDeck). Start from
   \`libs/skill_book/videoGeneration/pipeline/example-cookies/\`. Keep projects outside git, e.g. \`libs/tmp/<name>/\`.
2. Run it in the background (about 5 minutes per language for 30 seconds of video):
   \`node libs/skill_book/videoGeneration/pipeline/make.mjs <projectDir> --langs en,zh\`
   Steps: voice → lips and slides together → mix → check. After a change, restart from the step it affects:
   \`--from slides\` (deck edited), \`--from mix\`, or \`--from voice\` (script edited).
3. Read the output. \`heard\` is a speech-to-text of the narration: compare it with the script. The run fails when
   the mouth does not follow the voice.
4. Look at it before handing it over: frames from every slide, plus a close-up of the face. A measurement cannot
   tell you the voice sounds natural, so say that only a person can judge that.
5. Deliver \`out/<lang>/final.mp4\`.

**Longer than about 30 seconds:** any length works, frames are not held in memory. It needs one steady stretch of the take as long as the video: run pick_take.py with that
length and put the result in \`presenter.json\` in the project, e.g. \`{"en":{"start":8,"centerX":566}}\`.

**Music (optional):** put \`out/<lang>/music.wav\` in place before the mix step. It plays under the voice at the level it
was made. Use only music we have the right to use.

Rules: the presenter must be the operator or someone who agreed to it. Keep the "AI-generated video" label on screen.
Send or publish only on the operator's word. make.mjs lets one video use the GPU at a time: a second run prints
"waiting" and starts when the first ends. Other GPU programs are not covered by that lock and slow both.
`.trim(),

  writeScriptAndDeck: `
**script.<lang>.json**: an array of \`{ "id": "oven", "say": "Step one. Heat the oven to three seventy five." }\`, one per slide.
Write for the ear: short sentences, numbers spelled the way they are said. About 75 English words or 130 Chinese
characters make 30 seconds. Write Chinese as Chinese, not a line-by-line translation, with metric units.

**deck.html**: a 1920×1080 page. Contract:
- It loads \`out/<lang>/timeline.js\`, with the language from \`location.hash\`. That sets
  \`window.TIMELINE = { lang, duration, slides:[{id,say,start,end}], words:[{w,s,e}] }\`.
- It defines \`window.render(t)\`, a pure function of time in seconds, and \`window.DUR\`. No CSS animations or timers:
  frames are drawn one at a time.
- \`cue(slideId, word)\` in the example returns when a word is spoken. For Chinese it uses the keyword's position in the
  line, because speech-to-text splits characters unreliably.
- The presenter covers roughly x 1150–1920, y 440–1080. Keep content left of x 1150 or above y 420.
- Keep the AI-generated label in the top right corner.
- Keep custom drawings on transparent backgrounds.

Preview stills once the voice step has run:
\`node libs/skill_book/videoGeneration/pipeline/slides.mjs <projectDir> en 2.5 8 14\` → \`out/en/still-<t>.png\`.
`.trim(),

  addPresenter: `
**1. Record.** Read the example narration in pipeline/example-cookies/script.en.json or script.zh.json. Repeat or extend it to cover the intended duration. One take per language, same seat and light. Windows Camera app, 1080p if
offered, lens at eye level, hands below the chin, 5 seconds with the mouth closed at both ends. Ask for eyes on the
lens: reading from below it shows in the final video. A plain room is fine.

**2. Copy the takes** into the lab folder (\`me/\`). Never commit them: face and voice samples stay out of git.

**3. Pick the steadiest stretch.** From the lab folder:
\`ls-env/Scripts/python <repo>/libs/skill_book/videoGeneration/pipeline/pick_take.py 33 me/a.mp4\`
prints \`start\` and \`centerX\`. The number is the length of video needed, in seconds.

**4. Cut a 10 to 15 second voice sample** of fluent speech with no stumbles (transcribe the take to find one):
\`bin/ffmpeg -ss 15.9 -to 30.75 -i me/a.mp4 -ac 1 -af "highpass=f=70,loudnorm=I=-20:TP=-2" -ar 24000 me/ref.en.wav\`

**5. Fill \`profile.json\`** in the lab folder, per language:
\`{ "en": { "take":"me/a.mp4", "start":5, "centerX":960, "refWav":"me/ref.en.wav", "refText":"Exact transcript of your sample" } }\`. \`refText\` is exactly what is said in the sample.
`.trim(),

  removeBackground: `
From the lab folder, with its \`bin\` folder on PATH:
\`ls-env/Scripts/python <repo>/libs/skill_book/videoGeneration/pipeline/matte.py in.mp4 out.mp4 bfdcdc\`
The last argument is the background color. Measured: 15 seconds of 1080p took 22 seconds and 0.4 GB. A tidy office came
out clean. A wall of cereal boxes left small patches around curly hair and fast hands. Audio is not copied.
The presenter pipeline does its own cut-out in mix.py; this action is for other footage.
`.trim(),

  refSetupAndLimits: `
**Lab folder:** \`~/avatar-lab\` (override with AVATAR_LAB), about 20 GB, not in git.

| Part | What | Source |
|---|---|---|
| tts-env | Python 3.11, torch 2.7.1 cu128, qwen-tts, faster-whisper, setuptools<80 | uv |
| ls-env | Python 3.10, torch 2.7.1 cu128, LatentSync requirements, matplotlib, soundfile | uv |
| models/qwen | Qwen3-TTS-12Hz-1.7B-Base | Hugging Face |
| LatentSync | code, plus checkpoints/latentsync_unet.pt and checkpoints/whisper/tiny.pt | GitHub, Hugging Face LatentSync-1.5 |
| RVM | Robust Video Matting code, plus rvm_resnet50.pth | GitHub release v1.0.0 |
| bin/ffmpeg.exe | copied from imageio-ffmpeg | pip |

**Rebuild traps:** RTX 50 cards need torch cu128, not the versions the projects pin. In ls-env drop the mediapipe pin,
take a prebuilt insightface (if no compiler is available), and pin ml_dtypes 0.5.1, onnx 1.17.0, numpy 1.26.4. Large Hugging Face
files downloaded at 2 MB/s through the library and 16 MB/s with curl.

**Measured on the RTX 5060 8 GB for about 30 seconds of video:** 4 min 52 s in total. Voice 82 s, 7.1 GB;
lips 171 s, 5.3 GB (slides 11 s at the same time); mix 26 s; sync check 12 s. A 1:51 video took about 12 min
after the voice: lips 585 s (slides alongside), mix 79 s, check 25 s, sync 0.21 against -0.01 for the control.

**Quality limits:** only the mouth area is generated, so gestures and gaze come from the recording and do not match the
words. Beards soften slightly. When the narration outlasts the take, the lips step stops and says so.

**Licences:** see engineering_decisions.md. LatentSync's face detector weights are non-commercial: clear that before
regular company use.
`.trim(),
};

export default skillBook;
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/example-cookies/deck.html -->
```html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>Cookie deck</title>
<link href="https://fonts.googleapis.com/css2?family=Gabarito:wght@500;700;800&family=Noto+Sans+SC:wght@500;700;900&display=block" rel="stylesheet">
<script>document.write(`<script src="out/${location.hash.slice(1)||"en"}/timeline.js"><\/script>`)</script>
<style>
:root{--bg:#bfdcdc;--bg2:#a9cecf;--ink:#2d1a12;--dough:#e9c48f;--gold:#c9803a;--choc:#4a2717;--butter:#f7c948;--white:#fdfefe;--red:#d8432e}
*{box-sizing:border-box;margin:0}
body{width:1920px;height:1080px;overflow:hidden;background:var(--bg);font-family:Gabarito,'Noto Sans SC',sans-serif;color:var(--ink);position:relative}
#disc{position:absolute;right:-60px;bottom:-330px;width:1000px;height:1000px;border-radius:50%;background:var(--bg2)}
.scene{position:absolute;inset:0;opacity:0}
h1{position:absolute;left:110px;top:270px;width:1080px;font-weight:800;font-size:150px;line-height:.98;letter-spacing:-3px}
.sub{position:absolute;left:116px;top:610px;font-size:52px;font-weight:500}
.num{position:absolute;left:110px;top:84px;width:124px;height:124px;border-radius:50%;background:var(--ink);color:var(--white);font-weight:800;font-size:80px;line-height:120px;text-align:center}
h2{position:absolute;left:264px;top:84px;width:980px;height:124px;display:flex;align-items:center;font-weight:800;font-size:76px;letter-spacing:-1px;line-height:1}
svg.art{position:absolute;left:110px;top:250px;width:1090px;height:700px;overflow:visible}
svg text{font-family:Gabarito,'Noto Sans SC',sans-serif;font-weight:700;fill:var(--ink)}
#track{position:absolute;left:110px;bottom:52px;display:flex;gap:14px}
#track i{display:block;width:150px;height:12px;border-radius:6px;background:#ffffff88;overflow:hidden}
#track b{display:block;height:100%;width:0;background:var(--ink)}
#ptr{position:absolute;left:0;top:0;width:92px;height:92px;margin:-46px;border:8px solid var(--red);border-radius:50%;opacity:0}
#tag{position:absolute;right:36px;top:32px;font-size:26px;font-weight:500;background:#ffffffaa;border-radius:20px;padding:6px 18px}
.li{position:absolute;left:730px;font-size:50px;font-weight:700;white-space:nowrap}
</style></head><body>
<div id="disc"></div>

<section class="scene" id="title"><h1 data-t="title"></h1><div class="sub" data-t="sub"></div>
<svg class="art" style="top:690px;height:260px" viewBox="0 0 1090 260"><g id="tc"></g></svg></section>

<section class="scene" id="oven"><div class="num">1</div><h2 data-t="h1"></h2>
<svg class="art" viewBox="0 0 1090 700">
 <rect x="20" y="20" width="560" height="640" rx="34" fill="#fdfefe"/>
 <rect x="20" y="20" width="560" height="130" rx="34" fill="#2d1a12"/><rect x="20" y="110" width="560" height="40" fill="#2d1a12"/>
 <text id="temp" x="70" y="112" font-size="76" style="fill:#f7c948">70°F</text>
 <g id="knob"><circle cx="500" cy="85" r="40" fill="#fdfefe"/><rect x="494" y="50" width="12" height="36" rx="6" fill="#d8432e"/></g>
 <rect x="75" y="200" width="450" height="22" rx="11" fill="#a9cecf"/>
 <rect x="75" y="260" width="450" height="340" rx="22" fill="#2d1a12"/><rect id="glow" x="75" y="260" width="450" height="340" rx="22" fill="#f08a24"/>
 <path d="M95 370H505M95 480H505" stroke="#fdfefe88" stroke-width="8"/>
 <g id="tray1"><path d="M660 470h420l-40 70H700z" fill="#7d8c92"/><rect x="650" y="455" width="440" height="20" rx="10" fill="#94a3a8"/></g>
 <g id="parch"><rect id="sheet" x="680" y="436" width="0" height="18" fill="#fdfefe"/><circle id="roll" cx="690" cy="425" r="30" fill="#fdfefe" stroke="#d9c7a8" stroke-width="8"/></g>
 <text id="pl" x="870" y="620" font-size="46" text-anchor="middle" data-t="parch"></text>
</svg></section>

<section class="scene" id="mix"><div class="num">2</div><h2 data-t="h2"></h2>
<svg class="art" viewBox="0 0 1090 700">
 <g id="whisk"><rect x="533" y="40" width="24" height="230" rx="12" fill="#2d1a12"/><path d="M545 260c-90 60-80 200 0 220c80-20 90-160 0-220M545 260c-35 70-35 160 0 220c35-60 35-150 0-220" fill="none" stroke="#7d8c92" stroke-width="9"/></g>
 <g id="drops"></g>
 <ellipse id="dough" cx="545" cy="420" rx="270" ry="50" fill="#e9c48f"/><g id="inchips"></g>
 <path d="M225 400h640c0 170-110 270-200 280H425C335 670 225 570 225 400z" fill="#fdfefe"/><path d="M225 400h640c0 18-2 36-4 52H229c-2-16-4-34-4-52z" fill="#a9cecf"/>
</svg></section>

<section class="scene" id="scoop"><div class="num">3</div><h2 data-t="h3"></h2>
<svg class="art" viewBox="0 0 1090 700"><rect x="20" y="30" width="1010" height="620" rx="40" fill="#7d8c92"/><rect x="60" y="70" width="930" height="540" rx="14" fill="#fdfefe"/><g id="balls"></g>
 <g id="dim"><path id="dl" stroke="#d8432e" stroke-width="9" fill="none"/><rect x="340" y="76" width="116" height="60" rx="14" fill="#d8432e"/><text x="398" y="121" font-size="46" text-anchor="middle" style="fill:#fdfefe" data-t="gap"></text></g></svg></section>

<section class="scene" id="bake"><div class="num">4</div><h2 data-t="h4"></h2>
<svg class="art" viewBox="0 0 1090 700"><g id="big"></g>
 <circle cx="850" cy="330" r="190" fill="#fdfefe"/><circle id="ring" cx="850" cy="330" r="160" fill="none" stroke="#d8432e" stroke-width="34" transform="rotate(-90 850 330)"/>
 <text id="mins" x="850" y="365" font-size="130" text-anchor="middle">0</text><text x="850" y="425" font-size="44" text-anchor="middle" data-t="min"></text></svg></section>

<section class="scene" id="done"><h1 style="top:130px;font-size:130px" data-t="done"></h1>
<svg class="art" style="width:600px" viewBox="0 0 600 700"><ellipse cx="290" cy="560" rx="290" ry="66" fill="#fdfefe"/><g id="stack"></g><g id="steam" fill="none" stroke="#fdfefe" stroke-width="16" stroke-linecap="round"></g></svg>
<div class="li" style="top:430px" data-t="r1"></div><div class="li" style="top:520px" data-t="r2"></div><div class="li" style="top:610px" data-t="r3"></div><div class="li" style="top:700px" data-t="r4"></div></section>

<div id="track"><i><b></b></i><i><b></b></i><i><b></b></i><i><b></b></i></div>
<div id="ptr"></div><div id="tag" data-t="tag"></div>

<script>
const L={en:{title:'Chocolate chip cookies',sub:'Four steps, one bowl, ten minutes in the oven',h1:'Heat the oven, line the tray',h2:'Mix the dough',h3:'Scoop, two inches apart',h4:'Bake until golden',parch:'Parchment',gap:'2 in',min:'minutes',done:'Cool, then enjoy',r1:'1. Heat to 375°F',r2:'2. Mix',r3:'3. Scoop',r4:'4. Bake 10 min',tag:'AI-generated video',ing:['Butter','Sugar','Egg','Flour','Chocolate chips'],t:[70,375,'°F'],
 cue:{}},
zh:{title:'巧克力曲奇',sub:'四个步骤，一个碗，烤十分钟',h1:'预热烤箱，铺好烤盘',h2:'混合面团',h3:'挖成小球，隔开五厘米',h4:'烤到金黄',parch:'烘焙纸',gap:'5 cm',min:'分钟',done:'放凉，开吃！',r1:'1. 预热到 190°C',r2:'2. 混合',r3:'3. 挖球',r4:'4. 烤 10 分钟',tag:'AI 生成视频',ing:['黄油','糖','鸡蛋','面粉','巧克力豆'],t:[20,190,'°C'],
 cue:{'oven/heat':'预热','oven/oven':'烤箱','oven/and':'然后','oven/line':'铺','oven/parchment':'烘焙','mix/beat':'打到','mix/butter':'黄油','mix/sugar':'糖','mix/egg':'鸡蛋','mix/flour':'面粉','mix/chips':'巧克力豆','scoop/scoop':'挖成','scoop/apart':'厘米','bake/bake':'烤十','bake/10':'十分钟','bake/until':'烤到','bake/edges':'边缘'}}}[window.TIMELINE.lang];
if(window.TIMELINE.lang==='zh'){const h=document.querySelector('#title h1'),u=document.querySelector('#title .sub');h.style.top='380px';u.style.top='575px'}
document.querySelectorAll('[data-t]').forEach(e=>e.textContent=L[e.dataset.t]);
const T=window.TIMELINE, $=s=>document.querySelector(s), S=Object.fromEntries(T.slides.map(s=>[s.id,s]));
// Cue = time a word is spoken inside a slide.
// Chinese: place the cue by the keyword's position in the script line (speech-to-text splits characters unreliably).
const cue=(id,w)=>{const s=S[id];const z=L.cue[id+'/'+w];if(z){const i=s.say.indexOf(z);if(i<0)throw Error('cue '+z);const n=t=>t.length+(t.match(/[，、。]/g)||[]).length*.8;return s.start+(s.end-s.start)*n(s.say.slice(0,i))/n(s.say)}const x=T.words.find(k=>k.s>=s.start-.5&&k.s<=s.end+.1&&k.w.toLowerCase().replace(/[^a-z0-9]/g,'')===w);return x?x.s:s.start+.5};
const c01=x=>Math.max(0,Math.min(1,x)), out=x=>1-Math.pow(1-x,3), back=x=>x<=0?0:x>=1?1:1+2.7*Math.pow(x-1,3)+1.7*Math.pow(x-1,2);
const p=(t,a,d,e=out)=>e(c01((t-a)/d)), mixc=(a,b,k)=>'rgb('+a.map((v,i)=>Math.round(v+(b[i]-v)*k))+')';
const PALE=[240,214,168],GOLD=[222,164,92],EDGE=[176,104,42];
const chips=[[-.45,-.3],[.1,-.5],[.5,-.15],[-.1,0],[.3,.4],[-.5,.3],[-.1,.55]];
const cookie=(x,y,r,k,s=1,rot=0,flat=1)=>`<g transform="translate(${x} ${y}) rotate(${rot}) scale(${s} ${s*flat})"><circle r="${r}" fill="${mixc(PALE,EDGE,k)}"/><circle r="${r*.84}" fill="${mixc(PALE,GOLD,k*.8)}"/>${chips.map(([a,b],i)=>`<circle cx="${a*r}" cy="${b*r}" r="${r*(.11+.02*(i%3))}" fill="#4a2717"/>`).join('')}</g>`;
const ING=[['butter',L.ing[0],-250,'<rect x="-60" y="-34" width="120" height="68" rx="10" fill="#f7c948"/><path d="M-20-34v68M20-34v68" stroke="#d9a520" stroke-width="5"/>'],
 ['sugar',L.ing[1],250,'<path d="M-46-46h92l12 92H-58z" fill="#fdfefe"/><rect x="-46" y="-58" width="92" height="18" rx="6" fill="#d8432e"/>'],
 ['egg',L.ing[2],-250,'<ellipse rx="40" ry="52" fill="#f6dcc0"/>'],['flour',L.ing[3],250,'<path d="M-52-58h104v116H-52z" fill="#fdfefe"/><path d="M-52-20h104v36H-52z" fill="#c9803a"/>'],
 ['chips',L.ing[4],-250,'<g fill="#4a2717"><circle cx="-44" r="18"/><circle cy="-24" r="18"/><circle cx="44" r="18"/><circle cx="-16" cy="26" r="18"/><circle cx="24" cy="28" r="18"/></g>']]
 .map(a=>[...a,cue('mix',a[0])]);
const BALLS=[0,1,2,3,4,5].map(i=>[220+(i%3)*300,220+Math.floor(i/3)*250]);
// Pointer waypoints in page pixels: [time, x, y]; hidden between groups.
const P=[[cue('oven','parchment')-.2,980,700,S.oven.end+.2],
 [cue('bake','edges')-.1,580,400,S.bake.end+.2]];
const order=T.slides.map(s=>s.id);
window.render=t=>{
 order.forEach((id,i)=>{const s=S[id],a=i?s.start-.3:-1,b=i<order.length-1?S[order[i+1]].start-.3:1e9,k=p(t,a,.45),q=p(t,b,.3);
  const e=$('#'+id);e.style.opacity=(t<a||t>b+.3)?0:Math.min(k,1-q);e.style.transform=`translateX(${(1-k)*90-q*90}px)`});
 $('#tc').innerHTML=[0,1,2,3,4].map(i=>{const k=p(t,.5+i*.22,.8);return k?cookie(90+i*215-(1-k)*300,130,84,1,1,-(1-k)*200+i*40):''}).join('');
 // oven
 {const a=cue('oven','heat'),k=p(t,a,1.9);$('#temp').textContent=Math.round(L.t[0]+(L.t[1]-L.t[0])*k)+L.t[2];$('#knob').setAttribute('transform',`rotate(${k*250} 500 85)`);$('#glow').setAttribute('opacity',k*.85);
 const l=cue('oven','line');const tr=p(t,l-.5,.6);$('#tray1').setAttribute('transform',`translate(${(1-tr)*120} 0)`);$('#tray1').setAttribute('opacity',tr);
 const r=p(t,l+.2,1.1);$('#parch').setAttribute('opacity',p(t,l,.3));$('#sheet').setAttribute('width',370*r);$('#roll').setAttribute('cx',690+370*r);$('#roll').setAttribute('r',32-12*r);$('#pl').setAttribute('opacity',p(t,l+1,.4))}
 // mix
 {let n=0;$('#drops').innerHTML=ING.map(([w,l,x,g,c])=>{const a=p(t,c-.25,.35,back),d=p(t,c+.55,.45,v=>v*v);n+=d;if(!a||d>=1)return '';
   return `<g transform="translate(${545+x*(1-d*.75)} ${170+d*240}) scale(${a*(1-d*.3)})" >${g.replace(/^/,'')}${d?'':`<text y="112" font-size="42" text-anchor="middle">${l}</text>`}</g>`}).join('');
  $('#dough').setAttribute('ry',14+n*11);$('#dough').setAttribute('rx',200+n*18);$('#dough').setAttribute('opacity',c01(n));$('#dough').setAttribute('cy',412-n*3);
  const cc=ING[4][5];$('#inchips').innerHTML=[-190,-120,-50,30,100,180].map((x,i)=>{const k=p(t,cc+.9+i*.04,.3,back);return k?`<circle cx="${545+x}" cy="${372+(i%2)*14}" r="${13*k}" fill="#4a2717"/>`:''}).join('');
  const on=p(t,cue('mix','beat')-.2,.5),w=t*7;$('#whisk').setAttribute('transform',`translate(${Math.sin(w)*70*on} ${-30+Math.cos(w*2)*10}) rotate(${Math.sin(w)*10*on} 545 400)`)}
 // scoop
 {const a=cue('scoop','scoop');$('#balls').innerHTML=BALLS.map(([x,y],i)=>{const k=p(t,a+i*.22,.45,back);return k?`<g transform="translate(${x} ${y-(1-k)*60}) scale(${k})"><circle r="72" fill="#e9c48f"/><circle cx="-18" cy="-20" r="30" fill="#f3d8ad"/><circle cx="25" cy="-15" r="9" fill="#4a2717"/><circle cx="-30" cy="25" r="10" fill="#4a2717"/><circle cx="18" cy="35" r="9" fill="#4a2717"/></g>`:''}).join('');
  const k=p(t,cue('scoop','apart')-.9,.4);$('#dim').setAttribute('opacity',k);$('#dl').setAttribute('d',`M${370-70*k} 220H${370+70*k}M300 190v60M440 190v60`)}
 // bake
 {const a=cue('bake','bake'),k=p(t,a,2.4,v=>v);$('#big').innerHTML=cookie(290,330,270,k,.94+.06*k);$('#mins').textContent=Math.round(10*k);const L=2*Math.PI*160;$('#ring').setAttribute('stroke-dasharray',`${L*k} ${L}`)}
 // done
 {const a=S.done.start;$('#stack').innerHTML=[0,1,2,3].map(i=>{const k=p(t,a-.1+i*.16,.4);return k?`<g opacity="${k}" transform="translate(${290+[0,14,-12,6][i]} ${525-i*62-(1-k)*160})"><ellipse cy="26" rx="190" ry="60" fill="#9a5a24"/>${cookie(0,0,190,1,1,0,.33)}</g>`:''}).join('');
  $('#steam').innerHTML=[200,290,380].map((x,i)=>{const u=((t*.45+i*.33)%1);return `<path opacity="${Math.sin(u*Math.PI)*.8*p(t,a+.8,.5)}" d="M${x} ${250-u*90}q26-30 0-60t0-60"/>`}).join('');
  document.querySelectorAll('.li').forEach((e,i)=>{const k=p(t,a+.5+i*.28,.4);e.style.opacity=k;e.style.transform=`translateX(${(1-k)*40}px)`})}
 ['oven','mix','scoop','bake'].forEach((id,i)=>document.querySelectorAll('#track b')[i].style.width=100*c01((t-S[id].start)/(S[id].end-S[id].start))+'%');
 const g=P.find(w=>t>=w[0]-.25&&t<=w[3]);const r=$('#ptr');if(g){const k=p(t,g[0]-.25,.35),o=Math.min(k,c01((g[3]-t)/.25));r.style.opacity=o;r.style.transform=`translate(${g[1]+(1-k)*160}px,${g[2]+(1-k)*120}px) scale(${1+.09*Math.sin(t*9)})`}else r.style.opacity=0;
};
window.DUR=T.duration;render(0);
if(location.hash==='#play'){const a=new Audio('out/narration.wav');document.body.onclick=()=>a.play();(function f(){render(a.currentTime);requestAnimationFrame(f)})()}
</script></body></html>
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/example-cookies/script.en.json -->
```json
[
  {"id": "title", "say": "Hi team! Here's how to bake chocolate chip cookies, in four easy steps."},
  {"id": "oven",  "say": "Step one. Heat the oven to three seventy five, and line a baking tray with parchment."},
  {"id": "mix",   "say": "Step two. Beat the butter and sugar until fluffy. Then mix in an egg, the flour, and the chocolate chips."},
  {"id": "scoop", "say": "Step three. Scoop small balls of dough, and keep them two inches apart."},
  {"id": "bake",  "say": "Step four. Bake for ten minutes, until the edges turn golden."},
  {"id": "done",  "say": "Let them cool for five minutes, and enjoy!"}
]
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/example-cookies/script.zh.json -->
```json
[
  {"id": "title", "say": "大家好！今天教大家，四步做出巧克力曲奇。"},
  {"id": "oven",  "say": "第一步，把烤箱预热到一百九十度，然后在烤盘上铺一张烘焙纸。"},
  {"id": "mix",   "say": "第二步，把黄油和糖打到蓬松，再加入一个鸡蛋、面粉，还有巧克力豆。"},
  {"id": "scoop", "say": "第三步，把面团挖成小球，每个之间隔开五厘米。"},
  {"id": "bake",  "say": "第四步，烤十分钟，烤到边缘变成金黄色。"},
  {"id": "done",  "say": "放凉五分钟，就可以吃啦！"}
]
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/lips.py -->
```python
"""Lip-sync a take of any length to the narration. lips.py <out dir> <take> <start s> [--steps 5]; run from the lab folder.
Uses LatentSync 1.5's model with its own loop: one model load, frames streamed instead of held in memory, face
landmarks kept beside the take for reuse. Writes avatar.mp4 and mouth-take.json (the take's mouth openings, for synccheck.py)."""
import os, sys, json, time, argparse, threading, queue, subprocess
sys.path.insert(0, "LatentSync")
ap = argparse.ArgumentParser()
ap.add_argument("dir"); ap.add_argument("take"); ap.add_argument("start", type=float)
ap.add_argument("--steps", type=int, default=5); ap.add_argument("--batch", type=int, default=1)
ap.add_argument("--guidance", type=float, default=1.5); ap.add_argument("--solver", default="dpm")
ap.add_argument("--seconds", type=float, default=0); ap.add_argument("--out", default="avatar.mp4")
o = ap.parse_args()
d, take = os.path.abspath(o.dir), os.path.abspath(o.take)
T0 = time.time(); lap = {}
def add(k, t): lap[k] = lap.get(k, 0) + time.time() - t
os.chdir("LatentSync")
import cv2, numpy as np, torch, torch.nn.functional as N
from omegaconf import OmegaConf
from diffusers import AutoencoderKL, DDIMScheduler, DPMSolverMultistepScheduler
from latentsync.models.unet import UNet3DConditionModel
from latentsync.utils.affine_transform import AlignRestore
from latentsync.utils.image_processor import load_fixed_mask
from latentsync.whisper.audio2feature import Audio2Feature
torch.set_grad_enabled(False); torch.backends.cuda.matmul.allow_tf32 = True; torch.backends.cudnn.benchmark = False
F, RES, FPS, dev, dt = 16, 256, 25, "cuda", torch.float16
cfg = OmegaConf.load("configs/unet/stage2.yaml")

t = time.time()
enc = Audio2Feature(model_path="checkpoints/whisper/tiny.pt", device=dev, num_frames=F, audio_feat_length=cfg.data.audio_feat_length)
audio = enc.feature2chunks(feature_array=enc.audio2feat(f"{d}/narr16.wav"), fps=FPS); del enc
total = round(json.load(open(f"{d}/timeline.json", encoding="utf8"))["duration"] * FPS)
if o.seconds: total = min(total, int(o.seconds * FPS))
audio = torch.stack([audio[min(i, len(audio) - 1)] for i in range(total)])
t2 = time.time(); vae = AutoencoderKL.from_pretrained("stabilityai/sd-vae-ft-mse", torch_dtype=dt, local_files_only=True).to(dev)
unet, _ = UNet3DConditionModel.from_pretrained(OmegaConf.to_container(cfg.model), "checkpoints/latentsync_unet.pt", device="cpu")
unet = unet.to(dev, dt).eval()
sched = DDIMScheduler.from_pretrained("configs")
if o.solver == "dpm": sched = DPMSolverMultistepScheduler.from_config(sched.config, algorithm_type="dpmsolver++", solver_order=2, timestep_spacing="trailing", final_sigmas_type="zero")
mask = load_fixed_mask(RES, "latentsync/utils/mask.png")[0:1].to(dev, torch.float32)[None]
torch.manual_seed(1247); noise = torch.randn(1, 4, 1, RES // 8, RES // 8, device=dev, dtype=dt)
align = AlignRestore(resolution=RES, device="cpu", dtype=torch.float32)
FW, FH = align.face_size  # aligned face crop, in pixels
add("load", t); print("loaded", lap, flush=True)

cap = cv2.VideoCapture(take); src = cap.get(cv2.CAP_PROP_FPS);
W, H = int(cap.get(3)), int(cap.get(4))
need = [round(o.start * src) + int(k * src / FPS + .5) for k in range(total)]  # source frame shown at each output frame
if need[-1] >= int(cap.get(cv2.CAP_PROP_FRAME_COUNT)): raise SystemExit("the take is shorter than the narration from this start: choose an earlier start")

# The take never changes, so face landmarks are found once per source frame and kept beside it.
t = time.time(); store = take + ".faces.npz"; key = f"{os.path.getsize(take)}-{int(os.path.getmtime(take))}"; known = {}
if os.path.exists(store):
    z = np.load(store)
    if str(z["key"]) == key: known = dict(zip(z["at"].tolist(), z["lm"]))
todo = {k for k in need if k not in known}
if todo:
    from latentsync.utils.face_detector import FaceDetector
    detect = FaceDetector(device=dev); cap.set(cv2.CAP_PROP_POS_FRAMES, min(todo))
    for k in range(min(todo), max(todo) + 1):
        if not cap.grab(): break
        if k not in todo: continue
        box, l = detect(cap.retrieve()[1][:, :, ::-1].copy())
        if box is None: raise SystemExit(f"no face at source frame {k} of the take")
        known[k] = l.astype(np.int16)
    del detect; at = sorted(known); np.savez(store, key=key, at=np.array(at), lm=np.stack([known[k] for k in at]))
add(f"find {len(todo)} faces", t)

def frames():
    cap.set(cv2.CAP_PROP_POS_FRAMES, need[0]); i, f = need[0] - 1, None
    for k in need:
        while i < k: ok, f = cap.read(); i += 1
        yield f, known[k].astype(int)

def faces_job(q):
    try:
        buf = []; mouth = []
        for f, l in frames():
            t = time.time()
            p = np.round([l[[43, 48, 49, 51, 50]].mean(0), l[101:106].mean(0), l[[74, 77, 83, 86]].mean(0)])
            M, align.p_bias = align.transformation_from_points(p, align.face_template, True, align.p_bias)
            m = l[52:72]; mouth.append(round(float(np.ptp(m[:, 1]) / np.ptp(m[:, 0])), 3)); buf.append((f, M)); add("face (parallel)", t)
            if len(buf) == F * o.batch: q.put(buf); buf = []
        if buf: q.put(buf)
        json.dump(mouth, open(f"{d}/mouth-take.json", "w")); q.put(None)
    except BaseException as e: q.put(e)

def write_job(q):
    while (x := q.get()) is not None:
        enc_p.stdin.write(x.cpu().numpy().tobytes())
    enc_p.stdin.close(); enc_p.wait()

ys, xs = torch.meshgrid(torch.arange(H, device=dev, dtype=torch.float32), torch.arange(W, device=dev, dtype=torch.float32), indexing="ij")
page = torch.stack([xs, ys, torch.ones_like(xs)], -1)
fy, fx = torch.meshgrid(torch.arange(FH, device=dev, dtype=torch.float32), torch.arange(FW, device=dev, dtype=torch.float32), indexing="ij")
crop = torch.stack([fx, fy, torch.ones_like(fx)], -1)
phi = lambda z: .5 * (1 + torch.erf(z / 2 ** .5))
enc_p = subprocess.Popen(["ffmpeg", "-y", "-loglevel", "error", "-f", "rawvideo", "-pix_fmt", "bgr24", "-s", f"{W}x{H}", "-r", str(FPS), "-i", "-", "-c:v", "libx264", "-preset", "veryfast", "-crf", "13", "-pix_fmt", "yuv420p", f"{d}/{o.out}"], stdin=subprocess.PIPE)
fq, wq = queue.Queue(2), queue.Queue(4)
threading.Thread(target=faces_job, args=(fq,), daemon=True).start()
wt = threading.Thread(target=write_job, args=(wq,)); wt.start()
sync = torch.cuda.synchronize; done = 0
encode = lambda x: torch.cat([vae.encode(c).latent_dist.mean for c in x.to(dt).split(16)]) * .18215
while True:
    t = time.time(); b = fq.get(); add("wait for faces", t)
    if b is None: break
    if isinstance(b, BaseException): wq.put(None); raise b
    n = len(b); B = -(-n // F); pad = list(range(n)) + [n - 1] * (B * F - n)
    t = time.time()
    img = torch.from_numpy(np.stack([f for f, _ in b])).to(dev).permute(0, 3, 1, 2).float()      # bgr
    M = torch.from_numpy(np.stack([m for _, m in b])).to(dev).float()
    M3 = torch.cat([M, torch.tensor([[[0., 0, 1]]], device=dev).expand(n, 1, 3)], 1); Mi = torch.linalg.inv(M3)[:, :2]
    g = torch.einsum("hwk,nck->nhwc", crop, Mi); g = g / torch.tensor([W - 1, H - 1], device=dev) * 2 - 1
    inside = N.grid_sample(torch.ones(n, 1, H, W, device=dev), g, align_corners=True)
    face = N.grid_sample(img, g, align_corners=True) + 127 * (1 - inside)
    face = N.interpolate(face, (RES, RES), mode="bicubic", align_corners=False).clamp(0, 255).flip(1) / 127.5 - 1   # rgb
    fp = face[pad]; ref = encode(fp); mk = encode(fp * mask)
    five = lambda x: x.reshape(B, F, *x.shape[1:]).transpose(1, 2)
    cond = torch.cat([N.interpolate(mask, (RES // 8, RES // 8)).to(dt).expand(B, 1, -1, -1)[:, :, None].expand(-1, -1, F, -1, -1), five(mk), five(ref)], 1)
    a = audio[done:done + n][pad].to(dev, dt)
    cfgd = o.guidance > 1
    if cfgd: cond = torch.cat([cond] * 2); a = torch.cat([torch.zeros_like(a), a])
    sync(); add("encode", t); t = time.time()
    sched.set_timesteps(o.steps, device=dev); x = noise.expand(B, -1, F, -1, -1) * sched.init_noise_sigma
    for s in sched.timesteps:
        e = unet(torch.cat([torch.cat([x] * 2) if cfgd else x, cond], 1), s, encoder_hidden_states=a).sample
        if cfgd: u, c = e.chunk(2); e = u + o.guidance * (c - u)
        x = sched.step(e, s, x).prev_sample
    sync(); add("draw mouth", t); t = time.time()
    x = x.transpose(1, 2).reshape(B * F, 4, RES // 8, RES // 8)[:n] / .18215
    out = torch.cat([vae.decode(c.to(dt)).sample for c in x.split(16)]).float()
    out = (out * (1 - mask) + face * mask).clamp(-1, 1).flip(1) * 127.5 + 127.5
    sync(); add("decode", t); t = time.time()
    # Paste back with a soft border: the crop shrunk by w px and blurred, as the original does, written as a formula.
    for k in range(0, n, 8):
        m = M[k:k + 8]; c = torch.einsum("hwk,nck->nhwc", page, m); sc = torch.linalg.det(m[:, :, :2]).sqrt()[:, None, None]
        w = (FW * FH) ** .5 / sc // 20; sg = .3 * (w - 1) + .8
        edge = lambda v, L: phi((torch.minimum(v, L - 1 - v) / sc - w) / sg)
        soft = (edge(c[..., 0], FW) * edge(c[..., 1], FH))[:, None]
        g = torch.stack([(c[..., 0] + .5) / FW, (c[..., 1] + .5) / FH], -1) * 2 - 1
        p = N.grid_sample(out[k:k + 8], g, mode="bicubic", padding_mode="border", align_corners=False).clamp(0, 255)
        wq.put((p * soft + img[k:k + 8] * (1 - soft)).round().byte().permute(0, 2, 3, 1))
    sync(); add("paste", t); done += n; print(done, {k: round(v, 1) for k, v in lap.items()}, flush=True)
t = time.time(); wq.put(None); wt.join(); add("finish file", t)
print("frames", done, "seconds", round(time.time() - T0, 1), "peak GB", round(torch.cuda.max_memory_allocated() / 1e9, 1), {k: round(v, 1) for k, v in lap.items()})
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/make.mjs -->
```js
// One command: script.<lang>.json + deck.html + presenter profile -> out/<lang>/final.mp4
// node make.mjs <projectDir> [--langs en,zh] [--from voice|lips|slides|mix|check]
// Lab folder (models, Python environments, presenter takes) = AVATAR_LAB or ~/avatar-lab
import { spawn } from "child_process";
import { existsSync, mkdirSync, readFileSync, writeFileSync, rmSync } from "fs";
import { dirname, resolve, delimiter } from "path";
import { fileURLToPath } from "url";

const here = dirname(fileURLToPath(import.meta.url));
import { homedir } from "node:os";
const lab = resolve(process.env.AVATAR_LAB || resolve(homedir(), "avatar-lab"));
const args = process.argv.slice(2), opt = (k, d) => (args.includes(k) ? args[args.indexOf(k) + 1] : d);
const fail = (m, code = 2) => { console.error(m); process.exit(code); };
if (!args[0] || args[0].startsWith("--")) fail("usage: node make.mjs <projectDir> [--langs en,zh] [--from voice|lips|slides|mix|check]");
const project = resolve(args[0]), STEPS = ["voice", "lips", "slides", "mix", "check"];
const first = STEPS.indexOf(opt("--from", "voice"));
if (first < 0) fail(`--from must be one of ${STEPS.join(", ")}`);
const profile = JSON.parse(readFileSync(`${lab}/profile.json`, "utf8"));
const env = { ...process.env, PYTHONIOENCODING: "utf8", PYTHONWARNINGS: "ignore" };
const pathKey = Object.keys(env).find((k) => k.toLowerCase() === "path") || "PATH"; // Windows spells it "Path"
env[pathKey] = `${lab}/bin${delimiter}${env[pathKey] || ""}`;
const py = { tts: `${lab}/tts-env/Scripts/python.exe`, ls: `${lab}/ls-env/Scripts/python.exe` }, ffmpeg = `${lab}/bin/ffmpeg.exe`;

function run(name, exe, argv, cwd = lab) {
  return new Promise((done) => {
    const t = Date.now(), p = spawn(exe, argv.map(String), { cwd, env, windowsHide: true, stdio: ["ignore", "pipe", "pipe"] });
    let out = "", err = "";
    p.stdout.setEncoding("utf8").on("data", (x) => (out += x)); p.stderr.setEncoding("utf8").on("data", (x) => (err = (err + x).slice(-6000)));
    p.on("error", (e) => fail(`${name} FAILED\n${e.message}`, 1));
    p.on("close", (code) => { if (code !== 0) fail(`${name} FAILED\n${err.slice(-3000)}`, 1); console.log(`${name}: ${Math.round((Date.now() - t) / 1000)} s`); done(out); });
  });
}
// One video at a time on the graphics card: two at once overflow its 8 GB and both crawl. The lock holds this process id.
const lock = `${lab}/gpu.lock`, alive = (pid) => { try { process.kill(pid, 0); return true; } catch (e) { return e.code === "EPERM"; } };
for (let told = false; ; ) {
  try { writeFileSync(lock, `${process.pid}`, { flag: "wx" }); break; } catch (e) { if (e.code !== "EEXIST") throw e; }
  const pid = Number(readFileSync(lock, "utf8"));
  if (pid && !alive(pid)) { rmSync(lock, { force: true }); continue; }
  if (!told) console.log("waiting: another video is using the graphics card"), (told = true);
  await new Promise((r) => setTimeout(r, 3000));
}
process.on("exit", () => rmSync(lock, { force: true }));
for (const s of ["SIGINT", "SIGTERM"]) process.on(s, () => process.exit(1));
const pick = (text, re) => text.split(/\r?\n/).filter((l) => re.test(l)).join("\n");

for (const lang of opt("--langs", "en").split(",")) {
  // presenter.json in the project overrides the profile, e.g. {"en":{"start":8,"centerX":566}} for a longer video
  const own = existsSync(`${project}/presenter.json`) ? JSON.parse(readFileSync(`${project}/presenter.json`, "utf8")) : {};
  const p = profile[lang] && { ...profile[lang], ...own[lang] }, dir = `${project}/out/${lang}`, on = (s) => STEPS.indexOf(s) >= first;
  if (!p) fail(`no presenter profile for "${lang}" in ${lab}/profile.json`);
  if (!existsSync(`${project}/script.${lang}.json`)) fail(`missing ${project}/script.${lang}.json`);
  mkdirSync(dir, { recursive: true });
  if (on("voice")) console.log(pick(await run(`${lang} voice`, py.tts, [`${here}/voice.py`, lang, project]), /^(take|total|heard)/));
  // Slides are drawn by the processor and lips by the graphics card, so they run side by side.
  const jobs = [];
  if (on("slides") || on("lips")) jobs.push(run(`${lang} slides`, process.execPath, [`${here}/slides.mjs`, project, lang]));
  if (on("lips")) {
    await run(`${lang} 16k audio`, ffmpeg, ["-y", "-loglevel", "error", "-i", `${dir}/narration.wav`, "-ar", 16000, "-ac", 1, `${dir}/narr16.wav`]);
    jobs.push(run(`${lang} lips`, py.ls, [`${here}/lips.py`, dir, p.take, p.start]).then((x) => console.log(pick(x, /^frames/))));
  }
  await Promise.all(jobs);
  if (on("mix")) await run(`${lang} mix`, py.ls, [`${here}/mix.py`, dir, p.centerX]);
  if (on("check")) {
    const out = pick(await run(`${lang} check`, py.ls, [`${here}/synccheck.py`, dir]), /^(lip-synced|control)/);
    console.log(out);
    const at = (k) => Number(out.match(new RegExp(`${k}.*corr at 0: (-?[\\d.]+)`))?.[1]);
    if (!(at("lip-synced") > at("control") + 0.15)) fail("SYNC CHECK FAILED: the mouth does not follow the voice", 1);
  }
  console.log(`done: ${dir}/final.mp4`);
}
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/matte.py -->
```python
"""Cut a person out of ordinary footage (Robust Video Matting). matte.py in.mp4 out.mp4 [bgr-hex]"""
import sys,time,subprocess; sys.path.insert(0,"RVM")
import cv2,torch,numpy as np
from model import MattingNetwork
src,dst=sys.argv[1:3]; col=sys.argv[3] if len(sys.argv)>3 else "bfdcdc"
bg=torch.tensor([int(col[i:i+2],16)/255 for i in (0,2,4)]).view(3,1,1).cuda()
m=MattingNetwork("resnet50").eval().cuda(); m.load_state_dict(torch.load("RVM/rvm_resnet50.pth"))
c=cv2.VideoCapture(src); W,H,F=int(c.get(3)),int(c.get(4)),c.get(5)
p=subprocess.Popen(["ffmpeg","-y","-loglevel","error","-f","rawvideo","-pix_fmt","rgb24","-s",f"{W}x{H}","-r",str(F),"-i","-","-c:v","libx264","-crf","14","-pix_fmt","yuv420p",dst],stdin=subprocess.PIPE)
rec=[None]*4; n=0; t=time.time()
with torch.no_grad():
    while True:
        ok,f=c.read()
        if not ok: break
        x=torch.from_numpy(f[:,:,::-1].copy()).cuda().permute(2,0,1).float()/255
        fg,a,*rec=m(x[None],*rec,downsample_ratio=min(1,512/max(W,H)))
        o=fg[0]*a[0]+bg*(1-a[0]); p.stdin.write((o.clamp(0,1)*255).byte().permute(1,2,0).cpu().numpy().tobytes()); n+=1
p.stdin.close(); p.wait(); print(W,H,n,"frames",round(time.time()-t,1),"s; video s",round(n/F,1),"vram GB",round(torch.cuda.max_memory_allocated()/1e9,2))
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/mix.py -->
```python
"""Cut the presenter out of ordinary footage and place them over the slides. mix.py <out dir> <center-x in source>; run from the lab folder"""
import sys,os,subprocess,time; sys.path.insert(0,"RVM")
import cv2,torch,numpy as np,torch.nn.functional as N
from model import MattingNetwork
d=sys.argv[1]; cx=float(sys.argv[2]); SC=0.95; CX=1545
m=MattingNetwork("resnet50").eval().cuda(); m.load_state_dict(torch.load("RVM/rvm_resnet50.pth"))
A,B=cv2.VideoCapture(f"{d}/avatar.mp4"),cv2.VideoCapture(f"{d}/slides.mp4")
w,h=int(A.get(3)),int(A.get(4)); W,H=int(w*SC),int(h*SC); X=int(CX-cx*SC); Y=1080-H
AU=["-map","0:v","-map","1:a","-af","loudnorm=I=-16:TP=-1.5"]  # optional out/<lang>/music.wav plays under the voice at the level it was made
if os.path.exists(f"{d}/music.wav"): AU=["-i",f"{d}/music.wav","-filter_complex","[1:a]loudnorm=I=-16:TP=-1.5,aresample=48000[a];[2:a]aresample=48000[b];[a][b]amix=inputs=2:duration=first:dropout_transition=999,volume=2,alimiter=limit=0.84:level=0[o]","-map","0:v","-map","[o]"]
p=subprocess.Popen(["ffmpeg","-y","-loglevel","error","-f","rawvideo","-pix_fmt","bgr24","-s","1920x1080","-r","25","-i","-","-i",f"{d}/narration.wav",*AU,"-c:v","libx264","-crf","18","-preset","fast","-pix_fmt","yuv420p","-movflags","+faststart","-c:a","aac","-b:a","160k","-ar","48000","-shortest",f"{d}/final.mp4"],stdin=subprocess.PIPE)
fea=torch.ones(1,1,h,w).cuda(); r=torch.linspace(0,1,50).cuda(); fea[...,:50]*=r; fea[...,-50:]*=r.flip(0)
rec=[None]*4; n=0; t=time.time(); last=None; edge=[]
with torch.no_grad():
    # Warm the matting memory on the first frame so the opening frames are as clean as the rest.
    ok,f=A.read(); z=torch.from_numpy(f[:,:,::-1].copy()).cuda().permute(2,0,1).float()[None]/255
    for _ in range(8): _,_,*rec=m(z,*rec,downsample_ratio=.4)
    A.set(1,0)
    while True:
        ok,s=B.read()
        if not ok: break
        ok,f=A.read()
        if ok: last=f
        x=torch.from_numpy(last[:,:,::-1].copy()).cuda().permute(2,0,1).float()[None]/255
        fg,a,*rec=m(x,*rec,downsample_ratio=.4)
        edge.append(float(a[...,300:,:3].mean())); a=((a-.06)/.88).clamp(0,1)*fea
        fg=((fg-.5)*1.06+.53).clamp(0,1)*torch.tensor([1.03,1.0,.97]).view(1,3,1,1).cuda()  # light grade: the webcam is slightly dull and cool
        q=N.interpolate(torch.cat([fg*a,a],1),(H,W),mode="area")[0]
        S=torch.from_numpy(s).cuda().permute(2,0,1).float()/255
        x0,x1=max(0,X),min(1920,X+W); q=q[:,:,x0-X:x1-X]
        R=S[:,Y:,x0:x1]; R[:]=q[:3].flip(0)+R*(1-q[3:]); p.stdin.write((S.clamp(0,1)*255).byte().permute(1,2,0).cpu().numpy().tobytes()); n+=1
p.stdin.close(); p.wait(); print(n,"frames",round(time.time()-t,1),"s; presenter touches source left edge in",round(float(np.mean(np.array(edge)>.2)),2))
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/pick_take.py -->
```python
"""Steadiest stretch of each take, for profile.json. pick_take.py <seconds> <take.mp4> [...]; run from the lab folder."""
import cv2,numpy as np,sys
from insightface.app import FaceAnalysis
app=FaceAnalysis(allowed_modules=["detection"],root="LatentSync/checkpoints/auxiliary",providers=["CPUExecutionProvider"]); app.prepare(ctx_id=-1,det_size=(512,512))
for x in sys.argv[2:]:
    c=cv2.VideoCapture(x); R=[]; i=0
    while True:
        ok=c.grab()
        if not ok: break
        if i%10==0:
            _,f=c.retrieve(); q=app.get(f); t=c.get(0)/1000
            if q:
                k=q[0].kps; w=np.linalg.norm(k[1]-k[0]); R.append([i/29.98,k[2][0],k[2][1],w,(k[2][0]-(k[0][0]+k[1][0])/2)/w,(k[2][1]-(k[0][1]+k[1][1])/2)/w])
        i+=1
    R=np.array(R); L=float(sys.argv[1]); S=[]
    for s in np.arange(1,R[-1,0]-L-1,1):
        z=R[(R[:,0]>=s)&(R[:,0]<=s+L)]; d=z.std(0); S.append((d[1]/60+d[2]/40+d[3]/8+d[4]*6+d[5]*6,s,z.mean(0).round(2)[1:],np.ptp(z,axis=0).round(2)[1:]))
    S.sort(key=lambda v:v[0]); print(x,"faces",len(R)); [print("start",v[1],"centerX",round(v[2][0]),"score",round(v[0],2)) for v in S[:3]]
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/slides.mjs -->
```js
// Render deck.html frame by frame (window.render(t) is a pure function of time) and pipe frames to ffmpeg in order.
// Several browsers draw at once; any frame can be drawn by any of them because render(t) keeps no state.
// node slides.mjs <projectDir> en            -> out/en/slides.mp4 (needs ffmpeg on PATH; make.mjs sets it)
// node slides.mjs <projectDir> zh 2.5 8 ...  -> out/zh/still-<t>.png
import { createRequire } from "module";
import { readFileSync, writeFileSync } from "fs";
import { spawn } from "child_process";
import { pathToFileURL } from "url";
const require = createRequire(import.meta.url);
const { chromium } = require("playwright");
const [, , project, lang = "en", ...times] = process.argv, dir = `${project}/out/${lang}`, WORKERS = Number(process.env.SLIDE_WORKERS || 4);
writeFileSync(`${dir}/timeline.js`, "window.TIMELINE=" + readFileSync(`${dir}/timeline.json`, "utf8"));
const browsers = [];
async function open() {
  const browser = await chromium.launch({ headless: true });
  browsers.push(browser);
  const page = await browser.newPage({ viewport: { width: 1920, height: 1080 } });
  page.on("pageerror", (e) => { console.error("PAGE ERROR", e.message); process.exit(1); });
  await page.goto(pathToFileURL(`${project}/deck.html`).href + "#" + lang);
  await page.evaluate(() => document.fonts.ready);
  return page;
}
if (times.length) {
  const page = await open();
  for (const t of times.map(Number)) { await page.evaluate((x) => render(x), t); await page.screenshot({ path: `${dir}/still-${t}.png` }); }
} else {
  const FPS = 25, t0 = Date.now(), pages = await Promise.all(Array.from({ length: WORKERS }, open));
  const n = Math.ceil((await pages[0].evaluate(() => DUR)) * FPS), ready = new Map(); // frame number -> jpeg, waiting for its turn
  const ff = spawn("ffmpeg", ["-y", "-loglevel", "error", "-f", "image2pipe", "-c:v", "mjpeg", "-r", `${FPS}`, "-i", "-", "-c:v", "libx264", "-preset", "veryfast", "-crf", "14", "-pix_fmt", "yuv420p", `${dir}/slides.mp4`], { windowsHide: true, stdio: ["pipe", "inherit", "inherit"] });
  const closed = new Promise((r) => ff.on("close", r));
  let next = 0, wrote = 0, writing = false;
  async function flush() {
    if (writing) return;
    writing = true;
    while (ready.has(wrote)) { const b = ready.get(wrote); ready.delete(wrote++); if (!ff.stdin.write(b)) await new Promise((r) => ff.stdin.once("drain", r)); }
    writing = false;
  }
  await Promise.all(pages.map(async (page) => {
    while (next < n) {
      const i = next++;
      await page.evaluate((x) => render(x), i / FPS);
      ready.set(i, await page.screenshot({ type: "jpeg", quality: 95 }));
      flush();
      while (ready.size > 60) await new Promise((r) => setTimeout(r, 20));
    }
  }));
  while (wrote < n || writing) { flush(); await new Promise((r) => setTimeout(r, 20)); }
  ff.stdin.end();
  if (await closed) { console.error("ffmpeg failed"); process.exit(1); }
  console.log("frames", n, "seconds", (Date.now() - t0) / 1000);
}
await Promise.all(browsers.map((b) => b.close()));
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/synccheck.py -->
```python
"""Mouth opening vs narration loudness over the whole video, at a range of lags. synccheck.py <out dir>; run from the lab folder.
Control = the untouched take, whose mouth openings lips.py saved in mouth-take.json. Reads every second frame."""
import sys; d = sys.argv[1]; avatar = sys.argv[2] if len(sys.argv) > 2 else "avatar.mp4"; sys.path.insert(0, "LatentSync")
import json, cv2, torch, numpy as np, librosa  # torch first: it brings the CUDA libraries the detector needs
from insightface.app import FaceAnalysis
app = FaceAnalysis(allowed_modules=["detection", "landmark_2d_106"], root="LatentSync/checkpoints/auxiliary", providers=["CUDAExecutionProvider", "CPUExecutionProvider"])
app.prepare(ctx_id=0, det_size=(512, 512))
y, sr = librosa.load(f"{d}/narr16.wav", sr=16000); env = librosa.feature.rms(y=y, frame_length=1280, hop_length=640, center=True)[0]
c = cv2.VideoCapture(f"{d}/{avatar}"); m, miss = [], 0
while c.grab():
    if len(m) % 2: m.append(m[-1]); continue
    fs = app.get(c.retrieve()[1])
    if not fs: miss += 1; m.append(m[-1] if m else 0); continue
    l = fs[0].landmark_2d_106[52:72]; m.append(float(np.ptp(l[:, 1]) / np.ptp(l[:, 0])))
corr = lambda a, b: float(np.corrcoef(a[::2], b[::2])[0, 1])
for name, m, miss in (("lip-synced", m, miss), ("control (original)", json.load(open(f"{d}/mouth-take.json")), 0)):
    n = min(len(m), len(env)); m = np.array(m[:n]); e = env[:n]
    res = {k: round(corr(m[max(0, k):n + min(0, k)], e[max(0, -k):n - max(0, k)]), 2) for k in range(-10, 11, 2)}
    best = max(res, key=res.get); print(name, "frames", n, "no-face", miss, "corr at 0:", res[0], "best lag frames:", best, res[best])
```
<!-- /GUILDOS-FILE -->

<!-- GUILDOS-FILE: libs/skill_book/videoGeneration/pipeline/voice.py -->
```python
"""Narrate script.<lang>.json in the presenter's cloned voice. voice.py <lang> <projectDir>; run from the lab folder.
Writes out/<lang>/narration.wav and timeline.json. Transcribes the take and tries another if words are wrong."""
import json, sys, re, difflib
import numpy as np, soundfile as sf, torch, librosa
from qwen_tts import Qwen3TTSModel

lang, project = sys.argv[1:3]
out_dir = f"{project}/out/{lang}"
NAME = {"en": "English", "zh": "Chinese"}
BATCH = 6  # six lines at once peaked at 7.1 of 8 GB
prof = json.load(open("profile.json", encoding="utf8"))[lang]
script = json.load(open(f"{project}/script.{lang}.json", encoding="utf8"))

m = Qwen3TTSModel.from_pretrained("models/qwen", device_map="cuda:0", dtype=torch.bfloat16, attn_implementation="sdpa")

prompt = m.create_voice_clone_prompt(ref_audio=prof["refWav"], ref_text=prof["refText"], x_vector_only_mode=False)
from faster_whisper import WhisperModel
ear = None
norm = lambda t: re.sub(r"[^a-z0-9\u4e00-\u9fff]", "", t.lower())
# Similarity to the reference was 0.991 to 0.992 for every attempt measured, so one take is enough unless words are wrong.
for seed in (7, 21, 42):
    torch.manual_seed(seed)
    wavs = []
    for i in range(0, len(script), BATCH):
        part = script[i:i + BATCH]
        got, sr = m.generate_voice_clone(text=[x["say"] for x in part], language=[NAME[lang]] * len(part), voice_clone_prompt=prompt)
        wavs += [librosa.effects.trim(np.asarray(x, dtype=np.float32), top_db=40)[0] for x in got]
    out, pos, slides = [np.zeros(int(.35 * sr), np.float32)], .35, []
    for line, w in zip(script, wavs):
        w = w * (.85 / np.abs(w).max())
        gap = np.zeros(int(.4 * sr), np.float32)
        slides.append({**line, "start": round(pos, 3), "end": round(pos + len(w) / sr, 3)})
        out += [w, gap]
        pos += (len(w) + len(gap)) / sr
    audio = np.concatenate(out + [np.zeros(int(.5 * sr), np.float32)])
    sf.write(f"{out_dir}/narration.wav", audio, sr)
    print("total", round(len(audio) / sr, 1), "s")

    if ear is None: ear = WhisperModel("small", device="cpu", compute_type="int8", cpu_threads=8)
    words = []
    for seg in ear.transcribe(f"{out_dir}/narration.wav", language=lang, word_timestamps=True)[0]:
        words += [{"w": x.word.strip(), "s": round(float(x.start), 2), "e": round(float(x.end), 2)} for x in seg.words]
    match = difflib.SequenceMatcher(None, norm("".join(x["say"] for x in script)), norm("".join(x["w"] for x in words)), autojunk=False).ratio()
    print("take", seed, "matches the script", round(match, 2), flush=True)
    if match > .85: break
json.dump({"lang": lang, "duration": round(len(audio) / sr, 3), "slides": slides, "words": words},
          open(f"{out_dir}/timeline.json", "w", encoding="utf8"), ensure_ascii=False, indent=1)
print("heard", " ".join(x["w"] for x in words))
```
<!-- /GUILDOS-FILE -->

# unslop-ui

**10 rules that stop your site or app from looking AI-generated.** A Claude Code skill, written in Brazilian Portuguese.

![The same screen before and after the rules](img/antes-depois.png)

[Leia em português](README.md)

## The video

[![Preview of the video, in Portuguese](video/previa.gif)](https://cdn.jsdelivr.net/gh/aliborhothamud/unslop-ui-skill@main/video/tire-o-slop.mp4)

The 10 rules in 63 seconds, in Portuguese. Click the preview for the full video with sound.

## Install

```bash
npx skills add aliborhothamud/unslop-ui-skill -g
```

Then ask Claude to "unslop" a screen. It removes colored left borders, redundant help text, nested modals, slogan
titles, vanity numbers, badges on every row, layout shift and more, and lists what it cut and what it kept on purpose.

## Does it work?

Blind judges scored each screen from 0 to 20 on the ten rules.

| Task | With the skill | Without |
|---|---|---|
| Fix a screen with all 10 problems | 20 | 14 |
| Build a screen from scratch | 20 | 18 |

One round each, on a screen built for the test, scored on the skill's own rules: a good sign, not proof.

## Credit

The rules come from ["How to unslop your UI, part 1"](https://x.com/gkurttech/status/2136014514784989589) by
[@gkurttech](https://x.com/gkurttech). The video here
follows the structure of the original, rebuilt from scratch in Portuguese with its own soundtrack. The Portuguese text, the additions marked **[nosso]** and the test are ours. This
repository is not affiliated with the video's author.

---

By Ali Hamud, [Pulpo Labs](https://pulpolabs.com.br). MIT license.

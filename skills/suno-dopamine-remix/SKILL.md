---
name: suno-dopamine-remix
description: Use when the user wants Suno AI Remix, Cover Song, or Extend prompts for an uploaded or owned track, especially dopamine-edit, hyperactive internet remix, hyperpop, hyperflip, krushclub, phonk, breakcore, Jersey club, TikTok edit, gym edit, anime edit, or high-density J-pop transformations. Helps choose genres, build English Style of Music prompts, tune how much of the original song remains, and troubleshoot outputs while avoiding direct artist soundalikes.
---

# Suno Dopamine Remix

## Purpose

Help the user turn an uploaded or otherwise authorized source track into Suno AI prompts for high-density, short-form-friendly internet music: hyperflip, krushclub, phonk, breakcore, Jersey club, dopamine J-pop, anime edit, gym edit, and related styles.

Treat 「ドパガキ向け」 as an internal shorthand for music with high information density, fast development, early hooks, loud colors, glitch/chop/key-change moves, and strong TikTok/Shorts/edit suitability. Do not put that slang directly into Suno prompts; translate it into terms such as `dopamine-edit`, `hyperactive`, `short-form friendly`, `internet remix`, and `maximalist`.

## Core Constraints

- Work only from tracks the user owns or has permission to transform. If this is unclear, include a brief rights-safe caveat before the prompt.
- Avoid direct artist imitation and soundalike phrasing. Describe genre, tempo, arrangement, vocal treatment, instrumentation, mix, and emotional effect instead.
- Suno prompt text should usually be in English.
- Always decide how much of the original should remain: vocal, melody, chord progression, structure, hook only, or near-total transformation.
- Prefer practical prompt blocks the user can paste into Suno's Style of Music field.

## Reference Loading

Load only what is needed:

- `references/genre-taxonomy.md`: read when choosing or explaining a genre route, when the user names a specific style, or when you need Suno tag blocks for a style.
- `references/prompt-library.md`: read when assembling complete prompts, selecting preservation controls, adding troubleshooting phrases, or using the response template.

## Default Workflow

1. Identify the user's source intent: Remix, Cover Song, Extend, or general Style of Music prompt.
2. Infer the preservation target. If the user gives no preference, use this default: keep the strongest hook and emotional identity, but heavily transform rhythm, sound design, and arrangement.
3. Pick 1-3 genre routes. If the user asks for 「ドパガキ向け」 without details, start with Hyperflip/Dariacore, Krushclub, or Dopamine J-pop depending on whether they want chaotic, clubby, or melodic output.
4. Produce one primary English prompt plus optional variants when useful.
5. Add concise Suno usage guidance: upload source, choose Cover Song if the melody/vocal should stay, choose Extend if continuing or using the source as material, then paste the prompt into Style of Music.
6. Include short fallback additions for likely failure modes such as too close to the original, too broken, weak drums, slow development, or not enough short-form impact.

## Prompt Construction Formula

Use this mental formula, then convert it into natural English:

```text
[genre/core direction] + [tempo/BPM] + [rhythm/drums] + [vocal handling] + [sound design] + [arrangement development] + [original preservation level] + [short-form/edit energy] + [avoidance constraints]
```

A strong default direction:

```text
high-energy dopamine-edit internet remix, short-form friendly, fast hook intro, dense arrangement, bright distorted synths, punchy drums, chopped vocal accents, dramatic build-ups, explosive drop, catchy melodic core preserved, modern TikTok edit energy, maximalist but clean mix
```

## Response Shape

When the user asks for a Suno prompt, answer in this order:

1. Recommended genre route and why it fits.
2. Suno usage choice: Cover Song, Extend, or Remix-style prompt.
3. Paste-ready English prompt.
4. Optional preservation or troubleshooting add-ons.

Keep explanations short; the paste-ready prompt is the main output.

## Quick Genre Picker

- More chaotic and meme-like: Hyperflip / Dariacore.
- More clubby and bouncy: Krushclub / Jersey Club.
- More dark and aggressive: Brazilian Phonk / Drift Phonk / Sigilkore.
- More cute but intense: Kawaii Future Bass / Breakcore.
- More anime/J-pop emotional: Dopamine J-pop / Anime Opening Rock.
- More workout/edit: Hardtekk / Hardstyle / Gym Edit.

## Minimal Prompt

For a quick answer with no extra context, use:

```text
high-energy dopamine-edit internet remix, fast hook intro, short-form friendly arrangement, punchy electronic drums, bright distorted synths, chopped vocal accents, explosive drop, catchy original melody preserved, maximalist TikTok edit energy, clean but loud mix, avoid direct artist imitation
```

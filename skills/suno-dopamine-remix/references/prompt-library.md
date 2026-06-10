# Prompt Library Reference

## Prompt Construction Formula

Suno向けプロンプトは、原則として以下の順で組む。

1. Uploaded audioを参照する宣言
2. 原曲から保持する要素
3. 変換先ジャンル
4. BPM・ドラム・ベース・音色
5. 展開方針
6. Short-form向けのフック指定
7. 禁止事項

### Base Template

```text
Use the uploaded audio as the core source material. Reimagine it as a hyperactive dopamine-edit remix while preserving the main melody, hook timing, chord progression, and recognizable motifs.

Transform the arrangement into: [GENRE BLOCK HERE].

Make the hook arrive within the first 15 seconds. Add dense transitions every 4 to 8 bars, glitch fills, stutter cuts, risers, sudden half-bar drops, vocal chops, pitch-shifted adlibs, short ear-candy moments, and a loud modern internet mix.

Keep the song catchy, chaotic, high-energy, short-form friendly, and emotionally exaggerated. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

## Recommended Default Prompt

最初に使うなら、Hyperflip + Krushclub + Jersey Club + Glitch系を混ぜた以下が最も汎用的。

```text
Use the uploaded audio as the core source material. Reimagine it as a hyperactive dopamine-edit remix while preserving the main melody, hook timing, chord progression, and recognizable motifs.

Transform the arrangement into a chaotic hyperflip / krushclub / Jersey club internet remix: 160-180 BPM, bouncy Jersey club kick patterns, frantic breakbeats, distorted 808s, bitcrushed synth leads, nightcore-like pitched vocal chops, playful glitch fills, sudden half-bar drops, risers, rewind effects, and short meme-like ear-candy transitions.

Make the hook arrive within the first 15 seconds. Add dense transitions every 4 to 8 bars. Keep the structure short-form friendly: intro, instant hook, chaotic verse flip, bigger hook, fake-out drop, final explosive hook.

Keep it catchy, chaotic, high-energy, emotionally exaggerated, and extremely online. Loud modern mix, punchy drums, bright synths, strong sub bass, crisp vocal chops. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

## Genre-Specific Complete Prompts

### Hyperflip / Dariacore Complete Prompt

```text
Use the uploaded audio as the core source material. Preserve the most recognizable melody, hook timing, and chord progression, but redesign the rhythm, sound palette, and drops.

Transform it into a frantic hyperflip / dariacore remix: 170-190 BPM, chaotic breakbeats, Jersey club bounce, nightcore pitch energy, chopped vocal fragments, playful meme-like edits, bright supersaws, bitcrushed fills, abrupt half-bar transitions, sudden genre switches, and maximalist internet EDM.

Make the hook arrive within the first 15 seconds. Add a dense transition or ear-candy moment every 4 to 8 bars. Use fake-out drops, glitch fills, rewind effects, short vocal chops, and explosive final hook energy.

Keep it catchy, chaotic, short-form friendly, and emotionally exaggerated. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

### Krushclub Complete Prompt

```text
Use the uploaded audio as the core source material. Preserve the main hook and melodic identity, but rebuild the instrumental as a high-energy club edit.

Transform it into a krushclub / krushfunk remix: 145-160 BPM, Jersey club kick pattern, distorted 808s, bitcrushed synth leads, bouncy club rhythm, aggressive sidechain, chopped rap-style vocal hits, glossy TikTok edit energy, and short explosive drops.

Make the first drop or hook happen quickly. Keep the arrangement compact and viral: intro, hook, club drop, quick breakdown, bigger final drop. Add glitch fills, vocal stutters, risers, and abrupt cuts.

Keep it loud, bouncy, catchy, and extremely online. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

### Brazilian Phonk Complete Prompt

```text
Use the uploaded audio as the core source material. Preserve the strongest melody or hook motif, but transform the groove and bass into a dark gym-edit style.

Transform it into a Brazilian phonk remix: 140-160 BPM, aggressive baile funk rhythm, distorted drift phonk bass, loud 808 cowbells, chopped vocal chants, hard clipping, dark club atmosphere, repetitive hypnotic hook, and explosive drop sections.

Make the rhythm instantly physical and danceable. Use short vocal chops, aggressive percussion fills, distorted bass slides, and a powerful final drop. Keep the arrangement loop-friendly for short-form video edits.

Keep it dark, energetic, aggressive, and addictive. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

### Breakcore / Lolicore Complete Prompt

```text
Use the uploaded audio as the core source material. Preserve the emotional melody and most recognizable hook, but transform the drums and transitions into cute-chaotic breakcore.

Transform it into a cute-chaotic breakcore / lolicore-inspired remix: 180-210 BPM, chopped amen breaks, glitchy drum edits, sugary synths, pitched-up vocal chops, anime-like sparkle, abrupt fills, emotional chord stabs, and cute but violent internet chaos.

Make the hook arrive quickly and keep the drums constantly evolving. Add micro-edits, stutters, rapid fills, sudden breakdowns, and a final section that feels more intense than the first hook.

Keep it hyperactive, emotional, cute, chaotic, and short-form friendly. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

### Dopamine J-pop / Anime Opening Complete Prompt

```text
Use the uploaded audio as the core source material. Preserve the original vocal melody, lyrical phrasing, hook timing, and chord progression as much as possible.

Transform it into a dopamine J-pop anime opening rock remix: fast pop-rock drums, bright guitars, sparkling synth layers, busy bassline, dramatic pre-chorus, huge chorus, dense melodic counterlines, emotional bridge, and a key change near the final hook.

Make the chorus feel larger than the original. Add fast transitions, tom fills, guitar accents, synth arpeggios, dramatic risers, and a final chorus with maximum emotional lift.

Keep it catchy, dramatic, high-energy, polished, and anime-opening friendly. Avoid copying any specific artist. Do not create a direct soundalike. Use only the uploaded source as reference.
```

## Preservation Controls

### Original Vocalをできるだけ残したい場合

```text
Preserve the original vocal melody and lyrical phrasing as much as possible, but transform the instrumental, drums, bass, sound design, and transitions into the new style.
```

### 原曲メロだけ残して別物にしたい場合

```text
Preserve only the most recognizable melody and chord progression. Completely redesign the drums, bass, tempo feel, arrangement, sound palette, and drop sections.
```

### 原曲の構成を残したい場合

```text
Keep the original song structure mostly intact, but intensify each section with denser drums, brighter synths, stronger transitions, and a more explosive final hook.
```

### 構成も含めてShorts向けに圧縮したい場合

```text
Compress the arrangement for short-form video: hook within 15 seconds, no long intro, no slow buildup, frequent transitions, instant payoff, and a final section that can loop cleanly.
```

### 可愛さを増やしたい場合

```text
Add a cute digital palette: chiptune sparkles, toy-like plucks, bubbly arps, pitched-up vocal chops, bright major chords, and playful anime-game energy.
```

### ダークさを増やしたい場合

```text
Make the atmosphere darker and more aggressive: distorted 808s, minor-key synths, eerie plucks, hard clipping, stuttered vocal cuts, and underground internet rap energy.
```

## Troubleshooting

### 生成結果が原曲に寄りすぎる

追記する。

```text
Completely redesign the drums, bass, sound palette, tempo feel, transitions, and drop sections. Keep only the recognizable hook melody and chord progression.
```

### 生成結果が原曲から離れすぎる

追記する。

```text
Preserve the original melody, hook timing, chord progression, and vocal phrasing more clearly. The remix should still be recognizable as the uploaded song.
```

### ボーカルが崩れる

追記する。

```text
Keep the vocal melody clear and intelligible. Use vocal chops only as secondary effects, not as a replacement for the main vocal line.
```

### 展開が遅い

追記する。

```text
No long intro. Start with an immediate recognizable motif and reach the first hook or drop within 15 seconds.
```

### 音が普通すぎる

追記する。

```text
Increase the dopamine-edit energy: more glitch fills, stutter cuts, pitch-shifted adlibs, ear-candy transitions, sudden half-bar drops, and exaggerated final hook impact.
```

### うるさすぎて破綻する

追記する。

```text
Keep the mix punchy but controlled. Maintain a clear main melody and stable groove while using chaotic edits only as transitions and fills.
```

### ドラムが弱い

追記する。

```text
Make the drums louder and more physical: punchy kick, crisp snare, aggressive percussion fills, strong sidechain, and a clear club-ready groove.
```

### TikTok/Shortsっぽくならない

追記する。

```text
Make it short-form friendly and loopable: instant hook, repeated catchy motif, strong drop moment, memorable vocal chop, and a clean loop point at the end.
```

## Output Format for Assistant

ユーザーに返すときは、以下の形を基本にする。

1. 推奨ジャンル
2. Sunoでの使い方
3. Style of Music欄に入れる完成プロンプト
4. 必要に応じた調整用追記文

### Response Template

```markdown
## 推奨ジャンル

今回は `[genre]` が合いそうです。
理由: [brief reason]

## Sunoでの使い方

- 原曲の歌やメロディを残すなら Cover Song
- 素材として展開したいなら Extend
- 以下を Style of Music に入力

## Prompt

```text
[prompt]
```

## 崩れた場合の追記

```text
[troubleshooting add-on]
```
```

## Quick Genre Picker

ユーザーの要望に応じて以下のように選ぶ。

- とにかくドパガキ最大値: Hyperflip / Dariacore
- TikTokクラブ感: Krushclub / Jersey Club
- ジム・車・アニメedit: Brazilian Phonk / Drift Phonk
- 暗いネットラップ感: Sigilkore / Internet Rap
- 可愛いけど激しい: Breakcore / Lolicore / Kawaii Future Bass
- アニソン化: Dopamine J-pop / Anime Opening Rock
- 原曲を速く可愛くしたい: Nightcore / Sped-up Edit
- 重くて硬いRave感: Hardstyle / Jumpstyle / Hardtekk

## Minimal Prompt

短く済ませたい場合はこれを使う。

```text
Use the uploaded audio as the core source material. Remix it into a hyperactive dopamine-edit internet track with a fast hook, dense transitions, glitch fills, vocal chops, distorted 808s, bright synths, bouncy club drums, sudden drops, and short-form video energy. Preserve the recognizable melody and hook timing, but redesign the drums, bass, sound palette, and arrangement. Avoid copying any specific artist or creating a direct soundalike.
```

## Notes

- Sunoではプロンプトが長すぎると意図が薄まることがあるため、最初は Recommended Default Prompt か Minimal Prompt から始める。
- 方向性を変えたいときはジャンルブロックだけ差し替える。
- うまくいかない場合はプロンプト全体を作り直すより、Troubleshootingの1文を末尾に追加する。
- 「何を残すか」と「何を変えるか」を明確にすると、Cover/Remixの結果が安定しやすい。


# 🎬 Grok オープニングムービー プロンプト

**用途**: ゲームタイトル「満員電車サバイブ」のOPムービー (5〜10秒想定 / Grok Imagine Video)
**世界観**: 紙芝居プロンプト ([PROMPTS_紙芝居.md](PROMPTS_紙芝居.md)) と地続き
**スタイル基調**: anime mobile game / cel shading / 朝の通勤ラッシュ

---

## ⏱️ 構成（5〜8秒想定の絵コンテ）

| 秒 | カット | 内容 |
|---|---|---|
| 0.0 - 1.5s | 自室クローズアップ | アラーム鳴るスマホ → 主人公の半目アップ |
| 1.5 - 3.0s | 街中疾走 | スーツのまま駅へ走る・コートの裾と髪が風に |
| 3.0 - 4.5s | 駅ホーム | 巨大な満員電車が画面を轟音で塞ぐ・ドア開く |
| 4.5 - 6.0s | 突入 | 人波に押し込まれる・カメラ360°回転で混沌 |
| 6.0 - 8.0s | タイトル | 主人公が吊り革を掴み睨む顔ドアップ → 黒画面に文字 |

---

## 🚀 メインプロンプト（Grok Imagine / Aurora Video 用）

**コピペ用 1ブロック**

```
A cinematic anime opening movie for a Japanese mobile game titled "Crowded Train Survive".
Style: vibrant cel-shaded anime, thick black outlines, dramatic rim light, saturated colors,
Shinkai-meets-shounen energy, 90s anime OP energy reimagined, 24fps anime motion.

Sequence in one continuous flow:
(1) Tight macro on a smartphone alarm vibrating on a wooden nightstand, screen glowing cold blue.
A young Japanese salaryman's hand slams down on it. Cut to his face: half-lidded tired eyes snap open.
(2) Whip pan to him sprinting in a navy suit, tie flying horizontally behind him, breath visible,
running across a sunrise-lit city street, low-angle hero shot, motion lines.
(3) Hard cut to a railway platform: a massive overcrowded commuter train rushes in from the left,
windows packed with squished silhouettes of suited passengers, sparks on the rails, wind blasting the camera.
(4) Doors hiss open. Camera plunges first-person into a tsunami of suited bodies pushing the hero inward,
rotating 360 degrees through the chaos with backpacks, elbows, perfume mist, headphones, briefcases swirling past.
(5) Final beat: the salaryman grips a hanging strap with white knuckles, eyes burning with resolve,
sweat drop on his temple, dramatic upward camera tilt. Quick zoom-in on his determined glare.
(6) Smash to black. A bold red Japanese game-logo style title card flashes briefly.

Camera moves: macro push-in, whip pan, dolly side-track, FPV plunge, 360 orbit, zoom punch, smash cut.
Pacing: fast cuts every 1.0-1.5 seconds, escalating tempo toward the title card.
Audio vibe (for sync reference, not generated): driving taiko drums + synth bass + train horn stab.
Aspect ratio: 16:9 cinematic widescreen, 5 to 8 seconds.
```

---

## 🎯 短尺版（5秒・1ショット）

タイトルカードに直行したい場合の凝縮版。

```
5-second anime opening cinematic, vibrant cel-shaded style with thick outlines.
A young Japanese salaryman in a navy suit and blue striped tie is shoved into an overcrowded
Tokyo commuter train at sunrise. Camera plunges through the open train doors in first-person,
rotating 360 degrees through a chaotic crush of silhouetted commuters, backpacks and ties flying,
golden morning light streaking through windows. Final beat: the salaryman grabs a hanging strap,
locks determined eyes onto the camera with a sweat drop on his temple, quick zoom-in,
smash cut to a red Japanese-style game title logo. 16:9 widescreen, 24fps anime motion,
dramatic taiko drum energy.
```

---

## 🎨 ロング版（10秒・もう少し物語）

紙芝居PROLOGUE-01〜05をそのまま映像化する版。

```
10-second cinematic anime opening, vibrant cel-shaded style, Shinkai-quality lighting,
thick black outlines, saturated morning colors.

A young Japanese salaryman wakes to a vibrating phone alarm (macro overhead shot),
washes up and tightens his blue striped tie in a mirror (over-shoulder shot),
steps out of his apartment door looking up at the pale orange dawn sky (low angle hero shot),
walks alone onto a train platform as a massive overcrowded commuter train screams in
from the left (wide establishing shot, motion blur on train),
gets pushed by an unseen tidal wave of suited commuters into the open doors
(camera FPV plunge with 360 orbit through chaos: backpacks, elbows, perfume mist, headphone cables).

Final beat: the salaryman grips a hanging strap, eyes burn with quiet resolve, single sweat drop,
camera punches in on his face, smash to black, bold red Japanese-style game title card flashes.

Camera: macro, dolly, whip pan, FPV orbit, zoom punch. Pacing: 1.0-1.3s per cut, accelerating.
16:9 cinematic widescreen, anime 24fps, dramatic taiko-and-synth energy.
```

---

## 🟥 ネガティブ / 除外指示（Grokは効きが弱いが念のため）

```
no on-screen text in the body of the video, no captions, no subtitles, no time stamps, no clock numbers,
no station name signs with text, no advertisement billboards with readable text,
no western comic style, no 3D rendered look, no photorealism, no live action,
no slow boring pacing, no static talking heads, no watermark, no logo overlays except the final title card
```

---

## 🎵 BGM参考イメージ（動画に被せる用 / 別途生成・選曲）

- テンポ: BPM 140〜160
- 構成: 静かなピアノ4小節 → ドラム入り → タイトル直前にブレイク → 一気に open
- 雰囲気: 「攻殻機動隊 OP」×「東京リベンジャーズ OP」×「ペルソナ5 戦闘曲」
- 効果音: 駅メロチャイム1音、ドア開閉ブザー、警笛、群衆ノイズ、心音

---

## 🧪 Grok 投げ方Tips

1. **1回目**: 上記「メインプロンプト」をそのまま投げる
2. **2回目**: 出た動画の不満ポイント（速すぎ / 顔が崩れる / 背景が違う）を `keep everything but ...` 形式で指示
3. **顔の同一性**: Grokは i2v 弱めなので、最終カット（吊り革を掴む決め顔）は別途 [PROMPTS_キャラ.md](PROMPTS_キャラ.md) CHAR-02 を i2i 参照に渡すと安定
4. **タイトル文字**: 動画内に焼かないで、最後のフレームを書き出してから別途PhotoshopやCanvaで「満員電車サバイブ」ロゴを乗せた方が綺麗
5. **長さ**: Grokは5秒推奨。10秒版は2本に分けて編集ソフトで繋ぐと品質落ちない

---

## 📂 関連ファイル

- [PROMPTS_紙芝居.md](PROMPTS_紙芝居.md) — 10枚静止画版（同世界観）
- [PROMPTS_キャラ.md](PROMPTS_キャラ.md) — 主人公の参照画像生成用
- [PROMPTS_共通.md](PROMPTS_共通.md) — 全体スタイル土台

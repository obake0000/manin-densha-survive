# 🎨 共通スタイル定義（全プロンプトに付ける土台）

すべての画像をブレないトンマナで揃えるための共通指示。
各プロンプトの末尾 or 先頭にコピペして使う。

---

## 🟦 共通ポジティブ（STYLE_BASE）

```
anime mobile game asset, vibrant saturated colors, thick black outlines, cel shading,
dramatic rim light, glossy highlights, Japanese commute theme, morning warm light tone,
ultra clean illustration, high detail, professional game art
```

## 🟥 共通ネガティブ（NEG_BASE）

```
photo realistic, 3d render, blurry, low contrast, watermark, signature, logo, text artifacts,
extra limbs, deformed hands, ugly face, jpeg artifacts, washed out, western comic style
```

## 📐 アスペクト比の使い分け

| 用途 | 比率 | 備考 |
|---|---|---|
| 背景・シーン全体 | 9:16 | スマホ縦持ち画面 |
| キャラ立ち絵・敵 | 3:4 or 1:1 | 透過PNG前提 |
| UIパーツ・アイコン | 1:1 | 64〜256px想定 |
| FX・演出 | 1:1 | 透過PNGで重ね用 |
| バナー・タイトル | 16:9 | ストア・SNS用 |

## 🪟 透過 / 背景指定の書き分け

- **キャラ・敵・UI・FX** → `transparent background, isolated subject, no scene, sticker style, plain solid alpha`
- **背景シーン** → `no characters, no people, empty scene, environment only, game background`

## 🔁 キャラ統一のコツ

1. 主人公サラリーマンを `PROMPTS_キャラ.md` の #1 で1枚生成
2. 以降は **ipadapter / cref / image reference** にその画像を使う
3. 表情だけ差し替える指示にすれば同一キャラで安定
4. Midjourney なら `--cref <URL> --cw 80`
5. NanoBanana / Imagen3 なら参照画像をアップして「同じキャラで」

## 📂 ファイル一覧

- [PROMPTS_背景.md](PROMPTS_背景.md) — 6枚 (BG)
- [PROMPTS_キャラ.md](PROMPTS_キャラ.md) — 5枚 (主人公差分)
- [PROMPTS_脅威.md](PROMPTS_脅威.md) — 10枚 (敵キャラ)
- [PROMPTS_UI.md](PROMPTS_UI.md) — 10枚 (HUD/ボタン)
- [PROMPTS_演出.md](PROMPTS_演出.md) — 8枚 (FX/エフェクト)

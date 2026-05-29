# 🎬 シーン合成画 — 10枚

**狙い**: 単体チビキャラじゃなく、**ワイドな満員電車戦闘シーン1枚絵**を作る。
参考スクリーンショット (急ブレーキ!!人の壁) のような **主人公+脅威+群衆+シャウト枠スペース** の構図。

**スタイル基本**: アニメ調イラスト・劇画風・電車内のリアル空気感・群衆の感情豊かな表情
**アスペクト比**: 4:3 横長 (1200×900) — 画面いっぱい表示用
**置き場所**: ゲーム画面の主役 (現在の `enemy-XX.png` の代わりに使う)

---

## 🟦 共通スタイル (全プロンプトに追加)

```
anime illustration style, cinematic wide angle composition, packed Tokyo commuter train interior,
detailed crowd of background passengers with varied reactions, painted look with bold outlines,
dramatic dynamic lighting, harsh fluorescent train light from above, slight motion blur,
manga style impact, salaryman protagonist visible in center foreground,
LEAVE TOP 20% EMPTY for shouting title text overlay, 4:3 aspect ratio, high detail
```

**NEG**:
```
chibi style, sticker style, isolated character, transparent background, simple,
flat color, deformed hands, multiple subjects floating in void, low detail, blurry
```

---

## SCENE-01: 急ブレーキ — 人の壁

```
{common style above}
SCENE: sudden train brake, all packed passengers tilted forward in unison like dominoes,
salaryman protagonist in center foreground gripping single overhead handle desperately with one hand,
his face panicked with sweat drops flying, body diagonal,
crowd behind toppling into him, faces of shock and irritation,
horizontal speed lines, white flash on edges
```

---

## SCENE-02: 巨大リュック直撃

```
{common style above}
SCENE: salaryman protagonist in center foreground, eyes wide in horror,
massive black backpack swinging into frame from upper left with motion blur arc,
yellow lightning impact marks at collision point,
crowd around frozen watching the impact, some looking away,
dramatic foreshortening on the incoming backpack
```

---

## SCENE-03: 香水OL接近

```
{common style above}
SCENE: salaryman protagonist holding breath, eyes watering, hand covering nose,
elegant office lady beside him in center with smug smile spraying perfume,
huge pink heart-shaped scent cloud dominating the air,
sparkles and flower petals floating, other passengers in background coughing,
soft pink aura overpowering the train interior
```

---

## SCENE-04: ドア前動かないマン (壁)

```
{common style above}
SCENE: salaryman protagonist desperately reaching forward, sweating profusely,
huge motionless wall of unmoving headphone-wearing passenger blocking the train door from behind,
train doors visible behind the wall figure, station platform visible through gaps,
salaryman's stop-screaming "降ります!" expression, hands extended in vain,
gray oppressive atmosphere, station lights flashing
```

---

## SCENE-05: 肘アタックおじさん

```
{common style above}
SCENE: middle-aged salaryman with newspaper widely opened, sharp elbow jutting toward viewer,
hero salaryman protagonist in foreground reacting in pain, hand on side,
newspaper text visible, elbow exaggerated in perspective foreshortening,
crowd around looking annoyed, sparkles of impact, manga concentration lines on elbow
```

---

## SCENE-06: 夜勤帰り酔っ払い

```
{common style above}
SCENE: heavily drunk middle-aged salaryman with loosened tie collapsing sideways
onto the hero protagonist, snore bubble visible, beer can in hand,
hero buckling under weight with sweat drops, red flushed face on drunk,
night cityscape visible through train window in background,
greenish sickly hue, judgmental crowd silhouettes
```

---

## SCENE-07: 眠気の波

```
{common style above}
SCENE: hero salaryman in center struggling to stay awake,
massive translucent Z-shaped pastel blue sleepy wave engulfing him from above,
hypnotic spiral pattern, dreamy hazy soft glow, other passengers also nodding off,
hero's eyelids drooping with red bloodshot eyes, head tilting back,
soft pink and blue dreamy color palette
```

---

## SCENE-08: ベビーカー突入

```
{common style above}
SCENE: young mother apologetically pushing large stroller into the packed car,
cute baby inside waving, diaper bag dangling,
hero salaryman trying to make space with strained smile, sweat,
crowd shuffling awkwardly, judgmental glances, polite tension,
warm orange morning sunlight streaming through train windows
```

---

## SCENE-09: 必殺技 東京メトロ呼吸法 (発動演出)

```
{common style above}
SCENE: hero salaryman floating cross-legged meditating in center,
glowing brilliant green and blue aura swirling outward, lotus petals spiraling,
zen serene closed-eye expression, slight smile, hair lifted by aura wind,
surrounding crowd frozen in awe, soft light radiating from his chest,
Tokyo Metro logo subtly visible in background, transcendent godly atmosphere,
particles of light, anime concentration burst lines from center
```

---

## SCENE-10: 品川到着 (GOOD END)

```
{common style above}
SCENE: hero salaryman triumphantly stepping out of train doors onto Shinagawa platform,
brilliant golden hour sunrise rays streaming from background,
relieved peaceful smile, neat suit, slight breeze, sparkle particles,
"品川 Shinagawa" station sign clearly visible above,
office buildings silhouette in distance behind morning glow,
hopeful uplifting atmosphere, lens flare, painterly background
```

---

## 💡 使い方

1. 各シーンを生成 → `assets/scene-01.png` 等にリネーム
2. `index.html` の `THREATS` 配列を `img:'assets/scene-XX.png'` に変更
3. ゲーム中央の `.threat-big img` がフル表示でドラマティックに
4. `char-XX` の主人公スプライトは小コーナー表示用 (HUDのストックアイコン) に転用
5. 群衆や脅威キャラもシーン内に含まれるので、単体 enemy/char は補助役に

## 🎨 一貫性のコツ

- 主人公の顔/髪型を統一したい時は CHAR-01 を image reference に
- 群衆の絵柄も統一したい時は最初の1枚を `--cref` で参照
- "LEAVE TOP 20% EMPTY" の指示でゲームのシャウト文字スペースを確保

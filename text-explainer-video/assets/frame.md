---
version: alpha
name: 墨線卡片直式短片（1080×1920）
description: >
  直式知識短片的固定長相。霧面中間調的單色底，一幕一色；每一幕上方一個亮黃色的重點大字，
  下方用米白色、粗墨線的卡片和小圖把那句話「演」出來；一隻穿橘色毛衣的手代替滑鼠去點、去指。
  沒有漸層、沒有陰影、沒有發光、沒有整個畫面的震動。
unit: 一格畫面，1080×1920，30fps
principle: 一幕一個重點大字 · 其他用畫面演 · 字不重複旁白

colors:
  # 底色：霧面中間調，一幕挑一個，每一到兩句旁白換一次。不用白底、不用黑底、不用高彩度。
  ground-board: "#1d4b44"   # 黑板綠（開場最常用）
  ground-shelf: "#3f6a80"   # 灰藍
  ground-plum: "#7d5c80"    # 霧紫
  ground-brick: "#ad604c"   # 磚紅
  ground-blue: "#4b699c"    # 藍
  ground-green: "#2f6b5e"   # 綠（結尾常用）
  ground-ochre: "#d3a24a"   # 赭黃（這一幕的大字改用墨線色）
  ground-floor: "rgba(0,0,0,0.18)"  # 畫面最下面那條比底色深一階的色帶，疊在底色上
  ink: "#12294a"            # 墨線：所有外框、卡片裡的字
  card: "#fff8e6"           # 卡片米白
  paper: "#ffffff"          # 卡片上的紙、輸入框
  accent: "#ffd75e"         # 亮黃：只給重點大字和「現在講到的那一個」
  text-on-ground: "#ffffff" # 底色上的小字
  red: "#d9573f"            # 警示、未完成、按鈕
  orange: "#c9722a"
  green: "#2f7d5b"          # 完成、通過
  green-stamp: "#3f9b74"    # 勾勾章
  muted: "#5a6b85"          # 卡片裡的次要字
  line-grey: "#b9c2cf"      # 代表「一行字」的灰條
  hand-sleeve: "#dd7a63"
  hand-sleeve-shade: "#c5644f"
  hand-cuff: "#eb8d74"
  hand-skin: "#f1c5a3"

borders:
  card: "9px solid ink"
  chip: "6px solid ink"
  inner: "7px solid ink"

typography:
  # 整支只用一個字型：Noto Sans TC（檔案在 assets/fonts/NotoSansTC-VF.ttf，要寫 @font-face）
  headline:   { fontFamily: "Noto Sans TC", weight: 900, size: "146–300px", lineHeight: 1.2, color: "accent", note: "同一時間只有一個，最多 6 個字一行、最多兩行，置中，不換行斷字" }
  headline-2: { fontFamily: "Noto Sans TC", weight: 900, size: "118–176px", lineHeight: 1.2, color: "text-on-ground", note: "兩行時第一行白、第二行黃" }
  card-title: { fontFamily: "Noto Sans TC", weight: 900, size: "64–96px", color: "ink" }
  card-text:  { fontFamily: "Noto Sans TC", weight: 800, size: "52–76px", color: "ink" }
  chip:       { fontFamily: "Noto Sans TC", weight: 900, size: "44–64px", color: "text-on-ground" }
  note:       { fontFamily: "Noto Sans TC", weight: 800, size: "46px", color: "text-on-ground" }
  minimum: "畫面上要讀的字不小於 44px"

spacing:
  frame: "1080×1920"
  headline-zone: "y 288–600"
  picture-zone: "y 620–1480，這一幕講完的時候，裡面的東西合起來要佔滿這一區高度的七成以上"
  text-limit: "要讀的字一律放在 y 288–1248。y 1248–1480 只放沒有字的圖（卡片下半、小圖、資料夾、人物）；再往下會被平台的說明文字蓋到"
  decoration-zone: "y 1480 以下只放地面色帶、伸進來的手臂"
  side: "內容左右各留 60px（卡片寬最多 960）"
  platform: "放 Facebook、Instagram。檢查安全區時只看 Reels：npx hyperframes check --safe-zone reels"
  card-size: "主要的那張卡寬 960、高 420 以上；卡片裡的小圖 150px 以上"
  radius-card: "30px"
  radius-chip: "20px"
  radius-pill: "64px"

components:
  card:
    backgroundColor: "{colors.card}"
    border: "9px solid {colors.ink}"
    rounded: "30px"
    shadow: "none"
    description: "所有示意圖的容器。一幕兩到三張，上下排，不並排三張。卡片要大，不要一張小卡配一大片空底色。"
  chip:
    backgroundColor: "red / orange / green 其中一個"
    border: "6px solid {colors.ink}"
    rounded: "20px"
    textColor: "#ffffff"
    description: "卡片角落的狀態標籤，例如「未讀 32」「還沒登記」「完成」。"
  stamp:
    type: "圓形勾勾或叉叉，SVG"
    stroke: "8px {colors.ink}"
    description: "一件事做完時蓋上去，用彈出的動作。"
  hand:
    type: "SVG，橘色毛衣的手，食指伸出"
    description: "代替滑鼠。從畫面下方伸進來，移到要點的東西上，往下壓一下。整支都用同一隻。"
  screen:
    backgroundColor: "#1a3256"
    border: "9px solid {colors.ink}"
    rounded: "44px"
    description: "代表手機、電腦或 AI 對話框的深色框，裡面放白色輸入框。"
  brand-end:
    description: "最後一幕：品牌名當大字，下面一句行動（例如「看更多理財小知識」），有商標就放在大字上方。"
---

# 墨線卡片直式短片

## 這個長相是什麼

一支給 Facebook、Instagram 滑到的人看的知識短片。觀眾多半沒開聲音、只看一兩秒決定要不要留下，所以每一幕只留一個大到不用找的重點字，其他都交給畫面去演。

## 該做的

- 每一幕：上方一個亮黃大字，下方一組墨線卡片或小圖把這句話演出來。
- 底色每一到兩句旁白換一次，用整頁往上推的方式換。
- 東西快進、穩穩停住。進場 0.2–0.3 秒，停住以後不晃、不飄；只有要讓位給下一樣東西時，整組平移一次。
- 數字、金額、日期用大字或卡片上的大數字呈現，要跟旁白一模一樣。
- 手只在「點」「選」「指」「拖」的時候出現。

## 不該做的

- 不把旁白整句放上畫面。旁白是用聽的。
- 不用白底、黑底、漸層、陰影、發光、玻璃質感。
- 不讓整個畫面震動、縮放、搖晃；不用回彈。
- 不用 emoji 當圖。小圖一律照墨線畫法畫成 SVG。
- 不要整支只有色塊和字。每一幕都要有一個「看得到發生什麼」的圖。
- 不要讓下半個畫面空著。圖區（y 620–1480）要用到七成以上。
- 不要三張卡片並排、不要條列清單、不要圓圈裡放圖示。

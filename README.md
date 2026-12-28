# 文字解說影片技能（text-explainer-video）

把一份旁白稿和做好的旁白，做成 15–60 秒的直式解說短片，放 Facebook、Instagram、官網用。裡面附兩支示範片的畫面，和兩支可以照抄的範例，AI 照著做，每一支的長相才會一致。

畫面是用 HyperFrames（網頁轉影片的免費工具）做的，所以要先裝好它。

## 1. 先裝好 HyperFrames

在 Codex 或 Claude 貼上：

```
檢查我的電腦有沒有 Node.js 22.19 以上、FFmpeg 和 Git，缺的幫我裝好。再跑 npx hyperframes skills update 裝好 HyperFrames 的 Skill，跑 npx hyperframes skills check 確認有裝好。最後跑 npx hyperframes browser ensure 和 npx hyperframes doctor，用中文告訴我結果。標示 optional 的項目都不用裝。
```

## 2. 安裝這個技能

在 Codex 或 Claude 貼上：

```
幫我安裝這個 Skill：https://github.com/YOYO700702ai/text-explainer-video-skill
用 Git 把它抓下來，把裡面的 text-explainer-video 整個資料夾，複製到 hyperframes 這個 Skill 所在的資料夾（跟它放在同一層；找到幾個地方就都放）。裝好用中文告訴我放在哪裡。
```

裝好後開一個新對話，技能才會被讀到。

Codex 也可以用內建的安裝工具：

```
$skill-installer
安裝這個技能：https://github.com/YOYO700702ai/text-explainer-video-skill/tree/main/text-explainer-video
```

想自己動手：把 `text-explainer-video` 整個資料夾複製到 `~/.codex/skills/`（Codex）或 `~/.claude/skills/`（Claude）。

## 3. 怎麼用

1. 在一個資料夾裡準備好 `旁白稿.txt`（一行一句）和「旁白」資料夾（做好的旁白檔，一句一個）。
2. 在這個資料夾開新對話，貼上：

   ```
   用 text-explainer-video 這個 Skill，照「旁白稿.txt」和「旁白」資料夾裡做好的旁白，做成文字解說影片。做好先開預覽給我看。
   ```

3. AI 做好會開預覽給你看，你說可以，它才輸出影片檔。

## 會不會花錢

這個技能和 HyperFrames 都免費。會花錢的只有用你自己的 API KEY 做旁白和配樂。

這個技能不會自己重做旁白，也不會自己做配樂；要用到你的 KEY 之前會先問（配樂一首大約 0.1 美金）。旁白太慢或太快，它會直接加速或放慢，不花錢。

## 裡面有什麼

| 位置 | 內容 |
|---|---|
| `text-explainer-video/` | 技能本體。要安裝的就是這一整個資料夾 |
| `text-explainer-video/assets/範例畫面/` | 兩支示範片的畫面 |
| `text-explainer-video/examples/` | 兩支照這個技能做好的範例：原始檔、成品畫面、成品影片 |

## 授權

可以免費使用、修改、分享，請標示出處 YOYO700702ai。用它做的影片可以自由使用，包括接案。

不可以把這個技能拿去賣，或拿去開收費的課。完整內容看 [LICENSE](LICENSE)。

內附的字型 Noto Sans TC 用它自己的授權（SIL Open Font License），條款在字型旁邊的 `OFL.txt`。

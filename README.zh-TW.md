# Satellite Arc

**看數千顆衛星繞著地球轉，再一路飛到太陽系。**

瀏覽器會一秒一秒算出每顆衛星的位置。切換畫面，還能看到行星，以及超過 8.6 萬顆真實的小行星和彗星。
免費，不必註冊。

### [▶ 打開地圖](https://satellite-arc.itsmigu.com/)

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/satellite-arc/issues)

[![地球周圍的衛星，外圈是高軌道衛星](docs/images/earth.jpg)](https://satellite-arc.itsmigu.com/)

## 四種看法

| 頁面 | 你會看到 |
|---|---|
| [地球](https://satellite-arc.itsmigu.com/) | 軌道上的衛星、發射場和即將發射的任務 |
| 太陽系 | 行星、小行星和彗星。打開地圖後，選右上角的 **Solar System** |
| [故事](https://satellite-arc.itsmigu.com/#story) | 往下捲動，看 Starlink 在 2026 年春天的一週裡做了什麼 |
| [儀表板](https://satellite-arc.itsmigu.com/#dashboard) | 用圖表看同一週的 Starlink 變軌 |

![行星軌道，彩色的點是小行星](docs/images/solar-system.jpg)

## 你可以做什麼

- **點一顆衛星**：看誰在營運、用途是什麼、何時發射，再讓鏡頭跟著它走。
- **篩選**：依用途、國家或衛星系統。
- **移動時間**：把時間軸前後拉 12 小時，或加速到 600 倍。
- **查發射任務**：看最近和即將發射的任務，並飛到發射場。
- **找出變軌**：看哪些衛星改變了軌道，比較前後差別。
- **拜訪行星或彗星**：點選後飛過去，讀它的介紹。

## 使用前請先知道

- **一開始不顯示 Starlink。** 地圖會載入約 18,500 顆衛星，但先顯示約 4,000 顆，方便閱讀。你可以在設定中打開 Starlink、太空碎片和其他類別。
- **位置是計算出來的。** 我們依公開的軌道資料推算，資料越舊，誤差越大。
- **大小和距離不是實際比例。** 行星和高軌道經過調整，才看得清楚。
- **主小行星帶只是取樣。** 已知的小行星非常多，這裡顯示其中 4 萬顆。

請不要用這個網站追蹤衛星或做安全相關的決定。

## 資料從哪裡來

| 資料 | 來源 |
|---|---|
| 衛星軌道 | Space-Track |
| 衛星的營運者和用途 | UCS Satellite Database |
| 發射任務和發射場 | Launch Library 2（The Space Devs） |
| 小行星和彗星 | NASA JPL Small-Body Database |
| 地球夜景 | NASA Black Marble |
| 行星圖片 | Solar System Scope（CC BY 4.0） |

## 怎麼做到的

- **每一格畫面只計算四分之一的衛星。** 衛星這麼多，完整的軌道公式（SGP4）算起來太慢。其他衛星先依上次的速度直線前進，輪到時再重新計算。見 [`GlobeScene.ts`](src/globe/GlobeScene.ts)。
- **高度刻意壓縮過。** 照真實比例，低軌衛星會貼在地球上，高軌衛星則遠在畫面外。我們用高度的平方根，讓兩者都放得進來。見 [`coordinates.ts`](src/globe/coordinates.ts)。
- **不合理的結果會被移除。** 太舊的軌道資料可能讓衛星一路飛出去，所以網站會剔除不可能的位置和速度。
- **太陽系在你的瀏覽器裡計算。** 載入軌道資料後，網站替每個小天體解克卜勒方程式，再把前後結果平滑地連起來。見 [`SolarSystemScene.ts`](src/solarsystem/SolarSystemScene.ts)。

## 在自己的電腦執行

你需要 [Node.js](https://nodejs.org) 22 以上版本。衛星、發射任務和小行星都來自 Supabase 資料庫，這部分沒有公開。**沒有自己的資料庫，地圖上就不會有衛星。** 如果只是想看看，請用[線上網站](https://satellite-arc.itsmigu.com/)。

```bash
git clone --depth 1 https://github.com/ianlkl11234s/satellite-arc.git
cd satellite-arc
npm ci
cp .env.example .env
npm run dev
```

把你的資料庫網址和公開金鑰填進 `.env`。

使用 React、TypeScript、Vite、Three.js 和 satellite.js 製作。軌道算法、資料表和效能做法，請看[技術文件](docs/TECHNICAL.md)。

## 授權

程式碼採用 [MIT 授權](LICENSE)，你可以自由使用和修改。

**MIT 授權不包含資料和行星圖片。** 各來源有自己的規定。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。

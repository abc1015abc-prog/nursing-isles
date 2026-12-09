---
title: 幸福群島
emoji: 🏝️
colorFrom: red
colorTo: yellow
sdk: static
app_file: index.html
pinned: false
short_description: 成大醫院護理部 3D 互動簡介，含語音導覽與島主問答
---

# 🏝️ 幸福群島 Isles of Wellbeing

成大醫院護理部的 3D 互動簡介：16 座主題島＋醫院周邊生活圈。

- 3D 場景：three.js
- 語音導覽：瀏覽器語音合成（Web Speech API），導覽時自動朗讀每座島
- 島主問答：可打字或語音提問（Web Speech API 語音辨識），從群島內容找出最相關的資料並朗讀回答
- 效能監測與畫質自動調整、小夜／大夜光暈特效（見下方「引用的 Skill」）

## 引用的 Skill

| Skill | Repo | 這次做了什麼 |
|---|---|---|
| `threejs-performance` | <https://github.com/CloudAI-X/threejs-skills> | 先用 `renderer.info` 量測（原本每幀約 2,600 次繪製，其中 93% 是陰影繪製），再依「合併靜態幾何」「重複物件用 InstancedMesh」「限制 pixelRatio」「陰影成本」等做法優化：約 170 位島上護理師改為每種造型一個 InstancedMesh；每座島／橋／船只有顏色不同的零件併成一個頂點色 mesh；依顯示卡自動選畫質（高／中／省電／低／最低，Intel 內建顯示卡預設「中」），FPS 連續 5 秒低於 30 時先關光暈、再逐級降低像素比與陰影；左下角 FPS 面板（工具列「FPS」開關），顯示 FPS、每幀繪製次數、三角形數與目前畫質。 |
| `threejs-postprocessing` | <https://github.com/CloudAI-X/threejs-skills> | 小夜、大夜以 `EffectComposer` → `RenderPass` → `UnrealBloomPass` → 輸出 `ShaderPass` 加上光暈，只讓燈塔、窗戶、路燈、燈籠發光（HDR 緩衝＋門檻 1.05，白色看板與受光牆面不會發光），白班不開；後製檔案從 `three@0.128.0/examples/js` 載入，與 three.js 版本一致。工具列「特效」開關（記住選擇）；效能不足時自動關閉。 |

> 兩個 Skill 以 three.js r186 的 ES module 寫法為主，本專案是 r128 以 `<script>` 全域載入，所以改用 `THREE.EffectComposer` 等全域類別；r128 沒有 `OutputPass`，改以自訂輸出 pass 處理 HDR 縮回與透明背景（CSS 天空）。

### 實測（Intel UHD 內建顯示卡、1920×1080、Chrome）

一般使用（自轉、名牌開啟），交替各跑 3 次：

| 版本 | 每幀繪製次數 | 白班 FPS | 大夜 FPS |
|---|---|---|---|
| 原版 | 約 2,616 | 約 24–26 | 約 18–26 |
| 本版「中」（Intel 預設，大夜含光暈） | 約 693 | 約 26–30 | 約 32 |

關閉動態效果（系統「減少動態效果」，鏡頭不動）時差距較大：原版約 20、本版「中」約 33、「省電」約 54。
一般使用時差距較小，是因為畫面上的 CSS 效果（上下緣模糊、名牌每幀重新定位）每幀還要多花約 15%，這部分這次沒有更動。
數字會隨電腦當下負載浮動，僅供比較。

測試用網址參數：`?q=0`～`?q=4` 固定畫質（高／中／省電／低／最低），不做自動調整。

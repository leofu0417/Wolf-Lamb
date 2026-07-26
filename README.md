# 🐺 狼與羊：草原潛行者 (Wolf & Sheep: Shadows of the Meadow)

一款使用 **HTML5 Canvas** 與 **Vanilla JavaScript** 開發的高品質 2D 潛行戰術動作遊戲。無需安裝任何套件，下載後直接雙擊 `index.html` 即可在瀏覽器中暢玩！

---

## 🎮 遊戲玩法與特色

### 🌟 核心玩法
你扮演一隻勇敢的**小綿羊**，必須在農莊與森林中避開巡邏野狼的視線與聽覺追捕。解救被困在籠子裡的小羊，尋找大門鑰匙，並引導小羊隊伍安全逃脫！

### 🛡️ 潛行機制 (Stealth Mechanics)
1. **野狼視線錐 (Field of View - FOV)**
   - **綠色視線 ( Calm )**：野狼處於正常巡邏模式。
   - **黃色視線 ( Suspicious )**：野狼聽到聲音或短暫看到異狀，前往懷疑地點調查。
   - **紅色視線 ( Alert / Chase )**：野狼發現小羊，啟動高速追捕模式！
2. **聲音擴散系統 (Noise Mechanics)**
   - **潛行 (Crouch/Sneak)**：無聲移動，不會引起野狼注意。
   - **步行 (Walk)**：產生微小腳步波紋。
   - **衝刺 (Sprint)**：高速移動但消耗體力，且會產生巨大聲音圈，吸引附近野狼關注！
3. **環境隱蔽 (Grass Hiding)**
   - 躲入高草叢 (Bushes) 中可進入完全隱蔽狀態，野狼的視野掃過草叢時無法發現你。
4. **誘餌投擲 (Decoy Throwing)**
   - 按下 `Q` 鍵可在前方投擲骨頭/肉塊，發出聲響引誘野狼離開巡邏路線。

---

## 🕹️ 遊戲操作指令 (Controls)

| 操作 / 按鍵 | 電腦鍵盤 (Keyboard) | 行動裝置 (Mobile Touch) | 效果說明 |
| :--- | :--- | :--- | :--- |
| **移動** | `W` `A` `S` `D` / `↑` `↓` `←` `→` | 螢幕左下角虛擬搖桿 | 控制小羊八方向移動 |
| **潛行** | `Shift` (按住) | 右下角 `🐾` 按鈕 (切換) | 減速移動，完全靜音 |
| **衝刺** | `Space` (空白鍵) | 右下角 `⚡` 按鈕 (按住) | 加速移動，消耗體力並發出聲響 |
| **丟誘餌** | `Q` 鍵 | 右下角 `🍖` 按鈕 | 向前投擲誘餌吸引野狼 |
| **暫停** | `Esc` / `P` | 右上角 `⏸️` 按鈕 | 開啟暫停選單 |

---

## 🗺️ 關卡設計 (Levels)

1. **Level 1: 初出茅廬 (Meadow Border)** - 基礎教學關，熟悉視線避開與草叢隱蔽。
2. **Level 2: 草堆巡警 (Hay Bales Maze)** - 迷宮地形，多隻野狼交錯巡邏。
3. **Level 3: 深夜農莊 (Midnight Farm)** - 視野限制與聲音響度考驗。
4. **Level 4: 重石嚴防 (Guarded Fortress)** - 狹窄通道與關卡鑰匙連環解鎖。
5. **Level 5: 狼王巢穴 (The Alpha Den)** - 狼王高速巡邏與極限救援任務！

---

## 🛠️ 技術架構 (Tech Stack)

- **前端邏輯**: Vanilla JavaScript (ES6+)
- **繪圖渲染**: HTML5 Canvas 2D Context (60 FPS 順暢動畫)
- **視覺風格**: Dark Mode + Modern Glassmorphism 介面設計
- **音效合成**: Web Audio API (無須外載 MP3 音效檔，程式即時合成 8-bit 音效)
- **響應式支援**: 自適應視窗大小，支援 Touch Event 觸控體驗

---

## 🚀 部署與開源

GitHub Repository: [https://github.com/leofu0417/Wolf-Lamb](https://github.com/leofu0417/Wolf-Lamb)

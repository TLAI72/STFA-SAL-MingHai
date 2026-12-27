# Demo v1 UI 設計方案二：分層式 2.5D 互動船隻場景

> 狀態：已選定作為 Demo v1 的主要 Gameplay UI 呈現方向；視覺方向已獲確認。底層技術方案及實際素材規格仍待引擎測試。
>
> 更新日期：2026-12-28

## 1. 設計定位

Demo v1 採用 **UI方案二：Illustrated Interactive Boat Hub（手繪互動式船隻主介面）** 作為主要生存玩法畫面。

船隻本身就是玩家的生活空間及主要互動介面。玩家透過場景中的互動位置進行觀察、資源管理、修理、探索及與 Spark 互動，而不是必須依靠自由行走或第一身鏡頭才能完成操作。

本方案保留《溟海異聞：漂泊人生》的海上漂泊氛圍，並以可見的船體、海洋、天空及 Spark 建立玩家對生活空間的認知。

## 2. 已確認的構圖方向

- **Camera / Composition：** 較低的甲板視角（low deck-level view），從船尾附近望向船頭。
- **Boat Scale：** 船體在畫面中稍微縮小，讓海洋與天空保留足夠可見面積。
- **Spatial Readability：** 保留船尾至船頭的縱深，讓玩家理解船上空間及主要物件的位置。
- **Spark Placement：** Spark 作為場景中的角色，位於船上右側區域；不是單純以角色頭像取代場景角色。
- **Interactive Environment：** 互動位置應融入船體及物件所在位置，避免所有功能只以獨立按鈕呈現。

此構圖是目前認可的視覺方向及概念基準，並非最終像素尺寸、UI排版或已完成的遊戲畫面。

## 3. Layered 2.5D Environment（分層式 2.5D 環境）

背景不應只是一張不可拆分的完整圖片。場景應盡可能由多個獨立素材圖層組成，使物件、角色及環境可以分別移動、動畫、互動及接受光影效果。

### 3.1 Proposed layer breakdown

| Layer | Content | Purpose |
|---|---|---|
| 1. Sky & Atmosphere | 天空、雲層、星空及遠方大氣效果 | 時段、天氣及環境氛圍 |
| 2. Distant Ocean | 遠方海面、海平線及遠景 | 建立海洋深度 |
| 3. Near Ocean | 近處海浪、漂流物、水花 | 前後景層次及海面互動 |
| 4. Boat Structure | 甲板、船頭、船尾、左右船沿及船體木板 | 主要空間結構 |
| 5. Interactive Objects | 儲物袋、工具、繩索、物資及可互動設施 | 點擊互動、物件狀態及資源管理 |
| 6. Characters | Spark 及其他需要出現在場景中的角色 | 角色動畫、位置及互動 |
| 7. Foreground Details | 靠近鏡頭的物件、前景遮擋及額外效果 | 增加景深與臨場感 |
| 8. UI Overlay | 生存狀態、互動提示、導航及操作介面 | 遊戲資訊及操作 |

實際製作時可按效能及美術需求合併部分圖層；上述分類是素材管理及渲染設計方向，不代表必須建立八個獨立渲染通道。

### 3.2 Asset Separation（素材獨立化）

- 船體各部分應按需要拆分，避免船隻只能作為一張整體背景。
- 重要互動物件應使用獨立素材，以便顯示不同狀態或動畫。
- Spark 應有獨立角色素材及動畫狀態。
- 天空、海洋及前景應分開，以支援視差及環境變化。
- 素材需保留透明背景或使用引擎適合的透明素材格式。

## 4. Depth and Motion（深度與動態）

### Parallax Movement（視差移動）

不同深度的圖層可採用不同移動幅度，營造 2.5D 空間感。例如：

- 遠方天空移動幅度最小。
- 遠方海面及海平線以較慢速度移動。
- 近處海浪及漂流物有較明顯的移動。
- 船體作為主要空間錨點，保持穩定或只作輕微搖晃。
- Spark 及鬆散物件可按船隻搖晃作細微反應。

視差效果應保持克制，避免影響玩家辨認互動位置或造成暈眩。

### Animation

可逐步加入海浪循環、漂流物移動、Spark 待機動作、頭部轉動，以及船隻輕微搖晃等效果。

## 5. Lighting and Shadow（光照與陰影）

獨立圖層應支援不同程度的光照與陰影處理，使場景能隨時間及天氣改變，而不必為每一種情況重新繪製整張背景。

### 5.1 Lighting mechanisms

- **Global Lighting（全局光照）：** 以整體色調、亮度或覆蓋層反映時間及天氣。
- **Local Lighting（局部光源）：** 個別光源，例如燈籠，以及 Spark 的特殊光芒。
- **Dynamic / Layered Shadows（動態／分層陰影）：** 角色及物件的陰影可按光源方向、時間或場景狀態改變。

### 5.2 Target environmental states

| Environment | Visual treatment |
|---|---|
| Daylight | 較明亮的自然光、較柔和的陰影 |
| Sunset | 暖橙色光線、較長陰影及海面反光 |
| Night | 深藍色環境光、月光及局部光源 |
| Storm / Overcast | 降低整體亮度與飽和度，配合雲層、雨及能見度變化 |

Demo 初期不要求完整物理準確的即時光照。可先使用色調覆蓋、半透明光影素材、陰影 Sprite 及簡單混合模式達成視覺效果。

## 6. Demo v1 Implementation Priorities（實作優先次序）

| Priority | Feature | Initial scope |
|---|---|---|
| P0 | Layer separation | 分離船體、海洋、天空、Spark 及重要互動物件 |
| P0 | Interactive hotspots | 支援四個主要玩法互動位置 |
| P1 | Basic animation | 海浪、Spark 基本待機、漂流物 |
| P1 | Time-of-day lighting | 至少支援日間、黃昏及夜間的視覺差異 |
| P2 | Basic shadows | 以簡單陰影素材或引擎效果呈現方向性光影 |
| P2 | Weather effects | 雲層、降雨及風暴色調效果 |
| P3 | Advanced parallax | 更細緻的多層深度移動及環境反應 |

建議先完成一個可運作的場景切片（vertical slice）：以黃昏作為初始場景，具備分層背景、Spark、四個互動位置、基本海浪動畫及簡單光照。完成後再擴展其他時段及天氣。

## 7. Engine Feasibility Check（引擎可行性驗證）

正式製作前，需要在 LetsGal Engine 中確認以下能力及限制：

1. Sprite layering / Z-order（圖層排序）。
2. Transparent PNG 或其他透明素材支援。
3. Parallax movement（視差移動）。
4. Sprite animation（Sprite 動畫）。
5. Tinting、blend modes 及 lighting（色調、混合模式與光照）。
6. Dynamic shadows 或可行的 2D 陰影替代方案。
7. 場景互動熱點及點擊區域。
8. AI Agent 經 MCP 建立、匯入、排列及修改素材的實際工作流程。

以上能力尚未全部驗證。若引擎不支援完整即時光照或動態陰影，Demo v1 可先採用預渲染陰影及 2D overlay 作替代。

## 8. Design Boundaries

- 本文件記錄的是 Demo v1 的 UI／視覺呈現方向，不取代正式劇本、玩法規則或角色設定。
- UI方案一（2D First-person Hybrid Exploration）仍保留為另一個已討論的設計方案；本次決定是 Demo v1 優先採用 UI方案二。
- 2.5D 是視覺及空間分層方向，不代表已決定使用完整 3D 場景。
- 圖層拆分、光照方式、動畫及引擎工作流程仍需透過實際 Prototype 驗證。
- 本文件不宣稱任何尚未測試的功能已在 LetsGal Engine 中實現。

# taiwan-fermented-foods-gut-health

> 台灣發酵食品腸道健康資料庫：益生菌菌株、傳統發酵食品與腸道菌相研究

台灣擁有豐富的發酵食品文化（味噌、泡菜、臭豆腐、豆腐乳、醋、米酒），但並非所有發酵食品都含有活性益生菌。本資料庫嚴格區分「含活性益生菌的發酵食品」與「已殺菌的發酵食品」，避免混淆。

> **核心警示**：發酵食品 ≠ 益生菌。許多發酵食品（如醋、味噌罐頭、台式泡菜）經高溫處理，活菌已死亡。效果宣稱必須基於特定菌株的 RCT 研究。

| 檔案 | 說明 |
|------|------|
| [`data/probiotic-strains-evidence.json`](data/probiotic-strains-evidence.json) | 有 RCT 支持的益生菌菌株與效果 |
| [`data/taiwan-fermented-foods.json`](data/taiwan-fermented-foods.json) | 台灣傳統發酵食品的活菌含量與加工狀態 |
| [`data/gut-microbiome-taiwan.json`](data/gut-microbiome-taiwan.json) | 台灣人腸道菌相特徵研究 |
| [`data/prebiotic-foods-taiwan.json`](data/prebiotic-foods-taiwan.json) | 益生元食物（滋養有益菌的纖維）台灣食物來源 |

## 發酵食品分類框架

### 含活性益生菌（Live & Active Cultures）

| 食品 | 主要菌種 | 活菌條件 |
|------|---------|---------|
| 新鮮優格（未加熱）| L. bulgaricus, S. thermophilus | 需冷藏、近效期 |
| 韓式泡菜（未加熱）| L. plantarum, L. brevis | 需未加熱處理 |
| 活性乳酸菌飲料 | L. casei Shirota 等 | 需冷藏鏈維持 |
| 味噌（傳統未加熱）| 麴菌、乳酸菌 | 加熱烹調後活菌死亡 |

### 不含活性益生菌（已殺菌或無益生菌）

| 食品 | 原因 |
|------|------|
| 市售醋（加熱殺菌）| 製程高溫殺菌 |
| 罐裝味噌湯 | 滅菌包裝 |
| 蒸餾酒（高粱、米酒）| 酒精濃度殺菌 |
| 台式泡菜（炒過）| 加熱處理 |
| 臭豆腐（油炸）| 高溫油炸殺菌 |

## 益生菌效果（有 RCT 支持的功能）

| 功能 | 證據強度 | 代表菌株 |
|------|---------|---------|
| 急性感染性腹瀉縮短病程 | 強（A） | L. rhamnosus GG (LGG) |
| 抗生素相關腹瀉預防 | 強（A） | LGG, S. boulardii |
| 腸躁症（IBS）症狀改善 | 中等（B） | B. infantis 35624 |
| 特異性皮膚炎（嬰兒）預防 | 中等（B） | L. rhamnosus GG |
| 體重管理輔助 | 初步（C） | L. gasseri BNR17 |
| 一般免疫力提升 | 初步（C） | 多菌株 |

## 重要提醒

1. **菌株特異性**：益生菌效果是菌株特異性的，不同菌株效果不可互換
2. **劑量**：一般建議 ≥ 10⁸–10¹⁰ CFU/天（不同功能需求不同）
3. **活性保持**：益生菌需冷鏈運輸保存，高溫破壞活菌
4. **個體差異**：腸道菌相個人差異大，同一益生菌產品效果因人而異

## 資料來源

- **腸道菌相 Meta-analysis**：Zmora N et al. (2019) Cell. **PMID: 31454607**
- **LGG 系統性回顧**：Szajewska H & Mrukowicz J (2001) J Pediatr. **PMID: 11343192**
- **益生菌 ADA 立場**：Hill C et al. (2014) Nat Rev Gastroenterol. **PMID: 24912386**（益生菌定義共識）
- **IBS 研究**：Ford AC et al. (2014) Am J Gastroenterol. **PMID: 24614484**
- **台灣腸道菌研究**：Chen MF et al. (2021) Gut Microbes. PMID: 33823751

## 相關工具（Interactive Tools）

本資料庫的台灣發酵食品與腸道菌相科學，已整合至 [MetaboLab](https://metabolab.tw) 的互動工具中：

- 🥗 **[211 餐盤計算機](https://metabolab.tw/calculators/211-meal-plan)**：將台灣傳統發酵食品（豆腐乳、味噌、泡菜、天貝）整合進日常飲食框架，作為蛋白質和益生菌的雙重來源。
- 💪 **[蛋白質需求計算機](https://metabolab.tw/calculators/protein-needs)**：評估以發酵豆製品（豆腐、天貝、納豆）為主要蛋白質來源時，是否能達到每日蛋白質目標。
- 💧 **[每日飲水量計算機](https://metabolab.tw/calculators/water-intake)**：腸道健康與充足水分密切相關——益生元纖維在結腸發酵過程需要足夠水分協助腸道蠕動，減少便秘風險。

## License

MIT © taiwan-fermented-foods-gut-health contributors

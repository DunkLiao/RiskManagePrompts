# 銀行風險管理部門工作常用提示詞完整指南 - 旗艦版

## 📋 專案概述

本專案是一個基於生成式 AI 的銀行風險管理智能手冊，提供 **85 組**精心設計的提示詞（Prompt），包含 5 個核心框架與 80 個實務應用案例，涵蓋信用風險、市場風險、作業風險和綜合風險四大領域。旨在協助風控部門透過 AI 優化從風險識別、計量、監測到控制的全流程。

### 核心價值

- **範式轉移**：從傳統判別式 AI 轉向生成式 AI 的質化與量化並重
- **提示工程**：將複雜金融邏輯與監管規則轉化為機器可理解的語言
- **框架驅動**：整合 CO-STAR、RACE、CREATE 等業界標準框架
- **實務導向**：每組提示詞都對應具體應用場景與預期輸出
- **合規考量**：符合 Basel III、IFRS 9、FRTB 等國際監管標準

---

## 🏗️ 專案架構

```
RiskManagePrompts/
│
├── index.html          # 單頁應用主檔案（包含完整業務邏輯）
└── README.md           # 專案說明文件（本檔案）
```

### 架構特色

- **零依賴部署**：純前端實現，無需後端服務器
- **CDN 加速**：Tailwind CSS 與 Google Fonts 採用 CDN 加載
- **離線可用**：下載後可完全離線使用

---

## 🛠️ 技術棧

### 前端框架與工具

| 技術                   | 版本         | 用途                     |
| ---------------------- | ------------ | ------------------------ |
| **HTML5**              | -            | 語義化結構與可訪問性     |
| **Tailwind CSS**       | 3.x (CDN)    | 響應式設計與快速樣式開發 |
| **Vanilla JavaScript** | ES6+         | 互動邏輯與狀態管理       |
| **Google Fonts**       | Noto Sans TC | 中文字體優化             |

:root {
--brand-red: #9a0036; /_ 臺灣銀行主色 _/
--brand-pink: #eebac0; /_ 輔助柔和色 _/
--brand-fuchsia: #941c61; /_ 強調色 _/
--accent-gold: #d4af37; /_ 行動按鈕色 _/
--bg-gray: #f5f5f5; /_ 背景灰 _/
--text-dark: #333333; /_ 主文字色 _/
}

#### 品牌色彩規範

```css
--brand-red: #9a0036 /* 臺灣銀行主色 */ --brand-pink: #eebac0 /* 輔助柔和色 */
  --brand-fuchsia: #941c61 /* 強調色 */ --accent-gold: #d4af37 /* 行動按鈕色 */
  --bg-gray: #f5f5f5 /* 背景灰 */ --text-dark: #333333 /* 主文字色 */;
```

#### 視覺特性

- **卡片系統**：懸停互動效果（陰影 + 邊框變色）
- **標籤系統**：場景標記（badge）與分類標籤
- **提示區塊**：左側紅色強調線 + 等寬字體
- **響應式設計**：支援桌面（lg）、平板（md）、手機（sm）

---

## 🎯 功能模組

### 1. 導航系統9）

- **黏性定位**：滾動時保持可見（`position: sticky`）

#### 分類標籤切換

```javascript
switchTab(categoryId); // 切換五大類別
```

支援的類別：

- **提示詞框架**（Frameworks）- 5 個核心框架
- **信用風險**（Credit）- 20 組提示詞
- **市場風險**（Market）- 20 組提示詞
- **作業風險**（Operational）- 20 組提示詞
- **綜合風險**（Comprehensive）- 20 組提示詞

- 信用風險（Credit）
- 市場風險（Market）
- 作業風險（Operational）
- 綜合風險（Comprehensive）
  或 F1）+ 功能描述

2. **場景標籤**：應用情境標記（如「貸前初審」、「全維度結構化應用」）
3. **提示詞內容**：完整的 AI 指令文本（框架類別包含詳細說明與範例）
4. **元數據區塊**：
   - 預期輸出格式
   - 核心應用/合規要點（框架類別顯示「核心價值」）
5. **複製按鈕**：一鍵複製功能（自動去除 HTML 標籤）
6. **編號與標題**：風險編碼（如 1.1）+ 功能描述
7. **場景標籤**：應用情境標記
8. **提示詞內容**：完整的 AI 指令文本
9. **元數據區塊**：
   - 預期輸出格式
   - 核心應用/合規要點
10. **複製按鈕**：一鍵複製功能

#### 數據結構

```javascript
{
    id: "1.1",                    // 唯一識別碼
    title: "企業授信：快速風險掃描",  // 功能標題
    scene: "貸前初審",              // 應用場景
    content: "你是商業銀行...",     // 提示詞內容
    output: "掃描報告+追問清單",     // 預期輸出
    notes: "要求可解釋性與分級管理"  // 技術備註
}
```

### 3. 互動功能

#### 複製功能

```javascript
fuconst textArea = document.createElement("textarea");
  // 去除 HTML 標籤與特殊符號
  const plainText = text.replace(/<b>/g, '').replace(/<\/b>/g, '')
                        .replace(/『/g, '"').replace(/』/g, '"');
  textArea.value = plainText;
  // 執行複製命令
  document.execCommand('copy');
  // 顯示成功提示
  showToast();
}
```

（CSS transition）

- 優雅的陰影效果

---

## 📊 內容組織

### 提示詞框架模組（5 組）

- **CO-STAR 框架**：新加坡政府推薦的六維度結構化框架
- **RACE 框架**：適合行銷與數據分析的角色-行動框架
- **CREATE 框架**：強調創意與詳細控制的內容創作框架
- **RTF 與 CTF 框架**：快速指令模式
- **微軟 Copilot 四標準**：官方合規標準框架

#### 傳統領域

- VaR/ES 超限歸因分析
- PnL 風險因子拆解
- 利率風險曲線變動分析
- FX 跳空避險檢視
- 衍生品 XVA 不確定性評估

#### 新興應用

- 宏觀情境生成與壓力測試
- 情緒預警與波動率預測
- FRTB 法規助手（RAG 應用）
- 算法交易風控模塊
- 相關性崩潰二階風險分析

### 作業風險模組（20 組）

#### 傳統領域

- RCSA 風險控制自我評估
- KRI 關鍵風險指標設計
- BIA 業務影響評估
- 供應商風險評分卡

#### 新興應用https://github.com/DunkLiao/RiskManagePrompts.git

cd RiskManagePrompts

````

2. **開啟檔案**

**方法一：直接開啟**
- 雙擊 [`index.html`](index.html) 即可在瀏覽器中查看

**方法二：使用 Live Server（推薦）**
- 安裝 VS Code 擴充套件 "Live Server"
- 右鍵點擊 [`index.html`](index.html) → "Open with Live Server"
- 享受熱重載功能

**GitHub Pages（推薦）**

```bash
# 方法一：使用 gh-pages 分支
git checkout -b gh-pages
git push origin gh-pages

# 方法二：使用 GitHub Actions
# 在 Repository Settings > Pages 中啟用
# 選擇 Source: GitHub Actions
````

**Vercel 部署**

```bash
# 安裝 Vercel CLI
npm i -g vercel

# 部署
vercel

# 生產環境
vercel --prod
```

**Netlify 部署**

- 拖放 [`index.html`](index.html) 至 [netlify.com/drop](https://app.netlify.com/drop)
- 或連結 Git 倉庫自動部署

**AWS S3 + CloudFront**

````bash
# 同步至 S3
aws s3 sync . s3://your-bucket-name \
**當前配置**：
- Tailwind CSS：使用官方 CDN（`cdn.tailwindcss.com`）
- Google Fonts：使用 CDN 加載 Noto Sans TC

**進階優化**：
```html
<!-- 本地化字體檔案 -->
<link rel="preload" href="/fonts/NotoSansTC-Regular.woff2" as="font" crossorigin>

<!-- 內聯關鍵 CSS -->
<style>/* Critical CSS */</style>

<!-- 延遲加載 Tailwind -->
<script src="https://cdn.tailwindcss.com" defer></script>
````

# 配置 CloudFront 分發

aws cloudfront create-invalidation \
 --distribution-id YOUR_DIST_ID \
 --paths "/\*"

## 新興應用

- 財報智慧映射與標準化
- 新聞事件早期預警
- XAI 可解釋性信貸分級推論
- KYC 複雜股權與 UBO 識別
- 3 秒自動消失
- 淡入淡出動畫

---

## 📊 內容組織

### 信用風險模組（20 組）

的 `promptsData` 物件中新增：

````javascript
// 新增信用風險提示詞
promptsData.credit.push({
  id: "1.21",
  title: "新增提示詞標題",
  scene: "應用場景",
  content: "你是專業角色。請執行特定任務...",
  output: "預期輸出格式",
  notes: "核心應用與合規要點"
});

// 新增框架
promptsData.frameworks.push({
  [`index.html`](index.html) 的 `<style>` 區塊中調整 CSS 變數：

```css
:root {
  --brand-red: #YOUR_PRIMARY_COLOR;
  --accent-gold: #YOUR_ACCENT_COLOR;
  --bg-gray: #YOUR_BACKGROUND_COLOR;
}
````

**色彩選擇建議**：

- 主色應具備足夠對比度（WCAG AA 標準）
- 輔助色應與主色形成和諧配色
- 測試工具：[WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- **傳統領域**：RCSA、KRI 設計、BIA 評估
- **新興應用**：AML 敘事、資安事件分級、紅隊演練

### 綜合風險模組（20 組）

- **跨域整合**：風險地圖、連鎖效應分析
- **戰略層級**：ICAAP、董事會報告、氣候風險

---

## 🚀 部署流程

### 本地開發

1. **克隆專案**

   ```bash
   git clone <repository-url>
   cd RiskManagePrompts
   ```

2. **開啟檔案**
   - 直接用瀏覽器開啟 [index.html](index.html)
   - 或使用 Live Server（VS Code 擴充套件）

### 生產部署

#### 靜態網站託管

**步驟一**：在 `promptsData` 新增類別

```javascript
promptsData.liquidity = [
  {
    id: "5.1",
    title: "流動性風險提示詞",
    scene: "場景描述",
    content: "提示詞內容",
    output: "輸出格式",
    notes: "備註",
  },
];
```

Tailwind 斷點系統

| 斷點 | 最小寬度 | 目標設備   | 佈局策略           |
| ---- | -------- | ---------- | ------------------ |
| `sm` | 640px    | 手機橫向   | 單列堆疊           |
| `md` | 768px    | 平板       | 優化觸控，保留功能 |
| `lg` | 1024px   | 桌面       | 雙列網格，完整體驗 |
| `xl` | 1280px   | 大螢幕桌面 | 最大寬度限制       |

### 適配策略

**手機端（< 640px）**

- 單列卡片堆疊
- 簡化導航按鈕
- 增大觸控目標（最小 44x44px）

**平板端（640px - 1024px）**

- 保留所有核心功能
- 優化按鈕間距
- 觸控友好設計
- 建立品牌認同

2. **互動色**：金色按鈕（#D4AF37）- 強調行動召喚
3. **層次感**：卡片陰影 + 懸停效果 - 提升互動體驗
4. **留白控制**：適當的內距與間距 - 提升可讀性

### 使用者體驗

**微互動設計**

- **平滑滾動**：`scroll-behavior: smooth` - 切換類別時平滑跳轉
- **即時反饋**：Toast 通知 - 複製成功即時提示
- **懸停效果**：按鈕與卡片懸停變化 - 提供視覺回饋
- **視覺引導**：左側紅線標記 - 突出重要內容

**性能優化**

- CSS Transitions 取代 JavaScript 動畫
- 避免重排（Reflow）操作
- 使用 `transform` 實現動畫效果

---

##**重要提示**：

> 本手冊基於多份風控文獻整合與業界最佳實踐編撰，僅供參考學習，不構成法律、會計或專業建議。
>
> 實際應用時需結合：
>
> - 機構內部政策與風險偏好
> - 當地監管要求與合規標準
> - 具體業務情境與數據特性
>
> AI 生成內容可能存在幻覺（Hallucination）或偏差，使用者應：
>
> - 進行人工覆核與驗證
> - 建立多層審核機制1 (2026-01-19)

**新增功能**

- ✅ 新增「提示詞框架」類別（5 個核心框架）
- ✅ 擴充至 85 組提示詞（原 80 組 + 5 個框架）
- ✅ 增強複製功能（自動過濾 HTML 標籤）
- ✅ 優化框架類別顯示（區分核心價值與應用場景）

**改進項目**

- 🔧 更新導航系統支援 5 個類別
- 🔧 優化平滑滾動偏移量（避免被導航列遮擋）
- 🔧 改進 Toast 通知樣式與動畫

### Version 1.0 (2026-01-18)

**初始發布**

- ✅ 包含 80 組提示詞
- ✅ 四大風險類別完整覆蓋
- ✅ 響應式設計實現
- ✅ 複製功能實現
- ✅ 品牌色彩系統建立

---

## 🤝 貢獻指南

### 如何貢獻

歡迎提交問題報告、功能建議或改進提案：

1. **Fork 專案**
2. **創建功能分支**（`git checkout -b feature/AmazingFeature`）
3. **提交變更**（`git commit -m 'Add some AmazingFeature'`）
4. **推送分支**（`git push origin feature/AmazingFeature`）
5. **開啟 Pull Request**

### 貢獻方向

- **提示詞優化**：改進現有提示詞的精準度
- **新增案例**：補充特定產業或情境的提示詞
- **框架擴充**：引入新的提示工程框架
- **UI/UX 改進**：提升使用者體驗
- **無障礙優化**：增強可訪問性支援
- **多語言支援**：擴展至其他語言版本

---

## 📞 聯絡方式

- **專案維護者**：Bank Of Taiwan Risk Management Team
- **問題回報**：透過 [GitHub Issues](https://github.com/DunkLiao/RiskManagePrompts/issues)
- **功能建議**：透過 [GitHub Discussions](https://github.com/DunkLiao/RiskManagePrompts/discussions)

---

## 🌟 致謝

感謝所有為生成式 AI 在風險管理領域應用做出貢獻的研究者與實務工作者。

**特別感謝**：

- Basel Committee on Banking Supervision
- IFRS Foundation
- 新加坡政府科技局（GovTech）
- OpenAI、Anthropic 等 AI 研究機構

---

**Built with ❤️ for Risk Management Professionals**

\*讓 AI 成為風險管理者的得力助手，而非替代者。

### 最佳實踐

#### 提示詞使用技巧

**情境化調整**

```
原始提示詞：「你是商業銀行信用風險分析師...」

客製化版本：
「你是 [您的銀行名稱] 信用風險分析師，
專注於 [特定產業]。請根據我提供的...」
```

**數據準備**

- 確保提供的數據格式與提示詞要求一致
- 敏感資訊需脫敏處理（如客戶名稱、帳號）
- 結構化數據可轉為 JSON 或表格格式

**迭代優化**

1. 使用基礎提示詞獲得初步結果
2. 根據輸出品質調整指令細節
3. 增加約束條件或範例以提升精準度

#### 框架選擇建議

| 框架    | 適用場景                 | 優勢               |
| ------- | ------------------------ | ------------------ |
| CO-STAR | 複雜、背景密集的審查任務 | 全維度結構化       |
| RACE    | 數據分析、行銷任務       | 行動導向、清晰執行 |
| CREATE  | 創意內容、教材編撰       | 高細膩度控制       |
| RTF/CTF | 快速查詢、日常任務       | 精簡高效           |
| Copilot | 微軟生態系統內使用       | 官方標準、合規性強 |

---

## 🔒 安全與合規

### 數據保護

**本地處理**

- 所有數據處理在瀏覽器本地執行
- 無後端服務器，無數據上傳
- 複製功能僅操作剪貼簿，不存儲數據

**使用 AI 工具時的注意事項**

1. **脫敏處理**：移除個人識別資訊（PII）
2. **內部部署**：建議使用企業版 AI 工具或私有部署
3. **輸出審核**：AI 生成內容需經人工覆核

### 合規考量

**監管標準**

- Basel III：資本適足性與風險加權資產
- IFRS 9：預期信用損失模型
- FRTB：基本審查法與內部模型法
- GDPR/個資法：數據保護與可解釋權

**審計軌跡**

- 建議記錄提示詞使用情境與輸出結果
- 重要決策應保留 AI 推理過程
- 定期檢視模型輸出品質籤（`<nav>`, `<main>`, `<button>`）
- **鍵盤導航**：所有互動元素可通過 Tab 鍵訪問
- **ARIA 標籤**：未來可增強屏幕閱讀器支援

  ```bash
  # 推送至 gh-pages 分支
  git checkout -b gh-pages
  git push origin gh-pages
  ```

- **Vercel / Netlify**
  - 連結 Git 倉庫
  - 設定根目錄為專案根目錄
  - 自動部署

- **AWS S3 + CloudFront**
  ```bash
  aws s3 sync . s3://your-bucket-name --exclude ".git/*"
  ```

#### CDN 優化建議

- Tailwind CSS 已使用官方 CDN
- Google Fonts 採用 CDN 加載
- 考慮將字體檔案本地化以提升載入速度

---

## 🔧 自訂與擴充

### 新增提示詞

在 [`index.html`](index.html) 中修改 `promptsData` 物件：

```javascript
promptsData.credit.push({
  id: "1.21",
  title: "新增提示詞標題",
  scene: "應用場景",
  content: "提示詞內容...",
  output: "預期輸出",
  notes: "技術備註",
});
```

### 修改品牌色彩

在 `<style>` 區塊中調整 CSS 變數：

```css
:root {
  --brand-red: #YOUR_COLOR;
  --accent-gold: #YOUR_COLOR;
}
```

### 新增風險類別

1. 在 `promptsData` 新增類別
2. 在導航區新增按鈕
3. 更新 `switchTab()` 函數邏輯

---

## 📱 響應式設計

### 斷點系統（Tailwind）

| 斷點 | 最小寬度 | 佈局             |
| ---- | -------- | ---------------- |
| `sm` | 640px    | 手機橫向         |
| `md` | 768px    | 平板             |
| `lg` | 1024px   | 桌面（2 列網格） |

### 適配策略

- **手機**：單列堆疊，簡化導航
- **平板**：保留核心功能，優化觸控
- **桌面**：雙列網格，完整體驗

---

## 🎨 設計特色

### 視覺層次

1. **主色調**：臺灣銀行品牌紅（#9A0036）
2. **互動色**：金色按鈕（#D4AF37）強調行動
3. **層次感**：卡片陰影 + 懸停效果

### 使用者體驗

- **平滑滾動**：`scroll-behavior: smooth`
- **即時反饋**：Toast 通知 + 按鈕懸停效果
- **視覺引導**：左側紅線標記重要內容

---

## 📄 授權與免責聲明

### 版權

© Bank Of Taiwan - 所有權利保留

### 免責聲明

> 本手冊基於多份風控文獻整合，僅供參考，不構成法律或專業建議。實際應用需結合機構政策與監管要求。

### 資料來源

- 銀行風險管理 AI 提示詞生成報告
- 工作提示詞手冊

---

## 🗓️ 更新日誌

### Version 1.0 (2026-01-18)

- ✅ 初始發布
- ✅ 包含 80 組提示詞
- ✅ 四大風險類別完整覆蓋
- ✅ 響應式設計實現
- ✅ 複製功能

---

**Built with ❤️ for Risk Management Professionals**

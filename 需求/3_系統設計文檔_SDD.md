# 系統設計文檔 (SDD) - Open Office

## 1. 系統架構 (System Architecture)
Open Office 採用分層架構，以確保核心邏輯與前端框架的高度解耦。

### 1.1 分層結構
1.  **解析層 (Parser Layer)**:
    *   **JSZip**: 負責解壓 `.docx`。
    *   **XML Parser**: 將 XML 文件轉換為中間表示 (Internal JSON Model)。
2.  **核心模型層 (Core Data Model)**:
    *   定義文件樹狀結構 (Document Tree)。
    *   封裝操作方法 (Command Store)，例如 `insertText`, `updateStyle`。
3.  **渲染引擎 (Rendering Engine)**:
    *   **Word 引擎**: 採用 DOM 渲染 (利用瀏覽器的文本排版能力) 結合自研的分頁演算法。
    *   **Excel/PPT 引擎 (未來)**: 採用 Canvas 渲染以應對複雜的坐標與高性能需求。
4.  **適配層 (Adapter Layer)**:
    *   React Wrapper: 提供 Hooks (如 `useEditor`) 與元件。
    *   Vue Wrapper: 提供 Composition API 與元件。
    *   Flutter WebView Interface: 建立 JS 通訊協議。

## 2. 技術棧 (Technology Stack)

### 2.1 核心開發 (Core)
*   **語言**: TypeScript (Strict Mode) - 確保跨平台邏輯的類型安全。
*   **檔案處理**: 
    *   `JSZip`: 用於解壓及封裝 OpenXML 格式檔案。
    *   `fast-xml-parser`: 高性能 XML 解析。
*   **狀態管理**: `Redux` 或自研的 `Command-Pattern Store` - 用於處理無限次的 Undo/Redo。

### 2.2 渲染層 (Rendering)
*   **Word 編輯器**: HTML DOM (`contenteditable` 增強版) - 為了輸入法(IME)支援、搜尋與原生文本處理。
*   **Excel/PPT**: Canvas (高性能 2D 渲染引擎) - 處理大量單元格與複雜圖形。
*   **CSS**: Vanilla CSS / CSS Variables - 建立設計系統 Token。

### 2.3 建構與發佈 (Build & Tooling)
*   **管理工具**: `pnpm` Workspaces (Monorepo 管理)。
*   **建構工具**: `Vite` + `Rollup` - 生成 ESM, CommonJS, 與 UMD 格式。
*   **測試**: `Vitest` - 針對編輯器邏輯的單元測試。

## 3. 目錄結構 (Directory Structure)

```text
/
├── apps/
│   ├── web-demo/           # 網頁端展示 Demo (React/Vue)
│   └── flutter-bridge/     # 提供給 Flutter 嵌入的極簡 HTML 殼
├── packages/
│   ├── core/               # 基礎核心：Store, Plugin 系統, Undo/Redo
│   ├── docx/               # Word 專屬模組：XML 解析、分頁渲染、編輯邏輯
│   ├── xlsx/               # (未來) Excel 專屬模組：公式引擎、表格渲染
│   ├── pptx/               # (未來) PPT 專屬模組：畫布渲染、動畫
│   ├── ui-kit/             # 常用的 Office UI 組件 (Ribbon, ContextMenu, Dialog)
│   └── shared/             # 通用工具函式、常數定義
├── docs/                   # 開發者文檔
├── 需求/                   # 產品與架構規畫文件
├── scripts/                # 建構與發布腳本
└── package.json            # Monorepo 根目錄配置
```

## 4. 數據模型 (Data Model)
文件核心將被表示為一個結構化的 JSON：
```json
{
  "settings": { "pageSize": "A4", "margins": { "top": 72, "left": 72 } },
  "content": [
    {
      "type": "paragraph",
      "style": { "textAlign": "center" },
      "children": [
        { "type": "text", "value": "Open Office", "bold": true }
      ]
    }
  ]
}
```

## 3. 關鍵技術決策 (Technical Decisions)

### 3.1 跨框架相容性
*   **技術**: 使用 Vanilla TypeScript 編寫所有的 Core 與 Engine 邏輯。
*   **封裝**: 將編輯器包裝為一個獨立的 Class，並在框架生命週期中手動掛載 (Mount) 到指定容器。

### 3.2 渲染策略：DOM vs Canvas (針對 Word)
*   **選擇**: **Hybrid DOM 模式**。
*   **原因**: Word 編輯需要處理輸入法 (IME)、原生選取區與搜尋能力。使用 HTML5 `contenteditable` 配合我們自定義的數據驅動邏輯，能提供最佳的編輯穩定性。

### 3.3 Flutter 整合方案
*   **方法**: 透過 `flutter_inappwebview`。
*   **流程**: Flutter 傳遞 `.docx` 的 Binary 數據給 WebView，WebView 內部的 JS 套件進行解析並渲染。編輯結果透過 JavaScript Messenger 傳回 Flutter 持久化。

## 4. 模組化設計 (Modularity)
專案採用 Monorepo 結構：
*   `packages/core`: 通用工具、Undo/Redo 基礎。
*   `packages/docx`: Word 特有的 XML 解析與渲染邏輯。
*   `packages/sheet`: (未來) Excel 邏輯。
*   `packages/slide`: (未來) PPT 邏輯。

## 5. 安全性與性能 (Security & Performance)
*   **Web Workers**: 大型檔案解析將在 Worker 中運行，避免阻塞主線程 UI。
*   **零依賴核心**: 盡可能減少重型依賴，確保 SDK 體積小巧。

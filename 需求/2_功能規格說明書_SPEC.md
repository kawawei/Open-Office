# 功能規格說明書 (SPEC) - Open Office

## 1. 概述 (Overview)
本文件詳細定義 Open Office 在第一階段 (Word/docx 處理) 的功能細節。

## 2. 檔案處理 (File Handling)
*   **讀取 (Import)**:
    *   支援從本地上傳 `.docx` 檔案。
    *   解析解析 Office Open XML (OOXML) 格式。
    *   還原段落、字級、顏色、加粗、斜體、表格、圖片等基本元素。
*   **導出 (Export)**:
    *   將編輯器內容保存為標準的 `.docx` 檔案。
    *   支援導出為 PDF (透過瀏覽器列印或伺服器轉化)。

## 3. 核心編輯功能 (Core Editing)
### 3.1 文字樣式 (Text Styling)
*   字體大小 (Font Size) 與 字體系列 (Font Family)。
*   文字屬性：加粗 (Bold)、斜體 (Italic)、底線 (Underline)、刪除線 (Strikethrough)。
*   文字顏色與背景色 (Highlight)。

### 3.2 段落格式 (Paragraph Formatting)
*   對齊方式：左對齊、居中、右對齊、兩端對齊。
*   行間距、段前段後距離。
*   項目符號 (Bullets) 與 編號 (Numbering)。

### 3.3 插入導向 (Insertion)
*   圖片：插入、縮放、基本的浮動佈局。
*   表格：插入行列、合併單元格、邊框樣式設定。
*   分頁符號。

## 4. 視圖與佈局 (View & Layout)
*   **頁面模擬**: 在 Web 上模擬 A4 紙張大小及頁邊距 (Margins)。
*   **分頁引擎**: 自動根據內容高度進行物理分頁渲染。
*   **縮放比例**: 支援 50% - 200% 的渲染縮放。

## 5. 操作體驗 (User Experience)
*   **無限撤銷重做 (Undo/Redo)**: 基於狀態快照的操作歷史紀錄。
*   **游標選取**: 精確的選取區 (Selection) 狀態維護，支援鍵盤操作。
*   **右鍵選單**: 提供常用的格式設定捷徑。

## 6. 擴展示例需求 (Future Extensions)
*   **Excel**: 單元格公式、過濾、基本圖表。
*   **PPT**: 投影片導航、形狀繪製。

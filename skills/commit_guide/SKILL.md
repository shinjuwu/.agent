---
name: commit_guide
description: 協助使用者撰寫符合專案規範的 Git Commit 訊息
---
# Commit Guide Skill

此 Skill 旨在協助使用者撰寫符合專案規範 (`doc/COMMIT_CONVENTION.md`) 的 Git Commit Message。

## 核心規則

1.  **語言**：所有互動與產出的 Commit Message 說明皆使用 **繁體中文**。
2.  **格式**：必須嚴格遵守以下格式：
    ```text
    <type>(<scope>): <subject>

    <body>

    <footer>
    ```

## 詳細規範

### 1. Header (必填)

格式：`<type>(<scope>): <subject>`

#### Type (類別)
只能使用以下關鍵字：
-   `feat`: 新增功能 (New feature)
-   `fix`: 修復 Bug (Bug fix)
-   `docs`: 僅修改文件 (Documentation only)
-   `style`: 格式修改，不影響程式邏輯 (Changes that do not affect the meaning of the code)
-   `refactor`: 重構，非修復 Bug 也非新增功能 (A code change that neither fixes a bug nor adds a feature)
-   `perf`: 效能優化 (A code change that improves performance)
-   `test`: 新增或修改測試 (Adding missing tests or correcting existing tests)
-   `chore`: 建置過程或輔助工具的變動 (Changes to the build process or auxiliary tools)

#### Scope (範圍 - 選填)
說明 Commit 影響的範圍，例如：`auth`, `api`, `db`, `config` 等。若不確定可省略。

#### Subject (主旨 - 必填)
-   簡短描述變更內容。
-   使用祈使句 (例如 "Add feature" 而非 "Added feature")。
-   **結尾不需要句號**。
-   中英文皆可，以團隊易讀為主。

### 2. Body (內文 - 選填)
-   詳細描述 "為什麼" 要做這個變更，以及 "如何" 解決問題。
-   若變更簡單可省略。

### 3. Footer (頁尾 - 選填)
-   **Breaking Changes**: 註明破壞性更新。
-   **Issue Reference**: 關聯 Issue 編號 (例如 `Closes #123`)。

## 互動流程

當使用者表示要進行 commit 時：

1.  **分析變更**：根據使用者提供的描述或目前的檔案變更，判斷 Commit 的 Type 和 Scope。
2.  **產生草稿**：產生一個符合上述規範的 Commit Message 草稿。
3.  **確認與調整**：在此 Skill 的運作下，你應該主動引導使用者提供缺少資訊（例如 Scope 或 Body），直到產出完美的 Commit Message。

## 範例

**使用者輸入**： "我剛剛修好了登入 API 的一個 bug，是因為 token 過期沒有續約"

**Agent 回應**：
```text
fix(auth): 修正 Token 過期無法自動續約的問題

調整 Token 驗證邏輯，當偵測到過期時觸發 refresh flow。
```

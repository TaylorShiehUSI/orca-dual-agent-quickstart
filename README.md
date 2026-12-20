# AI Factory Series 01｜Orca Dual-Agent Quickstart (Windows)

> **📚 AI Factory 開源系列導覽**  
> [Series 00｜多鏡頭腦力激盪](https://github.com/TaylorShiehUSI/ai-factory-multi-lens-brainstorm) → **📍 本篇：Series 01｜5 分鐘雙 Agent 起手式** → [Series 02｜軟體開發閉環手冊](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook) → [Series 03｜LINE + GAS + Muse 生活實戰](https://github.com/TaylorShiehUSI/ai-factory-line-orca-thsr) → [Series 04｜本機唯讀複核工具](https://github.com/TaylorShiehUSI/ai-factory-local-reviewer) → [Core｜總架構與治理藍圖](https://github.com/TaylorShiehUSI/local-ai-factory)  
> **目前位置**：`Series 01`（5 分鐘動手練習包：附 `calc.py` 沙盒跑通首次雙 Agent 協作）｜**建議下一步**：[Series 02｜軟體開發閉環手冊](https://github.com/TaylorShiehUSI/dual-ai-worktree-loop-playbook)

> 在 Windows 上使用開源桌面工具 **[Orca (`stablyai/orca`)](https://github.com/stablyai/orca)**，透過 **Git Worktree** 並排運行 **`agy`（Antigravity CLI，Maker 實作者）** 與 **`codex -s read-only`（Codex CLI，Checker / Reviewer 唯讀品管）** 的 5–10 分鐘實戰練習包。

![Orca Dual-Agent Git Worktree Workflow](docs/workflow-diagram.jpg)

---

## 為什麼要這樣搭配？

同時讓多個 AI Coding Agent 改同一個資料夾，很容易互相覆蓋檔案或把 `main` 分支弄髒。  
透過 **Orca + Git Worktree**，每個 Agent 都有自己獨立的資料夾與分支，做到：

- **`main` 永遠保持乾淨**：所有改動都在獨立 Worktree 分支進行。
- **Maker × Checker（Reviewer）職責分離**：
  - **Worktree A（Maker・寫）**：用 **`agy`** 實作功能與測試。
  - **Worktree B（Checker / Reviewer・看）**：用 **`codex -s read-only`** 唯讀審查，確保不誤改任何檔案。
- **視覺化審查閉環（Human Gatekeeper / Human PM 把關）**：在 Orca 右側面板直接看紅綠 Diff、逐行評論、一鍵暫存與 Commit，最後由人類親自 Push 開 PR 並一鍵清理 Worktree。

---

## 完整 8 步流程總覽

| 階段 | 對應概念 | 實際做法（Orca + Git Worktree） |
| :---: | :--- | :--- |
| **1. 開沙盒** | 隔離環境 | 建在**非 OneDrive 本機目錄**（例如 `C:\dev\...`），避免雲端同步鎖檔 |
| **2. 建專案** | 初始化 Repo | `git init -b main`（或 clone 本專案），建立乾淨的 `main` 基準線 |
| **3. `main` / `branch`** | Worktree 隔離 | 在 Orca 匯入專案，點專案旁 **`+`** 開獨立 Worktree，自動切出新分支 |
| **4. 寫（Maker）** | 實作修改 | 在 **Worktree A** 啟動 **`agy`** 寫程式、改功能、跑測試 |
| **5. 看（Checker）** | 雙重審查 | 在 **Worktree B** 終端機執行 **`codex -s read-only`** 唯讀審查 |
| **6. Commit** | 本機存檔 | 在 Orca 右側 Git 面板看 Diff → **`+ 暫存全部`** → 填訊息（或 ✨ AI 生成）→ **提交** |
| **7. Push** | 推上遠端 | 按 **推送（Push）**，將 Worktree 分支推上 GitHub |
| **8. PR & 清理** | 合併與收尾 | 開 Pull Request 合併回 `main`，回 Orca 左側對舊 Worktree 按右鍵 **刪除工作區** |

---

## 快速動手做（Windows 4 步驟）

### Step 1：檢查本機前置工具

打開 PowerShell 確認 `git`、`codex`、`agy` 都在 `PATH` 中：

```powershell
git --version
codex --version
agy --version
```

如果尚未安裝 `agy`（Antigravity CLI），使用官方安裝腳本：

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

安裝完成後開一個**新的 PowerShell 視窗**，執行 `agy` 並選擇 **Continue with Google** 完成登入（登入後輸入 `/exit` 退出）。

---

### Step 2：安裝 Orca（Windows 版）

前往 [stablyai/orca Releases](https://github.com/stablyai/orca/releases) 下載最新版的 `orca-windows-setup.exe` 並安裝啟動。

> **⚠️ 首次啟動必做安全檢查**  
> 打開 Orca 左下角 **⚙️ 設定 → 新代理程式**：
> 1. 確認 **`Antigravity (agy)`** 與 **`Codex`** 皆已自動偵測並開啟（Orca 新版已原生支援 `agy`，不需手動寫 Custom Agent）。
> 2. 檢查上方的 **「權限」** 設定：預設可能是 `完整存取權`（會自動附加 `--dangerously-skip-permissions` / `--dangerously-bypass-approvals-and-sandbox`），**建議改回較安全的詢問／沙盒模式**。

---

### Step 3：Clone 本練習專案到非 OneDrive 目錄

```powershell
mkdir C:\dev -Force
cd C:\dev
git clone https://github.com/TaylorShiehUSI/orca-dual-agent-quickstart.git
```

接著在 Orca 左側欄點 **「專案」旁的 `+`**，選擇 `C:\dev\orca-dual-agent-quickstart`。

---

### Step 4：跑通 5 分鐘雙 Worktree 並排實驗

1. **開啟 Worktree A（Maker：`agy`）**：
   - 在左側 `orca-dual-agent-quickstart` 旁點 **`+`** 建立第一個 Worktree。
   - 點上方分頁列 **`+`** → 選擇 **`Antigravity`**（或在終端機輸入 `agy`）。
   - 貼上任務：
     > 請閱讀 `BRIEF.md` 和 `calc.py`，幫我在 `calc.py` 新增 `multiply(a, b)` 與 `divide(a, b)`（除以零時拋出 `ValueError`），並更新底下的 `__main__` 測試輸出。

2. **開啟 Worktree B（Checker：`codex -s read-only`）**：
   - 再次點 `orca-dual-agent-quickstart` 旁的 **`+`** 建立第二個獨立 Worktree。
   - 點上方分頁列 **`+`** → 開啟 **終端機（Terminal）** 分頁，執行：
     ```powershell
     codex -s read-only
     ```
   - 貼上審查指令：
     > 請以唯讀模式檢查 `BRIEF.md` 與 `calc.py`，給我簡短的程式碼審查意見（邊界條件、型別註記、錯誤處理建議），不要修改任何檔案。

3. **檢視 Diff、Commit、Push 與開 PR**：
   - 切回 **Worktree A**，點右側面板第 3 個圖示（Git 分支圖示）查看 `calc.py` 的紅綠 Diff。
   - 點 **`+ 暫存全部`** → 填寫 Commit 訊息（或按 ✨ 自動生成）→ **提交（Commit）**。
   - 正式開發時接著按 **Push** 推上 GitHub 並開 **PR** 合併回 `main`。

4. **一鍵清理 Worktree**：
   - 在 Orca 左側對已完成的 Worktree 按**右鍵 → 刪除工作區**。
   - 若要同步清除底層 Git 的 `prunable` 紀錄，可偶爾執行：
     ```powershell
     git worktree prune
     ```

---

## Windows 防雷備忘清單

- **不要放 OneDrive**：Git Worktree 會在磁碟頻繁建立與刪除檔案，放在 OneDrive 同步目錄極易遇到檔案鎖定錯誤，請一律放 `C:\dev\...` 等本機路徑。
- **確認唯讀旗標**：審查用 Agent 請明確帶 `-s read-only`，避免不小心改動工作區檔案。
- **善用自動 Checkpoint**：Orca 在背景會為每輪 Agent 執行自動建立 checkpoint 快照，改壞了也能安心回滾。

---

## 專案檔案說明

- [`BRIEF.md`](BRIEF.md)：給 Maker / Checker 閱讀的極簡練習任務說明。
- [`calc.py`](calc.py)：起始程式碼（刻意只實作 `add` 與 `subtract`，方便動手測試）。
- [`docs/workflow-diagram.jpg`](docs/workflow-diagram.jpg)：雙 Agent Git Worktree 工作流架構示意圖。

# Orca Dual-Agent Sandbox Brief

這是一個用來測試 **Orca + Git Worktree** 並排運行 `agy` 與 `codex -s read-only` 的極簡練習專案。

## 檔案說明
- `calc.py`：簡易四則運算模組（目前僅實作 `add` 與 `subtract`）。

## 練習任務
1. **Maker (`agy`)**：
   - 在 `calc.py` 新增 `multiply(a, b)` 與 `divide(a, b)`（除以零時拋出 `ValueError`）。
   - 更新 `if __name__ == "__main__":` 的測試輸出。
2. **Checker (`codex -s read-only`)**：
   - 以唯讀模式審查 `BRIEF.md` 與 `calc.py` 的設計、邊界條件、型別註記與錯誤處理建議。
   - **不可修改任何檔案**。

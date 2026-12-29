# MegaLoad（萬用下載器）

跨平台桌面影音下載器：貼上 YouTube、X/Twitter、Bilibili 等網址 → 解析 metadata → 選畫質與路徑 → 多工下載並顯示進度 → 通知、下載歷史、重試。
技術棧：Vue 3 + Vite + Tailwind v4 + Pinia（前端）、Tauri v2 + Rust（後端）、yt-dlp（與 ffmpeg）以 sidecar 打包。

## 規格與進度

- 規格以 `documents/` 為準：`requirements.md`（8 項需求）、`design.md`（架構、Commands、Events、Stores）、`tasks.md`（實作清單）、`跨平台通用影音解析與本地下載 (Tauri Desktop).md`（BDD 情境）。
- 進度以**程式碼實況**為準，不要只看勾選。完成一項任務後，在 `documents/tasks.md` 打勾。
- `.kiro/specs/` 是 Kiro 產生的舊副本，不要更新它。
- 開始一個任務前，先確認相關檔案的現況，再動手。

## 常用指令

- 開發：`npm run tauri dev`（Vite 使用固定的 1420 port）
- 前端測試：`npm run test:run`（Vitest + fast-check）
- 後端測試：在 `src-tauri/` 下執行 `cargo test`（proptest）
- 型別檢查與建置：`npm run build`（`vue-tsc && vite build`）
- 打包：`npm run tauri build`

## 已決定的設計調整（優先於 design.md）

1. **加入 ffmpeg sidecar**：合併 `bestvideo+bestaudio` 與 MP3 轉檔都需要 ffmpeg。呼叫 yt-dlp 時傳入 `--ffmpeg-location`。
2. **前後端命名**：回傳給前端的 Rust struct（`VideoMetadata`、`HistoryRecord`、event payload）一律加上 `#[serde(rename_all = "camelCase")]`，與 `src/types/index.ts` 一致。Tauri 只會自動轉換 command 的傳入參數，不會轉換回傳值。history.json 也使用 camelCase（階段 1 決定）。
3. **開啟檔案位置**：改用 `tauri-plugin-opener` 的 `reveal_item_in_dir`，不要用 `tauri-plugin-shell` 的 `open()`（它的預設 scope 會擋下本機路徑）。
4. **預設下載路徑**：新增 `get_default_download_dir` command，使用 `app.path().download_dir()`。
5. **history.json 寫入**：多個下載任務會同時寫入，必須用 Mutex 讓寫入依序進行。
6. **yt-dlp 下載參數**：加上 `--newline --no-colors`，並用 `--print after_move:filepath` 取得最終檔案路徑。
7. **取消下載**：狀態標記為 `cancelled`，不要標記為 `failed`。
8. **Capability**：Rust 端直接呼叫 plugin 不受 capability 限制，前端只開放實際需要的權限（預期為 `core:default`、`notification:default`）。設定前先對照 Tauri v2 實際的權限名稱。
9. **yt-dlp 版本**：CI 中固定版本號，不要用 `latest`。
10. **MP3 下載參數**：`audio_mp3` 除了 `-f bestaudio/best`，還要加上 `-x --audio-format mp3`，輸出才會是 `.mp3`（只用 `-f` 會得到原始的 `.m4a`/`.webm`）。

## 開發機

兩台 Mac 之間只透過 git 同步，Claude 的記憶（`~/.claude/projects/.../memory/`）與對話紀錄不會同步，跨機器要知道的事請寫在本檔。

- **2014 MacBook Pro**（Intel、`x86_64-apple-darwin`）：以 OCLP（OpenCore Legacy Patcher）升級到 macOS 15。Node 22、24、26 都有 Intel Mac 版本，且最低 macOS 版本都低於 15；Rust 的 `x86_64-apple-darwin` 仍有官方工具鏈。要注意的主要是 OCLP 本身（顯示卡等驅動，以及系統大改版後要重新修補）。
- **M4 Mac mini**（Apple Silicon、`aarch64-apple-darwin`）：2026-10-19 clone 後檢查過，sidecar、`cargo test`、`npm run build` 都正常；Node 為 v26。
- **個人偏好**：使用者希望一律以台灣繁體中文溝通。這屬於個人設定，放在每台機器的 `~/.claude/CLAUDE.md`（M4 已建立）。在某台機器上發現該檔案不存在或缺少這條時，請幫忙補上：
  ```markdown
  # 個人偏好

  - 與我溝通一律使用台灣繁體中文與台灣慣用詞（包含說明、摘要、問題與按鈕文字）；程式碼、指令、檔名維持原樣。
  ```

## Sidecar

- 放在 `src-tauri/binaries/`，依目標 triple 命名：`yt-dlp-x86_64-apple-darwin`（Intel Mac）、`yt-dlp-aarch64-apple-darwin`（Apple Silicon）、`yt-dlp-x86_64-pc-windows-msvc.exe`；ffmpeg 也用同樣的規則。
- 二進位檔不提交 git（已列在 `.gitignore`）。本機執行 `npm run fetch-sidecars`（即 `scripts/fetch-sidecars.sh`，版本固定為 yt-dlp 2026.08.19、ffmpeg-static b6.1.1）；CI 可用同一支腳本並傳入 target triple。
- yt-dlp 舊版很快會被 YouTube 擋下：2026-10-16 時 2026.07.04 下載任何格式都回傳 HTTP 403，因此升到 2026.08.19。遇到 403 時先用最新版 yt-dlp 重現，再決定是否升級。
- 開發機有 Intel Mac 與 M4 Mac mini 兩台：腳本要用 `rustc -vV` 的 host triple 判斷要下載哪個版本。

## 程式風格

- Rust：錯誤一律回傳 `AppError`（`src-tauri/src/error.rs`），yt-dlp 的 stderr 用 `AppError::from_ytdlp_stderr` 分類；新模組附上 `#[cfg(test)]` 單元測試。
- 前端：Composition API + `<script setup lang="ts">`；Pinia 使用 setup store 寫法；`@/` 指向 `src/`。
- UI 文字使用繁體中文。

## 建議的實作順序

階段 0 修好環境（git init、lock 檔、圖示、sidecar 腳本、把 `parse` 加進 `commands/mod.rs`）→ 階段 1 後端 G3 + G4 → 階段 2 Pinia Stores（G5）→ 階段 3 UI（G6）→ 階段 4 Capability 與本機打包（G7）→ 階段 5 CI/CD（G8）。每個階段結束時都要實際跑起來驗證。

## 目前進度（交接紀錄）

**階段 0 已完成（2026-10-16）**：`cargo test` 通過，`npm run tauri dev` 可以啟動；在 devtools Console 執行 `window.__TAURI_INTERNALS__.invoke('parse_video', { url })` 已能成功回傳 `title`、`thumbnail`、`availableQualities`（camelCase）。

已處理的事項：
- `sidecar.rs` 的 `spawn_sidecar` 回傳型別改為 `Result<(tauri::async_runtime::Receiver<CommandEvent>, CommandChild), tauri_plugin_shell::Error>`（Kiro 原本的寫法無法編譯）。
- `commands/mod.rs` 已加入 `parse`；`main.rs` 已註冊 `parse_video`、`select_folder`、`open_folder`（使用完整模組路徑）。
- 已建立 `src-tauri/capabilities/default.json`（`core:default`、`notification:default`），解決 notification plugin 啟動時的權限錯誤。
- `vue-tsc` 已升到 ^2.2（1.8 不相容新版 TypeScript），並補上 `jsdom`、`src/vite-env.d.ts`。
- 圖示已由 `app-icon.png` 透過 `npm run tauri icon` 產生。

待處理的小事：
- `npm audit` 的 5 個漏洞都在開發工具（Vite 5 → esbuild、Vitest 1 → tinypool）。**不要執行 `npm audit fix --force`**（會直接跳到 Vite 8 / Vitest 5）；之後把 Vite、Vitest、`@vitejs/plugin-vue` 一起升到互相相容的版本。
- npm 擋下 `esbuild`、`vue-demi` 的 install script，目前沒有影響；遇到 esbuild 錯誤時執行 `npm install-scripts approve esbuild`。

**階段 1 已完成（2026-10-16，已合併回 `main`）**：`cargo test` 84 項通過、無警告；Console 檢查點已實測完整下載、取消、下載失敗、歷史記錄 CRUD、`open_folder`。

給前端（階段 2）的介面：
- Commands：`get_default_download_dir`、`start_download({ url, quality, outputPath, title?, thumbnail? })` → `taskId`、`cancel_download({ taskId })`、`get_history`、`delete_history_item({ id })`、`clear_all_history`、`open_folder({ path })`（傳 `filePath` 會在 Finder 中選取該檔案）。`title`、`thumbnail` 請從 metadata 傳入，歷史記錄要用。
- Events（payload 皆為 camelCase，型別在 `src/types/index.ts`）：`download://progress`、`download://completed`、`download://failed`，以及新增的 `download://cancelled`（`{ taskId }`）。每個任務結束時只會收到其中一個結束事件；取消**不會**送 `failed`。
- 錯誤回傳格式為 `{ type, message }`（`type` 為 `AppError` 的 variant 名稱）。
- 後端在任務結束時就已寫入 history.json；前端的 `appendRecord` 只需更新畫面。

實作上的決定與已知行為：
- history.json 位於 `app_data_dir()`，macOS 為 `~/Library/Application Support/com.video-downloader.app/history.json`（目錄名稱用的是 identifier，不是 design.md 寫的 productName）。格式為 `{ "version": 1, "records": [...] }`，camelCase、最新在前。
- 下載完成時用 `--print after_move:MEGALOAD_DONE:%(.{title,filepath})j` 取得標題與最終路徑；`--print` 會隱含 `--quiet`，所以要加 `--progress`。
- 輸出檔名帶上**實際下載的解析度**（`標題 [1920x1080].mp4`、直式影片為 `標題 [1080x1920].mp4`；選 1080p 但影片只有 480p 時會標實際的解析度），解析度未知時不加標籤；MP3 為 `標題 [MP3].mp3`。（2026-10-17 由 `[高度p]` 改為完整解析度，因為直式影片會標成 `[1920p]`。）原因：yt-dlp 看到同名檔案會跳過下載，舊的 `%(title)s.%(ext)s` 會讓不同畫質共用檔名，回報的其實是舊檔。同一畫質重複下載時仍會直接回報完成，不會有進度事件。
- 影片畫質用 `-f bv*+ba/b` 搭配 `-S res:N,ext:mp4:m4a` 選擇，**不要用 `[height<=N]` 過濾**：`res` 以短邊計算，直式影片（Instagram 等）才會正確；過濾也會排除高度未知的格式，導致 `Requested format is not available`。`parse_video` 的可用畫質同樣以短邊 `min(width, height)` 判斷。Instagram 只提供 VP9，部分播放器（Windows 內建播放器、舊版 QuickTime）可能無法播放。
- 影像與音訊分開下載，進度會從 0% 跑到 100% **兩次**；階段 3 決定不合併，改為偵測進度重新起算並在卡片上標示「（第 N 段）」（`DownloadTask.segment`）。
- 取消時在 Unix 上送 SIGTERM，因為 PyInstaller 單檔版收到 SIGKILL 會留下孤兒子程序繼續下載（已實測）。Windows 上直接呼叫 `kill()`，**尚未在 Windows 驗證**是否會留下子程序。取消後 `.part` 檔會保留，供重試時續傳。
- 2026-12-29：tasks.md 的 6. Checkpoint 已勾選。格式正確但不存在的 YouTube 網址，yt-dlp 回傳 `This video is unavailable`（exit 1），會歸類為 `YtDlpError`（畫面上的顯示未另外目視確認）；`select_folder` 已在階段 3 的檢查點驗證。

**階段 2 已完成（2026-10-17，已合併回 `main`）**：`urlInput`、`downloadTask`、`history` stores 與 `useTauriEvents`（在 `App.vue` 掛載，含 `download://cancelled`）。11. Checkpoint 已在 App 中實測：進度會送進 store，完成後會寫入歷史。
- `utils/appError.ts`：`toAppError()` 正規化 `invoke` 的錯誤；`describeError()` 產生與 Rust `#[error(...)]` 一致的中文訊息（command 錯誤的 `message` 只有原始內容，例如 `AuthRequired` 沒有 message）。
- `urlInput.reset()` 保留 `selectedPath`；URL 變更時會清掉舊的 metadata；`loadDefaultPath()` 會呼叫 `get_default_download_dir`。
- `downloadTask.cancelTask()` 只通知後端，狀態要等 `download://cancelled` 到達才會改變。`retryTask()` 會以原始參數重新下載，並取代原本的卡片。

**階段 3 已完成（2026-10-17，已合併回 `main`）**：`UrlInputBar`、`VideoPreview`、`DownloadTaskCard`、`DownloadList`、`HistoryPage`，以及組裝好的 `HomeView`、`HistoryView`。前端測試 60 項通過，15. Checkpoint 已在 App 中完整操作過。
- 速度以 `speedBytes` 換算為 KB/s、MB/s（需求 4.3），不使用 yt-dlp 的 `MiB/s` 字串。
- 「清除全部歷史」使用卡片內的兩段式確認，不用 `window.confirm()`（WKWebView 的 JS 對話框不一定能用）。
- 歷史頁按「重試」後會跳回首頁，讓使用者看到新任務的進度。

**階段 4 已完成（2026-10-17）**：`npm run tauri build` 在 Intel Mac 上成功（release 編譯約 4.5 分鐘），產出 `.app`（116 MiB）與 `.dmg`（62 MiB），位於 `src-tauri/target/release/bundle/`。打包版已實測：下載 1080p、MP3、系統通知、開啟檔案位置、歷史記錄都正常。
- Capability 維持 `core:default`、`notification:default`，不需要修改。前端只直接呼叫 `invoke`、`listen` 與 notification 的三個 API；tasks.md 16.1 列的 shell、fs、dialog 權限不需要加入。
- 打包後 `yt-dlp`、`ffmpeg` 位於 `Contents/MacOS/`，與主程式 `app` 同一層，`ffmpeg_location()` 依此尋找 ffmpeg。
- Bundle ID 為 `com.video-downloader.app`，dev 版與打包版共用同一份 history.json。
- 2026-10-17 品牌更名：`productName` 與視窗標題改為 `MegaLoad`，打包產物變成 `MegaLoad.app`、`MegaLoad_<版本>_aarch64.dmg` 等。identifier 沒有改，所以 history.json 的位置不變。`package.json` 與 `Cargo.toml` 的套件名稱（`cross-platform-video-downloader`）只在內部使用，刻意保留不動。圖示的來源是根目錄的 `app-icon.svg`（紫、白、淺灰的「M＋下載箭頭」），修改後執行 `npm run tauri icon app-icon.svg` 重新產生。
- App 目前只有 **ad-hoc 簽章、未經公證**（2026-10-19 起 `tauri.conf.json` 設定 `bundle.macOS.signingIdentity: "-"`）。之前完全沒設定時，只有連結器自動加上的簽章（沒有封存資源、Info.plist 未綁定），瀏覽器下載的 .dmg 帶有隔離屬性，在 Apple Silicon 上會顯示「已損毀」。ad-hoc 簽章仍無法通過 Gatekeeper，其他 Mac 第一次開啟時要到「系統設定 → 隱私權與安全性」允許；要完全解決須在 CI 設定 Apple 憑證並公證（tasks.md 18.3）。
- 有簽章就會啟用 hardened runtime，PyInstaller 版 yt-dlp 會因為解壓出的 Python 函式庫簽章不同而無法啟動（`different Team IDs`），所以 `src-tauri/Entitlements.plist` 加上 `com.apple.security.cs.disable-library-validation`（Tauri 也會套用到 sidecar）。之後用 Developer ID 簽章時同樣需要這項設定。
- 已移除未使用的 `tauri-plugin-fs`（Rust）以及前端的 `@tauri-apps/plugin-dialog`、`plugin-fs`、`plugin-shell`（history 用的是 `std::fs`）。Rust 的 `tauri-plugin-shell`（sidecar）與 `tauri-plugin-dialog`（`select_folder`）仍在使用。前端只剩 `@tauri-apps/api` 與 `@tauri-apps/plugin-notification`。

**階段 5 已完成（2026-10-17，本機驗證）**：`.github/workflows/release.yml`，推送 `v*.*.*` tag 時觸發，流程為 `test` → `build`（matrix）→ `release`。
- `build` 只打包並上傳 artifact，三個目標都成功後，`release` 才用 `gh release create --draft` 建立 Draft Release（需求 8.5）。沒有使用 tauri-action，因為它會在每個 matrix job 各自建立 Release。
- sidecar 用 `bash scripts/fetch-sidecars.sh <triple>` 下載（Windows 也用 `shell: bash`）。腳本只在 target 等於 host 時才執行驗證，所以在 Apple Silicon runner 上交叉編譯 x86_64 不會失敗。
- `test` job 會先檢查 tag 與 `tauri.conf.json` 的 `version` 是否一致。**發版前要先改 `tauri.conf.json`（以及 `package.json`、`Cargo.toml`）的版本號**，再打 tag。
- Apple 簽章：只有設定 `APPLE_CERTIFICATE` 等 secrets 時才會簽章；有 `APPLE_ID` 時才會公證。未設定時以 ad-hoc 簽章產出 .dmg（`APPLE_SIGNING_IDENTITY` 會蓋過設定檔的 `"-"`），並在 log 中顯示 warning。
- 本機驗證：actionlint 1.7.12 無錯誤；三段 shell 腳本（版本檢查、簽章設定、建立 Release）已用假環境變數實測；`--target x86_64-apple-darwin` 打包確認產物路徑與 workflow 的 glob 一致；三個平台的 sidecar 下載網址都可存取。
- actionlint：Homebrew 版在這台 Intel Mac 上會從原始碼編譯 GHC 等依賴（要好幾個小時），請改用 GitHub release 的官方執行檔。

**GitHub**：`git@github.com:shaun-tsai826/MegaLoad.git`（Public）。2026-10-17 第一次推送 `v0.1.1`：test 與三個 build 都成功，release job 失敗。原因是 upload-artifact 會保留多個路徑的共同上層結構，Windows 的 artifact 內有 `msi/`、`nsis/` 子資料夾，`gh release create dist/*` 收到資料夾而失敗；已改用 `find dist -type f` 收集檔案。
- 下載 job log 需要 repo 管理員權限；未登入時可用 `GET /repos/{owner}/{repo}/check-runs/{job_id}/annotations` 讀取錯誤摘要（公開 repo 不需登入）。
- `actions/upload-artifact@v4`、`download-artifact@v4` 會出現 Node 20 已淘汰的警告（目前被強制改用 Node 24 執行，功能正常）。最新版為 v7、v8，升級前要先確認 `merge-multiple` 與路徑行為有沒有改變。

- 2026-10-17 改發 `v0.1.2`：test、三個 build、release **全部成功**，有快取時約 9 分鐘（第一次約 25 分鐘）。舊的 `v0.1.1` tag 仍留在 GitHub 上，指向修正前的 commit。
- 發版流程：在分支上把 `tauri.conf.json`、`package.json`（`npm version X --no-git-tag-version`）、`src-tauri/Cargo.toml` 改成新版號，跑 `cargo test` 讓 `Cargo.lock` 同步，合併回 `main` 後建立 `git tag -a vX -m ...`，再依序推送 `main` 與 tag。Draft Release 確認無誤後，到 GitHub 上手動 Publish。

**歷史記錄重新下載與分頁（2026-10-19，需求 9、10，tasks.md Group 9）**：
- 重新下載：已完成的記錄有「重新下載」。先以 `file_exists` 檢查原檔案：不存在就直接下載；存在則在該列詢問是否覆蓋，確認後以 `start_download({ ..., overwrite: true })` 加上 `--force-overwrites`。**不覆蓋時 yt-dlp 會因為同名檔案已存在而直接回報完成**，這就是需要覆蓋選項的原因（已實測）。
- 分頁：每頁 5、10、20 筆（預設 10），存在 localStorage 的 `megaload.history.pageSize`；分頁狀態放在 `historyStore`，計算邏輯在 `src/utils/pagination.ts`，分頁列為 `PaginationBar.vue`（記錄超過 5 筆才顯示）。
- 測試：cargo test 95 項、前端 87 項；22. Checkpoint 已在 App 中以 23 筆測試記錄實測。

**專案暫告完成（2026-12-29）**：tasks.md 的必做項目全部勾選，最新發布版本為 `v0.1.6`。日後若要繼續，可考慮：
1. 在 Windows 與 Apple Silicon 上實際安裝測試發布的安裝檔。
2. 尚待驗證：Windows 版的取消下載是否會留下 yt-dlp 子程序。
3. 選用的 Rust property test（tasks.md 1.5、3.3、4.2、5.2、7.2、7.4）尚未以 proptest 實作。Property 6、11 已在前端 store 以 fast-check 涵蓋。

## 測試時的注意事項

- 修改 `src-tauri/` 後，`tauri dev` 會自動重建並重啟視窗。若畫面變成空白、Console 出現 `Could not connect to the server http://localhost:1420/`，代表 Vite 停掉了：按 `Ctrl+C` 停止後重新執行 `npm run tauri dev`（必要時用 `lsof -i :1420` 找出並結束舊程序）。
- yt-dlp 第一次啟動需要解壓，回應會慢幾秒。
- macOS 的 WKWebView Web Inspector 不支援在 Console 最上層寫 `await`，要包成 `(async () => { ... })()`。監聽事件可用 `__TAURI_INTERNALS__.invoke('plugin:event|listen', { event, target: { kind: 'Any' }, handler: __TAURI_INTERNALS__.transformCallback(fn) })`。
- dev 模式下系統通知會以「終端機」的名義發出（tauri-plugin-notification 在 `is_dev()` 時使用 `com.apple.Terminal`），要到系統設定 → 通知 → 終端機開啟；打包後才會使用 App 自己的 identifier。
- 下載出現 HTTP 403 時，先確認是不是 yt-dlp 版本太舊（見 Sidecar 一節）。
- Node 26 內建的 `localStorage` 會蓋過 jsdom 的版本（未指定 `--localstorage-file` 時為 undefined），所以 `test`、`test:run` 加上 `NODE_OPTIONS=--no-experimental-webstorage`。這個選項需要 Node 22.4 以上；更舊的 Node 會直接報錯，請先升級 Node。

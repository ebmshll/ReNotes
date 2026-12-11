# Changelog / 更新紀錄

## Unreleased — Timeline layout / 時間軸版面

- New **Timeline** layout, chosen under Settings → List layout. Each note is one spacious row: its type icon, its title, and one line that says whether you edited or opened it and when ("Edited · 14:22"). A thumbnail sits on the right only when the note has a picture, is a Canvas, or is an image; other rows have none. The preview text, folder and tags move into the title's tooltip.
- A Canvas row says how many notes it links to; press that to show the links, and press a link to open it.
- A quiet date column on the right jumps to today, yesterday, each day of the past week, this year's months and earlier years, and marks the date in view. It hides in narrow sidebars.
- The search field stays open, and every active filter shows under it as a token you can remove in one press.
- Keys: ↑ ↓ Home End move between rows, P pins or unpins the focused row, / jumps to search, 1 to 9 open your pinned notes. Enter, Ctrl/Cmd+Enter, Space and the context-menu key work as before.
- Existing layouts and their defaults are unchanged.
- **繁體中文：**新增「時間軸」版面（設定 → 清單版面）。一篇一列、留白較多：左邊是類型圖示，接著標題，下面一行寫「改過 · 14:22」或「開過 · 14:22」。只有含圖片的筆記、Canvas 和圖片檔會在右側顯示縮圖，其他列沒有。摘要、資料夾和標籤移到標題的提示文字。Canvas 列顯示「連到 N 篇」，按一下展開連結。右側有一排淡色日期，可跳到今天、昨天、過去一週的每一天、今年各月與往年，並標出目前看到的日期；側欄太窄時會隱藏。搜尋列常駐，目前的篩選顯示成可一鍵移除的標籤。鍵盤：↑↓、Home、End 在列間移動，P 釘選或取消釘選，/ 跳到搜尋，1–9 開啟釘選的筆記。原有版面與預設值不變。

## Unreleased — Review fixes / 審查修正

- Keep the sidebar's scroll position, open filter panel and search focus when the list refreshes, and skip the redraw entirely when nothing visible changed. Autosave no longer makes the list jump back to the top. The refresh button still forces a full redraw.
- Excluded tags now read tags from Obsidian's metadata cache, so every tag in a Properties list counts, hyphenated tags stay whole, matching ignores case, and excluding `#archive` also excludes nested tags such as `#archive/2024`. The fallback parser handles YAML block lists too.
- Pins now survive renaming or deleting a pinned note: the updated pin list is saved instead of being restored from the previous copy on the next launch.
- The filter indicator only lights up for temporary changes made in the panel. **Clear filters** returns to the saved settings instead of emptying your excluded folders and tags and resetting the sort order.
- The rename dialog ignores the Enter key that confirms an input-method candidate (Zhuyin, Cangjie, Pinyin and others) and cannot submit twice.
- **繁體中文：**清單重新整理時保留捲動位置、已開啟的篩選面板與搜尋焦點，內容沒變就不重畫，打字自動存檔不再讓清單跳回頂端；按重新整理鈕仍會完整重畫。排除標籤改讀 Obsidian 的標籤快取：屬性清單裡的每個標籤都算、含連字號的標籤不再被拆開、不分大小寫，排除 `#archive` 也會排除 `#archive/2024`。釘選的筆記改名或刪除後，釘選狀態會正確存檔。篩選指示只在面板裡有臨時變更時亮起，「清除篩選」回到已存設定，不再清空排除資料夾與標籤。重新命名視窗用輸入法按 Enter 選字時不會送出，也不會重複送出。

## Unreleased — Performance, step 1 / 效能改善第一步

- Note previews read only the start of a note: the plugin stops once it has the three lines a card can show, instead of cleaning the whole note. Parsing a 1 MB note drops from about 37 ms to 3 ms, and the in-memory cache keeps 3 preview lines per note instead of every line (about 115 MB down to about 2 MB for 1,200 notes of 50 KB). Previews are unchanged: a test compares the new and old output on 6,000 generated notes, including unclosed code fences, comments, CRLF line endings and very long lines.
- Folder filters and the pin list are read once per refresh instead of once per file, and the Markdown/Canvas counts for debug output are taken in the same pass. In the benchmark a warm refresh takes about 15–35% less time on vaults of 10,000 to 100,000 notes.
- Typing no longer computes a hash of the whole note when the result would not be used: files over the hash size limit, or with edit tracking or content confirmation turned off.
- **繁體中文：**卡片預覽只讀筆記開頭，取到最多三行就停，不再清理整篇；1 MB 筆記解析約從 37ms 降到 3ms，記憶體快取每篇只存三行預覽（1,200 篇 50 KB 筆記約從 115 MB 降到 2 MB），預覽內容與先前完全一致。資料夾篩選與釘選清單每次重新整理只讀一次。打字時若雜湊不會被用到（檔案超過大小上限、或關閉編輯追蹤與內容確認），就不再計算整篇雜湊。

## Unreleased — Performance, step 2 / 效能改善第二步

- The sort order is kept between refreshes. A refresh re-scores only the notes that a vault event or an activity record says changed, instead of sorting every note again; every note is still checked on the first refresh, after a folder is moved or deleted, on a manual refresh and at least every 30 seconds. In the benchmark a refresh with nothing changed drops from about 99 ms to under 1 ms on 100,000 notes, and a refresh after one edit from about 119 ms to about 9 ms. The first refresh after launch takes somewhat longer while the order is built (about 146 to 210 ms on 100,000 notes). A random test of 7,500 edits, renames, deletes, pins and folder filters compares the result with the full sort and finds no difference. In debug mode the plugin compares the two every 20 refreshes and reports any difference in the console.
- When settings, filters and layout are unchanged, a refresh redraws only the list and moves unchanged cards instead of drawing them again. After one edit in a 50-card list, about 72 page elements are created instead of about 700, image thumbnails are not reloaded, and the header, search box and filter panel stay as they are. A test compares the result with a fresh full draw after every step and checks that each card still opens its own note.
- Background refreshes after edits, saves and note switches wait until Obsidian is idle, for at most one second. A ReNotes tab that is hidden (another sidebar tab is showing, or the sidebar is collapsed) refreshes when it shows again instead of in the background. The refresh button and command always refresh at once.
- **繁體中文：**排序結果在重新整理之間保留，只重新計算有變動的筆記；第一次載入、資料夾移動或刪除、手動重新整理時，以及至少每 30 秒，仍會完整檢查全部筆記。測試中 10 萬篇時，沒有變動的重新整理約從 99ms 降到 1ms 以下，改一篇後約從 119ms 降到 9ms；啟動後第一次會稍慢（約 146ms 到 210ms）。設定、篩選和版面沒變時只重畫清單，沒變的卡片直接沿用，改一篇後新建的頁面元素約從 700 個降到 72 個，縮圖不會重新載入。編輯後的背景重新整理改在 Obsidian 閒置時進行，最多延後一秒；ReNotes 分頁看不到時（側欄切到別的分頁或收起），等再次顯示時才重新整理。重新整理按鈕和指令一律立即執行。

## 1.3.0 — Flexible layouts and smarter recent notes / 多種版面與近期筆記改進

- Release the four list layouts with separate desktop/mobile preferences: Classic cards, Compact list, Slim cards and Two-column wall. Desktop keeps Classic cards; mobile defaults to Slim cards. Choose Mobile layout → Classic cards to restore the previous appearance.
- Count Markdown body changes as effective edits by default, so automatic frontmatter rewrites do not move notes forward. An advanced setting includes frontmatter changes when needed.
- Add optional PDF, image, Bases, audio, video and custom-extension entries. Additional file types use metadata only and are not decoded as text.
- Add optional cross-device sorting history through per-device Markdown records in `ReNotes Sync/devices`, using the user's existing Vault sync service. It is off by default; recent-open history requires its own opt-in. Records contain paths, times and fingerprints, not note contents.
- Simplify settings into sections, add multiple file-type filters, and remember selected filters when enabled. Preserve existing settings and pins during layout migration.
- Keep the known limits: compact layouts omit linked-note chips and detailed Canvas statistics; Wall disables its drag handle. Earlier effective times already overwritten by older versions cannot be restored automatically, and files above the hash-size limit use mtime.
- **繁體中文：**正式推出四種清單版面，桌機與手機可分別設定；手機預設瘦身卡片，可選回經典卡片。有效編輯排序預設只計內文，避免其他外掛重寫屬性時讓筆記往前跳。可選擇額外檔案類型、多選並記住篩選；額外類型只讀基本資訊。跨裝置排序紀錄預設關閉，啟用後透過既有 Vault 同步服務交換路徑、時間與指紋，不含筆記全文；開啟紀錄需另行啟用。升級保留既有設定與釘選。

## 1.3.0-beta.1 — Four list layouts / 四種清單版面

- Add independent desktop/mobile radio-card selectors for Classic cards, Compact list, Slim cards, and Two-column wall; mobile also offers Follow desktop. Open views redraw immediately using their current items, without file reads.
- Desktop retains Classic cards by default; mobile defaults to Slim cards. Select Mobile layout → Classic cards to restore the previous appearance.
- Compact layouts share existing thumbnails, opening, selection, pins, menus, deletion and progressive rendering. Compact list has an expandable single-row search; Slim/Wall use inline search. Wall uses row-major equal-height grid rows, falls back to Slim below 300px and gains desktop auto-fill columns above 520px; its drag handle is disabled.
- v5→v6 adds only layout preference keys and the version marker, retaining existing settings and pins. Layouts use theme colors and relative UI font sizes. Density adjusts List/Slim vertical padding; the older mobile layout style remains Classic-only.
- **繁體中文：**新增經典卡片、緊湊清單、瘦身卡片、雙欄牆，桌機與手機分別設定並即時套用。手機預設瘦身卡片，桌機不變；在「手機版面」選回「經典卡片」即可恢復。牆模式依序由左至右排列，低於 300px 退回瘦身卡片，桌機超過 520px 增欄，停用拖曳把手。新版面省略連結晶片與詳細統計以維持精簡；相關開關及經典卡片功能保留。v5→v6 保留原設定與釘選。

## 1.2.4-beta.5 — Effective edits ignore frontmatter by default

- Effective edit sorting counts Markdown body changes by default. Automatic property rewrites by other plugins, including Canvas backup links, keep notes in place.
- Add **Count frontmatter changes as edits**, off by default, beside **Reset effective edit-time baseline** in advanced settings. Switching the setting preserves the current order.
- Migrate old full-file fingerprints on observation: retain the saved effective time when the legacy fingerprint matches; otherwise use current mtime. Invalidate older preview caches and retain both hashes for cache-hit consistency. Canvas fingerprints, other sorting modes, local editing, and sync schema 1 stay compatible.
- **Known limitation:** timestamps already advanced by an older version cannot be recovered automatically. Resetting the baseline uses current mtime, without restoring earlier times. Files above the configured hash-size limit still use mtime.
- **繁體中文：**預設只有內文改變才算有效編輯；其他外掛自動改屬性不會讓筆記跳到最前面。可在設定開啟「屬性（Frontmatter）變更也算編輯」，切換本身不重排。既有時間與快取相容遷移；已因舊版被抬到前面的筆記，其時間已記錄為新的 mtime，無法自動回溯。

## 1.2.3 — Obsidian review compatibility

- Remove unsupported CSS `display: contents` while preserving responsive cards and the date navigator.
- Hide the date popover without CSS `!important`.
- Update `manifest.json` description and release assets for community review.
- Add a GitHub Actions workflow to cryptographically attest release artifacts (`main.js`, `styles.css`, `manifest.json`).
- **繁體中文：**改善 Obsidian CSS 相容性、版本描述與發布檔案驗證；原有操作功能保留。

## v1.2.2 — English and Traditional Chinese / 雙語介面

- Automatically follows the Obsidian language or allows manual Traditional Chinese and English selection.
- Localizes sidebar controls, card metadata, date navigation, filtering, settings, most context-menu actions, dialogs, notices, and accessibility labels. A few secondary file-menu labels remain in Chinese.
- Formats English weekdays, month headings, note counts, and singular/plural labels.
- Adds four feature illustrations: Traditional Chinese and English sidebars, date navigation, and Canvas linked-document chips.
- **繁體中文：**新增介面語言設定與英文翻譯，補齊日期、選單、通知和設定介面；加入功能示範縮圖。

## v1.2.1 — Linked notes and Canvas only
- Show `.md` and `.canvas` links under Canvas cards; skip image and media attachments.
- Calculate `+N` only from eligible linked documents.
- Apply filtering to cached links consistently.

## v1.2.0 — A1 links and date navigation
- Add fine-outline linked-note chips below Canvas cards.
- Center the type icon and time beneath thumbnails.
- Add the date-jump menu with per-day counts and older dates by month.
- Highlight Yesterday in the date-group header.

## v1.1.4
- Preserve the original Canvas tab when opening a linked note.

## v1.1.3
- Fix four-square Canvas icon compatibility.

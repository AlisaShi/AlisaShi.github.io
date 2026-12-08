# Ruei-Han Shih 的 GitHub Pages 作品集

解壓縮後，直接用瀏覽器開啟 `index.html` 即可預覽。網站採用純 HTML 與 CSS，字體取自訪客的系統，兩張原創插畫均已內附。離線時也能閱讀內容、使用導覽與展開專案說明。

## 部署到 GitHub Pages

1. 在 GitHub 帳號 **AlisaShi** 下開啟或建立公開儲存庫 **alisashi.github.io**。
2. 將解壓後的 `index.html`、`style.css`、`assets/`、`.nojekyll` 和本說明放在 **main 分支根目錄**，提交變更。請保留檔名大小寫。若使用 macOS Finder，可按 Command + Shift + . 顯示隱藏的 `.nojekyll`。
3. 在儲存庫開啟 **Settings → Pages**，於 **Build and deployment** 選擇 **Deploy from a branch**，指定 **main** 和 **/ (root)**，再按 **Save**。
4. 在 **Actions** 查看 Pages 部署結果。成功後，於 **Settings → Pages → Visit site** 開啟網站。使用上述儲存庫名稱時，網址為 `https://alisashi.github.io/`。

每次提交至選定分支，Pages 都會重新部署。若使用其他儲存庫名稱，請以 Pages 顯示的專案網址為準。網站內部連結均使用相對路徑。若首頁出現 404，先確認 `index.html` 位於所選分支根目錄，沒有多包一層資料夾。[GitHub Pages 官方設定說明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 修改文字與版面

- **首頁與專案**：在 `index.html` 搜尋對應的英文標題。每個專案的延伸說明都在 `<details>` 內，`<summary>` 是點選展開的標籤。
- **經歷與獎項**：搜尋 `id="experience"` 和 `id="awards"`。職務或任期異動時，一併更新日期與內容。
- **聯絡方式**：頁尾目前連到 GitHub 個人檔案。若要公開其他聯絡管道，可在 `id="contact"` 的區塊新增連結。
- **設計**：`style.css` 頂端的 `:root` 定義象牙白底色、森林綠文字、鼠尾草綠與字體。頁面在窄螢幕會切換為單欄，沿用原生可用鍵盤操作的導覽及展開元件。

## 放入個人照片

首頁的「Ridge lines」是原創山稜插畫。`assets/sound-lines.png` 則是專題旁的抽象聲線插畫。兩者都是裝飾圖像。

1. 將自己的照片存為 `assets/portrait.jpg`。
2. 在 `index.html` 搜尋 `<!-- PHOTO:`，把圖片的 `src` 改為 `assets/portrait.jpg`，並將 `width` 與 `height` 改為實際像素尺寸，`alt` 改為貼近照片內容的簡短描述。
3. 一併更新 `figcaption` 的作品名與類型，或移除整個 `figcaption`。手機版使用橫幅裁切，請在 `style.css` 的 `.mat img` 中調整 `object-position`，讓臉部保持完整。

## 加入正式 CV

將準備公開的 PDF 存為 `assets/Ruei-Han-Shih-CV.pdf`，接著在 `index.html` 搜尋 `<!-- CV:`，在該處換上以下連結。上傳 PDF 與 HTML 後即可使用。

```html
<a class="button light" href="assets/Ruei-Han-Shih-CV.pdf" download>Download CV (PDF)</a>
```

## 發布前快速查看

以手機及桌面大小開啟首頁，確認姓名、導覽與圖片排版。按 Tab 可到達「Skip to content」，在專案展開標籤上按 Enter 可切換內容。點選頁尾 GitHub 與專題原始碼連結確認目的地。新增 CV 後，也請開啟下載檔確認版本。

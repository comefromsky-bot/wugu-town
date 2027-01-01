# 霧谷茶湯

療癒的 3D 蓋城沙盒遊戲，共六個世界。純靜態網頁，不需要安裝或編譯。

## 放上 GitHub Pages

1. 在 GitHub 建立一個公開（Public）儲存庫。
2. 按 Add file → Upload files，把這個資料夾「裡面」的全部內容拖進去（包含 `trees` 資料夾），按 Commit changes。`index.html` 要在最外層。
3. 到 Settings → Pages，Source 選 Deploy from a branch，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等一兩分鐘，同一頁會出現網址。

## 放上 Render

1. 先完成上面的步驟 1、2。
2. 在 Render 按 New → Static Site，選這個儲存庫。
3. Build Command 留空，Publish Directory 填 `.`，按建立。

## 在自己電腦試玩

直接點開 `index.html` 時，部分樹木不會出現。請在這個資料夾執行 `python -m http.server 8000`，再開 http://localhost:8000 。

## 存檔

小鎮存在玩家自己的瀏覽器裡。換裝置、換瀏覽器或清除網站資料後不會保留。

## 分享小鎮

按右上角的分享圖示會產生連結，小鎮的樣子就存在連結裡，不需要伺服器。打開的人可以參觀，也可以帶回去改造。

## 授權

部分樹種以 ProcThreeTree（MIT 授權）產生，授權全文見 `LICENSE-ProcThreeTree.txt`，請保留這個檔案。3D 引擎使用 three.js（MIT 授權），由 jsDelivr 載入。

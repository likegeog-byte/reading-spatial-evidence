# 馬太鞍溪災害因果鏈互動遊戲

這是一個純 HTML/CSS/JavaScript 的單頁互動教材，不需要安裝套件或資料庫，可直接部署到 GitHub Pages。

## 使用方式

1. 建立新的 GitHub repository。
2. 上傳 `index.html`。
3. 到 **Settings → Pages**。
4. 在 **Build and deployment** 選擇：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. 儲存後等待 GitHub 產生網址。

## 教學設計

學生將九張事件卡依序排列：

崩塌 → 堰塞湖 → 豪雨 → 溢流 → 土砂下移 → 河道改變 → 道路中斷 → 聚落受災

完成後可延伸追問：

- 哪些項目是災害形成的原因？
- 哪些項目是災害造成的結果？
- 每一個箭頭可以由哪一組的空間證據支持？
- 「土地利用改變」是否只有一個合理位置？
- 道路中斷與聚落受災之間，是否可能互相放大風險？

## 修改事件順序

在 `index.html` 中找到：

```javascript
const correctOrder = [
  "豪雨",
  ...
];
```

直接修改文字與順序即可。

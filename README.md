# 今天吃什麼

不知道要吃什麼的時候，設定願意走多遠，讓地圖幫你隨機抽一家。

**開啟網頁：<https://bobson427.github.io/eat-today/>**

預設起點是國立臺北大學三峽校區，手機和電腦都能用，不需要安裝或註冊。

## 使用方式

1. 選擇願意走的距離：300、500、800、1000 公尺或不限。
2. 需要的話，更換起點，或篩選類別和價位。
3. 按「開始」，圖釘會在符合條件的店家之間跳動。
4. 按「停止」，減速後停下的就是今天要吃的店，可直接開啟 Google 地圖導航。

每家店被抽中的機率相同。有填公休日的店，公休當天不會被抽到。

## 新增自己的店家

到「店家管理」，有三種方式：

- **從附近店家挑選**：依目前選的步行距離列出附近店家（選「不限」時為 2 公里內），勾選後一次加入。飲料店和咖啡店預設不顯示，可自行打開。
- **自己標位置新增**：清單上找不到的店，在全螢幕地圖上移動地圖，把圖釘對準店家。
- **匯入 CSV、GeoJSON**：適合一次加入很多店。

附近店家的資料來自 OpenStreetMap，可能有已歇業或漏掉的店，也沒有公休日和營業時間，加入後可自行補上。

新增、修改或刪除的店家只存在自己的瀏覽器，其他人看不到。清除瀏覽資料前，請先匯出 GeoJSON 備份。

## 距離怎麼算

- 步行距離 = 直線距離 × 1.3
- 步行時間以每分鐘 80 公尺計算

這是估算值，沒有依照實際道路計算，確切路線請以導航為準。

## 更新共用店家（維護者）

1. 在網頁上新增、修改或刪除店家。
2. 按「匯出 GeoJSON」，下載 `stores.geojson`。
3. 上傳到這個 repository，覆蓋原本的檔案。

| 檔案 | 用途 |
|---|---|
| `index.html` | 網頁本身 |
| `stores.geojson` | 大家共用的店家清單 |
| `TUTORIAL.md` | 圖磚教學 |
| `tile-pyramid.svg`、`raster-vs-vector.svg` | 教學用圖 |

## 了解背後的地圖技術

[認識圖磚：WMTS、XYZ 與向量圖磚](TUTORIAL.md)，用這個網頁當例子，適合修過基礎 GIS 的大學生。

## 資料來源與使用套件

- 附近店家：[OpenStreetMap](https://www.openstreetmap.org/copyright)，經由 OpenFreeMap 提供
- 底圖：內政部國土測繪中心、[OpenFreeMap](https://openfreemap.org)（© OpenMapTiles，資料來自 [OpenStreetMap](https://www.openstreetmap.org/copyright)）
- 地圖套件：[Leaflet](https://leafletjs.com)、[MapLibre GL JS](https://maplibre.org)

店家資訊由維護者自行整理，可能與現況不同，前往前請先確認營業時間。

## 製作說明

本專案的功能構想由作者決定，網頁程式、教學文件與圖解由生成式 AI（Anthropic Claude）協助產製。內容如有錯誤，歡迎透過 Issues 回報。

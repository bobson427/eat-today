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

到「店家管理」按「點地圖新增店家」，或匯入 CSV、GeoJSON。

你新增、修改或刪除的店家只存在自己的瀏覽器，其他人看不到。清除瀏覽資料前，請先匯出 GeoJSON 備份。

## 資料來源與使用套件

- 底圖：內政部國土測繪中心、[OpenFreeMap](https://openfreemap.org)（© OpenMapTiles，資料來自 [OpenStreetMap](https://www.openstreetmap.org/copyright)）
- 地圖套件：[Leaflet](https://leafletjs.com)、[MapLibre GL JS](https://maplibre.org)

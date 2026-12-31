# 網頁電車模擬器

[![從空中俯瞰模擬器裡的關渡大橋](images/share.jpg)](https://pondahai.github.io/tamsui-line-sim/)

用瀏覽器駕駛列車,從**民權西路站**開到**淡水站**,改開**淡海輕軌**到崁頂與漁人碼頭,或搭輕軌走進 **1904 年的淡水**。不用安裝任何東西。

**▶ 開始駕駛**

- **捷運淡水線:<https://pondahai.github.io/tamsui-line-sim/>**
- **淡海輕軌:<https://pondahai.github.io/tamsui-line-sim/danhai/>**
- **淡海輕軌走進 1904 年的淡水:<https://pondahai.github.io/tamsui-line-sim/tamsui1904/>**

三條路線各是一頁,按「選站」(或 T 鍵)可以在最上面切換。

網址可以直接指定從哪一站開始,在後面加 `?station=站名`;要選方向再加 `&to=終點站名`:

- [從沙崙站開往淡水漁人碼頭站](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙)
- [從沙崙站開往濱海沙崙站](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙&to=濱海沙崙)
- [從關渡站開往淡水站](https://pondahai.github.io/tamsui-line-sim/?station=關渡)

> 第一次開啟,淡水線下載約 8 MB、淡海輕軌約 4 MB 後就能開車,1904 年的淡水全部約 6.5 MB;其餘路段、聲音與小地圖接著在背景載入(全部約 25 MB、12 MB)。網路太慢時,列車會在還沒載好的路段前自動停下。建議用電腦版 Chrome、Edge、Firefox 或 Safari。有聲音,按「開始」後播放。

這條路線的沿線場景,由 AI 助理 **Claude**(Anthropic)操作作者自製的場景編輯工具做成。作者決定方向、試玩、指出哪裡不像,Claude 查資料、擺放物件、畫貼圖,再檢查與修正。

## 捷運淡水線

- **主線可以來回:** 民權西路站 → 淡水站,約 19.1 公里;回程按「選站」(或 T 鍵)選「淡水站 → 民權西路站」底下的車站。
- **新北投支線可以來回:** 按「選站」(或 T 鍵)選北投站或新北投站,就能開往新北投,再開回北投。
- **共 16 站:** 民權西路、圓山、劍潭、士林、芝山、明德、石牌、唭哩岸、奇岩、北投、復興崗、忠義、關渡、竹圍、紅樹林、淡水。
- **到了路線終點:** 列車會自動停下。放開「加速」再按一次,才會駛入下一條路線。畫面上的總里程約 41.9 公里,是兩條主線軌道、支線來回和石牌的短側線加起來的長度。

沿途看得到的東西:

- 民權西路站出發後由地下爬上高架
- 圓山的花博公園,還有舊兒童樂園的摩天輪與旋轉木馬
- 基隆河沿岸、承德橋,以及 1933 年的明治橋(實際上已在 2002 到 2003 年拆除,這裡依老照片重建)
- 圓山大飯店、劍潭山與登山口旁的福正宮
- 劍潭站旁的臺北表演藝術中心
- 士林橋與圓山一帶的高速公路
- 北投機廠
- 關渡大橋、關渡隧道與山
- 淡水河岸的紅樹林
- 紅樹林站旁的淡海輕軌車站與高架橋,還有依山而建的社區
- 遠方的大屯山與觀音山;天空在北投站、關渡隧道和紅樹林站附近各換一次
- 淡水站旁的殼牌倉庫
- 淡水站的紅磚站體、紅瓦屋頂與路線終點

| | |
| --- | --- |
| ![圓山舊兒童樂園的摩天輪](images/ferris-wheel.jpg)<br>圓山舊兒童樂園的摩天輪 | ![重建的明治橋,橫跨基隆河](images/meiji-bridge.jpg)<br>重建的明治橋,橫跨基隆河 |
| ![劍潭山上的圓山大飯店](images/grand-hotel.jpg)<br>劍潭山上的圓山大飯店 | ![劍潭山登山口旁的福正宮](images/fuzheng-temple.jpg)<br>劍潭山登山口旁的福正宮 |
| ![劍潭站旁的臺北表演藝術中心](images/tpac.jpg)<br>劍潭站旁的臺北表演藝術中心 | ![關渡站月台](images/guandu-station.jpg)<br>關渡站月台 |
| ![過了關渡隧道,從列車上看關渡大橋](images/guandu-bridge.jpg)<br>過了關渡隧道,從列車上看關渡大橋 | ![紅樹林站外的淡海輕軌高架橋](images/hongshulin-lrt.jpg)<br>紅樹林站外的淡海輕軌高架橋 |
| ![淡水站旁的殼牌倉庫](images/shell-warehouse.jpg)<br>淡水站旁的殼牌倉庫 | ![終點淡水站](images/tamsui-station.jpg)<br>終點淡水站 |

## 淡海輕軌

- **綠山線:** 紅樹林站 → 崁頂站,共 11 站,可以來回。
- **藍海線:** 濱海沙崙站 → 台北海洋大學站 → 沙崙站 → 淡水漁人碼頭站,可以來回。這條線是日落時分,夕陽在出海口方向。
- 四段路線之間用「選站」切換;開到一段的終點時,放開「加速」再按一次,也會駛入下一段。

### 特色景色

里程是畫面左上角顯示的數字。

| 景色 | 在哪裡看 |
| --- | --- |
| **淡江大橋** | 單塔斜張橋,橫跨淡水河口。過藍海橋時(約 15.9 公里)往左前方看,之後到漁人碼頭站前也斷續看得到橋塔 |
| **橋梁管理中心** | 淡江大橋淡水端、匝道環繞的圓形建築,屋頂呈 C 形並鋪太陽能板。約 16.9 公里、轉彎進漁人碼頭站前,在正前方的匝道後面;按 Z 用望遠看比較清楚 |
| **藍海橋與出海口** | 輕軌跨過公司田溪出海口的白色拱橋,約 15.8 到 15.9 公里;橋下是沙灘與溪口 |
| **情人塔與福容飯店** | 過藍海橋時在左前方;快到漁人碼頭站時(約 17.0 公里)塔在右前方 |
| **漁人碼頭與情人橋** | 港池、遊艇、木棧道和白色斜張人行橋,在終點站西邊,行駛時大多被房屋擋住 |
| **淡海機廠** | 崁頂站旁的廠房、停車軌道與停放的輕軌列車 |
| **高架段** | 紅樹林站到濱海義山站之間的高架橋與車站,起點旁邊就是捷運淡水線 |

**▶ 直接開始看夕陽:**[從台北海洋大學站出發,過藍海橋看淡江大橋](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學),或[從沙崙站出發,開往漁人碼頭](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙)。點下面的黃昏截圖也可以。

| | |
| --- | --- |
| [![淡水漁人碼頭、福容飯店、情人塔與遠方的淡江大橋](images/fishermans-wharf.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙)<br>淡水漁人碼頭、福容飯店、情人塔與遠方的淡江大橋<br>[▶ 從沙崙站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙) | [![夕陽下的淡江大橋](images/danjiang-bridge.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學)<br>夕陽下的淡江大橋<br>[▶ 從台北海洋大學站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學) |
| [![漁人碼頭的情人橋與夕陽](images/lovers-bridge.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙)<br>漁人碼頭的情人橋與夕陽<br>[▶ 從沙崙站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙) | [![情人塔與福容飯店](images/lovers-tower.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙)<br>情人塔與福容飯店<br>[▶ 從沙崙站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙) |
| [![藍海橋、公司田溪與遠方的出海口](images/lanhai-estuary.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學)<br>藍海橋、公司田溪與遠方的出海口<br>[▶ 從台北海洋大學站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學) | [![從列車上看藍海橋](images/lanhai-bridge.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學)<br>從列車上看藍海橋<br>[▶ 從台北海洋大學站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=台北海洋大學) |
| [![淡海機廠](images/danhai-depot.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=崁頂)<br>淡海機廠<br>[▶ 從崁頂站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=崁頂) | [![淡水行政中心站前的高架段](images/danhai-station.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=新市一路)<br>淡水行政中心站前的高架段<br>[▶ 從新市一路站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=新市一路) |
| [![淡江大橋旁的橋梁管理中心](images/danjiang-centre.jpg)](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙)<br>橋梁管理中心與淡江大橋<br>[▶ 從沙崙站出發](https://pondahai.github.io/tamsui-line-sim/danhai/?station=沙崙) | |

部分截圖是把鏡頭移到車外拍的,行駛時只能從列車上看。

## 淡海輕軌走進 1904 年的淡水

假想的旅程:軌道照規劃中的淡海輕軌二期(淡水站到漁人碼頭,約 3.5 公里),沿途的地形、河岸、街道和樹林則依 1904 年《臺灣堡圖》重建。軌道落在當年水面上的地方就架橋。

- **去程是夕陽,回程是晴天:** 淡水站 → 淡水漁人碼頭站是黃昏,反方向是白天。
- **站名括號裡是舊地名或地貌**,例如「觀潮廣場(滬尾街)」。
- **看得到的東西:** 河上的戎克船與篷船、滬尾街的連棟街屋、福佑宮、滬尾偕醫館、小白宮、馬偕故居、紅毛城與領事官邸、海關碼頭,還有遠處的觀音山。
- **刻意保留的現代元素:** 輕軌車站、捷運淡水站、淡江大橋與漁人碼頭。

| | |
| --- | --- |
| [![夕陽下的淡水河、戎克船與遠方的淡江大橋](images/tamsui1904-boats.jpg)](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=輕軌淡水（淡水驛）&to=淡水漁人碼頭（沙丘）)<br>夕陽下的淡水河與戎克船<br>[▶ 從淡水站出發](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=輕軌淡水（淡水驛）&to=淡水漁人碼頭（沙丘）) | [![滬尾街的連棟街屋](images/tamsui1904-street.jpg)](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=觀潮廣場（滬尾街）)<br>滬尾街的連棟街屋<br>[▶ 從觀潮廣場站出發](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=觀潮廣場（滬尾街）) |
| [![從列車上看紅毛城與領事官邸](images/tamsui1904-fort.jpg)](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=V24（油車口）)<br>紅毛城與領事官邸<br>[▶ 從 V24 站出發](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=V24（油車口）) | [![從軌道上看福佑宮](images/tamsui1904-temple.jpg)](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=觀潮廣場（滬尾街）)<br>福佑宮<br>[▶ 從觀潮廣場站出發](https://pondahai.github.io/tamsui-line-sim/tamsui1904/?station=觀潮廣場（滬尾街）) |

## 操作

| 操作 | 功能 |
| --- | --- |
| W / ↑ | 加速(或按住畫面上的「加速」) |
| S / ↓ | 煞車(或按住畫面上的「煞車」) |
| X | 倒車(或按住畫面上的「倒車」),行進中會先煞停,最高時速 25 公里 |
| N / P | 跳到下一站 / 上一站 |
| T | 選擇車站,或切換到其他路線(或按畫面上的「選站」) |
| 點一下畫面 | 鎖定滑鼠,移動即可轉頭;Esc 解除 |
| 觸控拖曳 | 轉頭看四周 |
| 滾輪 | 微調車速,可倒車 |
| V | 看前方 |
| Z | 望遠:3 倍、8 倍、恢復原狀 |
| M | 開關小地圖(不受 H 影響) |
| H | 切換按鈕與車速:都顯示、只留速度與站名、都隱藏;觸控按「隱藏」,之後點一下畫面切換 |
| Page Up / Page Down | 放大 / 縮小小地圖 |
| F | 開關光影(陰影與霧),跑不順時可以關掉 |
| O | 開關聲音 |
| C | 顯示/隱藏車廂 |
| R | 回到起點 |
| L | 切換到終點後是否從頭繼續 |

## 這是怎麼做出來的

網頁是成品,原稿和工具都在 [train_sim](https://github.com/pondahai/train_sim)。那是作者用 Python 寫的專案,起點是想試試看用 AI 寫程式,早期大多以 Gemini 2.5 Pro 協助完成。

```
場景文字檔(.txt)→ 場景編輯器與桌面版試玩 → 匯出網頁 → 這個網頁
```

### 場景檔

整條路線是一份純文字檔,一行一個指令。軌道只有直線和彎道;景物由方塊、圓柱、球體、屋頂、樹、山丘和地形面組成:

```
straight 100
curve 300 25
building 30 -7 40 0 0 0 20 24 16.5 沿線/公寓_米白.png 0 0 0 2 12 15
tree 20 0 5 8
import 關渡站.txt
```

沒有匯入任何現成的 3D 模型。車站、大橋、道路、隧道都是用這些基本形狀加上貼圖拼出來的,目前約有 10 萬個。車站、關渡大橋、北投機廠等各自是獨立的場景檔,再匯入主場景。

### 場景編輯器

以 PyQt5 製作的桌面程式,分成三個區塊:

- **指令表格:** 直接改每一行的參數,欄位名稱會隨指令變換,可多行複製、貼上。
- **2D 小地圖:** 把軌道與物件疊在地圖上,選到的那一行會標示出來。
- **3D 預覽:** 用鍵盤和滑鼠自由飛行,查看修改結果。

編輯器還能用經緯度對齊真實位置,從 OpenStreetMap 產生底圖和建物,並把路線匯出成網頁。

### 模擬器

- **桌面版:** Python、Pygame、PyOpenGL,用來快速試玩、確認結果。
- **網頁版(就是這裡):** Three.js 與 WebGL 2。程式在網頁檔裡,場景與貼圖資料放在 `data/`。比桌面版多了太陽陰影、遠景霧和跳站功能。

行駛只有加速、煞車和自然減速。沒有號誌、時刻表、車門、乘客和其他列車,也沒有駕駛艙。

除了岔軌聲剪自真實錄音,其他聲音都由程式合成。列車有滾動、馬達和煞車聲,壓過岔軌時有喀噠聲,沿線有月台、車流、鳥鳴和河水聲。馬達聲仿西門子 GTO 變頻器,起步時會唱出一串上升的音階;真實的淡水線列車不一定是這種聲音。

### Claude 做了什麼

Claude 不是在編輯器裡用滑鼠一個個擺,而是寫程式產生場景檔,再用這套工具檢查:

1. **找資料:** 從 OpenStreetMap 取得軌道線形、建物輪廓與樓層、道路和車站出口位置,山坡與遠山輪廓參考 NASA SRTM 高程,外觀對照公開照片。
2. **產生場景:** 把經緯度換成場景座標,產生車站、橋梁、道路、房屋、山和樹,貼圖也用程式畫。
3. **檢查:** 用命令列工具找出擋到列車的物件和缺少的貼圖,再從指定位置截圖查看。
4. **修正:** 依作者試玩後的意見修改,例如「車站沒有出入口」、「橋柱懸空」、「大橋旁的山應該更近」。

民權西路站到劍潭站一帶保留了作者原本手工製作的模型,Claude 在上面修補。除了場景,Claude 也參與了網頁匯出、陰影與霧、跳站功能、聲音系統和效能改善。

產生場景的程式放在 [`tools/scene_gen`](https://github.com/pondahai/train_sim/tree/main/tools/scene_gen)。

## 和真實的差別

這是「看得出是哪裡」的示意場景,不是精確模型,請不要拿來當導航或工程參考。

- 做法是「車站有細節,沿路大概就好」。軌道與車站位置依 OpenStreetMap 定位,各站間距與真實大致相符。
- 許多房屋的高度是估計的,外牆貼圖是示意,不代表真實外觀。
- 車站內部、橋梁高度和部分道路標線是示意。
- 明治橋放在現在中山橋的位置,各拱跨距與高度是依老照片估計的。
- 淡水線那一頁的淡海輕軌只有紅樹林站一帶的車站與高架橋,沒有列車;完整路線在淡海輕軌那一頁。
- 1904 年的淡水是示意的復原:街區、道路、河岸與樹林的範圍依堡圖,對準誤差約 10 到 35 公尺;街屋、洋樓與船的造型參考當時前後的老照片,每一棟的位置、數量與尺寸是示意。V24 以西的線形與車站位置是推定,不是官方定案。
- 淡海輕軌的線形與站名依實際路線;橋梁與房屋的高度、漁人碼頭的船和車多為估計。

## 瀏覽器需求

- Chrome 80、Safari 16.4、Firefox 113 或更新的版本,並支援 WebGL 2。
- 介面支援觸控,但尚未在手機上完整測試。

## 資料來源與聲明

- 地圖資料 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright),採 ODbL 授權。
- 高程資料:NASA SRTM(公有領域)。
- 淡水老街的房屋位置與高度、淡水站周圍的高程:內政部[國土測繪中心](https://www.nlsc.gov.tw/)(三維建物模型、等高線、正射影像)。
- 1904 年的地形與街區:依中央研究院數位化的《臺灣堡圖》描繪;建物與船的造型參考國立臺灣大學圖書館「臺灣舊照片資料庫」等老照片。原圖與照片都沒有放進網頁。
- 3D 函式庫:[Three.js](https://threejs.org/)(MIT 授權,全文見 [three.LICENSE](three.LICENSE))。
- 岔軌聲:剪自 InspectorJ 的 [Train, Accelerating Away, Clip Clop, A.wav](https://freesound.org/people/InspectorJ/sounds/410738/),採 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權;已剪成單一次撞擊、轉為單聲道並調整音量。
- 本專案是個人作品,與臺北捷運公司、新北捷運公司及其他單位無關,也未經其授權或認可。站名與標誌屬於各自的權利人。

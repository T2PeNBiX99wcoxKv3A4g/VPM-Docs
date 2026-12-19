# MAEX Icon Generator Target

**Add Component &gt; Modular Avatar EX &gt; MAEX Icon Generator Target**

這是僅限編輯器的輔助元件，會把另一個產生器產生的圖示指派到其所在 GameObject 上的 Menu Item。它不會算繪任何東西，也沒有自己的設定卡片。

| 欄位 | 說明 |
| --- | --- |
| **Icon Generator** | 來源產生器。接受 `MAEX Icon Generator` 或 `MAEX Icon Generator Of Reference`。 |

此元件需要在同一個 GameObject 上有 **Modular Avatar Menu Item**；否則檢視器會顯示 **「找不到 MA Menu Item 元件。」**。當物件在場景中處於啟用狀態時，只要兩者不同，編輯器就會把來源產生器目前的 **Icon** 貼圖複製到此物件 Menu Item 的 **PortableControl.Icon**。這讓一個產生的圖示可以供多個選單項目共用，而不必複製產生器；複製的指派會儲存在 Menu Item 上。

![MAEX Icon Generator Target 檢視器](/modular-avatar-extensions/icon-generator-target.png)

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)
- [MAEX Icon Generator](./Icon-Generator.md)
- [MAEX Icon Generator Of Reference](./Icon-Generator-Of-Reference.md)
- [MAEX Extra Data - With Shape Key](./Extra-Data-With-Shape-Key.md)

# Animator 參數曲線

**Animator Parameter Curves** 會編輯儲存在 `AnimationClip` 中的根 Animator 參數曲線。Unity 的 Animation 視窗官方只開放 Float 參數，因此這個視窗讓新增與編輯這些曲線變得更直接。

從以下位置開啟：

- **Tools &gt; YKYToolkit &gt; Animator Parameter Curves**
- Animation 視窗分頁右鍵選單：**YKY Toolkit &gt; Animator Parameter Curves...**
- **Assets &gt; YKYToolkit &gt; Edit Animator Parameter Curves...**

![Animator Parameter Curves 視窗](/yky-toolkit/animator-parameter-curves.png)

## 編輯曲線與關鍵影格

- 選擇 **Animation Clip** 與 **Animator Controller**。曲線會寫入根 `Animator` 組件；Float 參數是官方支援的類型。
- **Existing Animator Parameter Curves** 會列出每個參數及其所有關鍵影格。點擊資料列即可選取該參數；× 按鈕會移除曲線。
- 選取的參數名稱會顯示在編輯器卡片頂端，接著是控制器參數選擇器與名稱欄位，並附有 Float／非 Float 提示。
- 在加入關鍵影格之前設定 **Frame**、**Value** 與 **Step key (constant)**；**Add / Update Key** 會在該影格寫入。**Set Whole Clip** 會把整段 clip 設為該值。
- **Keys of &lt;Parameter&gt;** 會列出每個關鍵影格及其影格／時間，以及可編輯的 **Value** 欄位。變更值後按 Enter 或離開欄位即可更新曲線；× 按鈕會移除該關鍵影格。
- 視窗開啟期間會自行重新整理：0.2 秒的輪詢，加上 Undo/Redo、專案變更與焦點事件，會在曲線、關鍵影格與控制器參數於他處被編輯時保持最新。

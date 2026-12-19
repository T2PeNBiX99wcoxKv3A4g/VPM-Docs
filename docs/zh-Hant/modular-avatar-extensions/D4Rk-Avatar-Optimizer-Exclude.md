# MAEX d4rk Avatar Optimizer Exclude

![MAEX d4rk Avatar Optimizer Exclude 檢視器](/modular-avatar-extensions/d4rk-avatar-optimizer-exclude.png)

**Add Component &gt; Modular Avatar EX &gt; MAEX d4rk Avatar Optimizer Exclude** 會標記所在的物件，讓 d4rk Avatar Optimizer 不要最佳化它。只有當專案中安裝 d4rk Avatar Optimizer 套件（`d4rkpl4y3r.d4rkavataroptimizer`，定義 `MAEX_D4RK_AVATAR_OPTIMIZER`）時，元件、其檢視器與修補程式才會被編譯。元件沒有設定。

其檢視器只顯示一個資訊方塊：

> 此物件會從 d4rk Avatar Optimizer 中排除。

## 排除的運作方式

- 套件透過 Harmony 修補載入器 `Loader`（限定名稱 `io.github.ykysnk.modular-avatar-extensions.patches`，顯示名稱 **Modular Avatar Extensions Patches**）註冊 Harmony 修補 `D4RkAvatarOptimizerPatches`。只有在定義 `MAEX_D4RK_AVATAR_OPTIMIZER` 時才會載入此修補。
- 修補程式會前綴 `d4rkAvatarOptimizer.GetAllExcludedTransforms`。如果最佳化器快取的排除集合（其 `cache_GetAllExcludedTransforms` 欄位）已存在，修補程式會傳回該快取。否則它會透過反向修補呼叫原始方法，然後在最佳化器的 Transform 下尋找每個 `ModularAvatarExtensionsD4RkAvatarOptimizerExclude`（包括未啟用物件），並在傳回前把每個元件的 `Transform` 及其所有子孫加入排除集合。
- 因為標記物件的每個子孫也會被加入，把元件放在想保留的最高物件上，就會排除該物件及其下方的一切。
- 與本頁其他元件不同，`ModularAvatarExtensionsD4RkAvatarOptimizerExclude` 覆寫 `DontDestroyOnBuild` 傳回 `true`，因此套件在建置最後的清理步驟不會移除它。

## 參見

- [概觀](./Overview.md)
- [安裝](./Installation.md)

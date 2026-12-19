# Constraint Disabler

**MAEX Constraint Disabler** 會在編輯時關閉約束，並在建置期間重新開啟，因此約束在編輯器中不會移動物件，但在建置後的虛擬形象中仍會運作。

以 **Add Component &gt; Modular Avatar EX &gt; MAEX Constraint Disabler** 新增。選單項目 **GameObject &gt; Modular Avatar EX &gt; Add Constraint Disabler** 會為選取 GameObject 及其子物件上找到的每個約束新增一個，略過已經有的物件；沒有約束或全部都已涵蓋時會顯示對話框。

![MAEX Constraint Disabler 檢視器](/modular-avatar-extensions/constraint-disabler.png)

在 **Settings** 底下：

| 欄位 | 預設值 | 說明 |
|-------|---------|-------------|
| **Constraint** | 自動填入 | 要停用的約束元件。若為空，元件驗證時會選取同一 GameObject 上的第一個約束。 |
| **Is Active** | 開啟 | 關閉時，停用器不執行任何動作，並在建置中保留約束在編輯器中的設定。 |

資訊方塊顯示：*約束會在建置前停用，並在建置期間再次啟用。*

**編輯器行為**

當元件在非播放模式下驗證或編輯且 **Is Active** 開啟時，它會停用目標約束：VRChat 約束的 `IsActive` 設為 false、此套件約束包裝器的 `isActive` 設為 false，而 Unity 約束的 `constraintActive` 屬性設為 false。這會阻止約束在虛擬形象組裝期間求解並寫入 transform。欄位接受 **Constraint** 元件，若指派的元件不受支援，會顯示驗證錯誤 **The target component is not a constraint component**；當有效的約束位於同一 GameObject 且是該處唯一的約束時，欄位會隱藏。

**建置行為**

`ConstraintDisablerPass` 在 **Generating** 階段執行，僅限 VRChat 虛擬形象，且在約束包裝器轉換之前。

- **Is Active** 關閉的停用器會被略過。
- 缺少目標會回報錯誤 **Constraint Not Found**（*找不到約束元件。*）。
- VRChat 約束以 `IsActive = true` 啟用、套件約束包裝器以 `isActive = true` 啟用、Unity 約束透過其啟用屬性以 `constraintActive = true` 啟用。
- 任何其他元件類型會回報 **Unknown Constraint Type**（*目標元件不是約束元件。*）。

由於該流程在轉換流程之前執行，在此還原的包裝器會在建置後的虛擬形象中成為啟用的約束。

## 另請參閱

- [概觀](./Overview.md)
- [安裝](./Installation.md)

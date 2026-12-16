# Animator パラメーターカーブ

**Animator Parameter Curves** は `AnimationClip` に保存されたルートの Animator パラメーターカーブを編集します。Unity の Animation ウィンドウは公式には Float パラメーターしか扱えないため、このウィンドウではそうしたカーブの追加と編集を直接行えます。

次の場所から開きます:

- **Tools &gt; YKYToolkit &gt; Animator Parameter Curves**
- Animation ウィンドウのタブのコンテキストメニュー: **YKY Toolkit &gt; Animator Parameter Curves...**
- **Assets &gt; YKYToolkit &gt; Edit Animator Parameter Curves...**

![Animator Parameter Curves ウィンドウ](/yky-toolkit/animator-parameter-curves.png)

## カーブとキーの編集

- **アニメーションクリップ** と **Animator Controller** を選びます。カーブはルートの `Animator` コンポーネントに書き込まれ、公式に対応する型は Float パラメーターです。
- **既存の Animator パラメーターカーブ** は各パラメーターをすべてのキーフレーム付きで一覧します。行をクリックするとそのパラメーターを選択し、× ボタンでカーブを削除します。
- 選択したパラメーター名は編集カードの先頭に表示され、その後にコントローラーのパラメーター選択と名前フィールドが続き、Float / Float 以外のヒントが表示されます。
- キーを追加する前に **フレーム**、**値**、**ステップキー（一定）** を設定します。**キーを追加・更新** でそのフレームに書き込まれます。**クリップ全体に設定** はクリップ全体をその値にします。
- **&lt;パラメーター&gt; のキー** はすべてのキーをそのフレーム/時刻と編集可能な **値** フィールド付きで一覧します。値を変更して Enter を押すかフィールドを離れるとカーブが更新され、× ボタンでそのキーを削除します。
- ウィンドウは開いている間、自動で更新されます。0.2 秒ごとのポーリングと Undo/Redo、プロジェクトの変更、フォーカスのイベントにより、カーブ、キー、コントローラーのパラメーターが別の場所で編集されても最新の状態に保たれます。

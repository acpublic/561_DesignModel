# アーキテクチャパターン
- https://qiita.com/H_Stephen/items/a8a982ab7b6a388742b6
- https://qiita.com/shinkuFencer/items/f2651073fb71416b6cd7
## 登場人物
### View
1. 画面に出す（表示する）
2. 操作を受け取る（クリック、入力など）
3. 見た目を更新する（一覧の差し替え、活性/非活性など）
### Model
1. 業務データと状態（「何を扱っているか」の中身）
2. ルールや計算（値の作り方、判定のしかた）
3. 画面の都合ではなく、業務として意味が通る形を優先する
### Controller / Presenter / ViewModel
1. ViewとModelの間で、つなぎ方を決める役
2. 3つとも “間に立つ” 点は似ているが、次の2つで違いが出る
- どこから処理が始まるか（要求なのか、イベントなのか、状態更新なのか）
- 状態をどこに置くか（画面側なのか、間の役なのか、別の層なのか）

## MVC
### イメージ
- View <--> Controller <--> Model
- Viewで使用するデータは、Viewで加工する

## MVP
### イメージ
- View <--> Presenter <--> Model
- Viewで使用するデータをPresenterで加工する

## MVVM
### イメージ
- View <--> Binding <--> ViewModel <--> Model
- ViewがViewModelを監視し、Viewで使用するデータをViewModelで加工する

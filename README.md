# アーキテクチャパターン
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

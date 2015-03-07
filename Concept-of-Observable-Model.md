### Main Elements
* Callback-only Event
  * 従来のイベントの概念
  * 値をキャッシュしない
  * Define IObservable.
* Callable Event
  * 従来のイベントおよびメソッド呼び出しの概念
  * 値をキャッシュしない
  * Define ???.
* Get-only Property
  * 従来の読み取り専用プロパティの概念
  * 値をキャッシュし、変更された場合のみ通知する
    * フィルター付きの IObservable
  * Define IObservableProperty.
* Settable Property
  * 従来のプロパティの概念
  * 値をキャッシュし、変更された場合のみ通知する
  * Define ???.

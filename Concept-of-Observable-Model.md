### Main Elements
* Callback-only Event
  * 従来のイベントの概念
  * 値をキャッシュしない
  * Define IObservable.
* Callable Event
  * 従来のイベントおよびメソッド呼び出しの概念
  * 値をキャッシュしない
  * Define ICallableEvent.
    * Extends IObservable, IObserver.
* Get-only Property
  * 従来の読み取り専用プロパティの概念
  * 値をキャッシュし、変更された場合のみ通知する
    * フィルター付きの IObservable
  * Define IObservableProperty.
    * Extends IObservable(, INotifyPropertyChanged).
* Settable Property
  * 従来のプロパティの概念
  * 値をキャッシュし、変更された場合のみ通知する
    * フィルター付きの ICallableEvent
  * Define ISettableProperty.
    * Extends IObservable, IObserver(, INotifyPropertyChanged).

### Options
* 「値をキャッシュし、変更されていない場合も通知する」があってもよさそう

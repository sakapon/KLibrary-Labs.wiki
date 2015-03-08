### Main Elements
* Callback-only Event (Obsolete)
  * 従来のイベントの概念
  * 値をキャッシュしない
  * Define IObservable.
* Callable Event (Obsolete)
  * 従来のイベントおよびメソッド呼び出しの概念
  * 値をキャッシュしない
  * Define ICallableEvent.
    * Extends IObservable, IObserver.
* Get-only Property
  * 従来の読み取り専用プロパティの概念
  * 値をキャッシュする IObservable
    * Value プロパティ (get-only)
  * 通知オプション (FiltersUnchanged)
    * つねに通知する
    * 変更された場合のみ通知する
  * Define IObservableProperty.
    * Extends IObservable(, INotifyPropertyChanged).
* Settable Property
  * 従来のプロパティの概念
  * 値をキャッシュする ICallableEvent
    * Value プロパティ (get and set)
  * 通知オプション (FiltersUnchanged)
    * つねに通知する
    * 変更された場合のみ通知する
  * Define ISettableProperty.
    * Extends IObservable, IObserver(, INotifyPropertyChanged).

### Discussions
* 「値をキャッシュし、変更されていない場合も通知する」があってもよさそう
  * イベントがキャッシュを保持していてもよいのではないか
* プロパティで「つねに通知する」とすれば、イベントと同等になる
  * イベントをプロパティで置き換えられる

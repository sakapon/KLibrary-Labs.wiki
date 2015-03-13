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
  * 従来の取得専用プロパティの概念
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
    * Extends IObservable, IObserver(, INotifyPropertyChanged, INotifyDataErrorInfo).

### Discussions
* メソッドとイベントは双対の概念である
  * 外側から呼び出すか内側から送り出すかの違い
* イベントがキャッシュを保持していてもよいのではないか
  * 「値をキャッシュし、変更されていない場合も通知する」があってもよさそう
  * ビジュアル プログラミング言語では、イベントの状況を可視化する
    * この場合、イベントでも値のキャッシュが必要。それはつまりプロパティ
* プロパティで「つねに通知する」とすれば、イベントと同等になる
  * イベントおよびメソッドをプロパティで置き換えられる
  * プロパティのサブセット
* 「取得専用プロパティ」は、「プロパティ」のサブセット
  * API 保護のために機能を削減したもの

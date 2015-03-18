### Create New Property
* CreateSettable
* CreateGetOnly
* CreateGetOnlyWithDefault

### Create Following Property
* ToGetOnly
  * IObservable -> IGetOnlyProperty
* SelectToGetOnly
  * ISettableProperty -> IGetOnlyProperty
  * IGetOnlyProperty -> IGetOnlyProperty

### Create Mask
* ToObservableMask
  * IObservable -> IObservable
* ToGetOnlyMask
  * ISettableProperty -> IGetOnlyProperty

### Connect Properties
* Do, Subscribe
  * IObservable -> IObserver (existing)
  * IObservable -> IGetOnlyProperty

### Create New Property
* CreateSettable
  * ISettableProperty
* CreateGetOnly
  * IGetOnlyProperty
  * Get the default value from the previous sequence.
* CreateGetOnlyWithDefault
  * IGetOnlyProperty
  * Specify the default value.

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

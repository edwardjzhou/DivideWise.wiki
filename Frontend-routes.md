Frontend Routes
Our components are organized as follows:

* ```Root```
    * ```App```
        * ```NavBar```
        * ```(main component goes here)```
        * ```Footer```

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/dashboard`
    * `BillIndex`
        * `BillIndexItem`
* `/friends/:friendId`
    * `FriendComponent`
* `/bills/new`
    * `BillForm`
* `/bills/:billId`
    * `BillShow`
    * `CommentIndex`
        * `CommentIndexItem`
    * `PaymentIndex`
        * `PaymentIndexItem`
* `/bills/:billId/edit`
    * `BillForm`
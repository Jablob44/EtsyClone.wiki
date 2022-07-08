### The components:
* `Root`
  * `App`
    * `NavBar`
    * `rendered pages`
    * `Footer`

### These are the frontend routes. They define what will be rendered to the user.  

* `/` 
  * `Homepage`
* `/signup` 
  * `SessionForm`
* `/signin` 
  * `SessionForm`
* `/listings` 
  * `ListingIndex`
    * `ListingIndexItem`
* `/listings/:listingId`
  * `ListingIndexItem`
* `/listings/:listingId/edit` 
  * `EditListingForm`
* `/listings/new` 
  * `CreateListingForm`
* `/users/:userId` 
  * `CartIndex` 
    * `CartIndexItem`
# HTML
* `get /` - StaticPagesController#root

# API Endpoints

## Users
* `get /api/users` - Make an account

## Session

* `post /api/session` - log in
* `delete /api/session` - log out

## Listings

* `get /api/listings` - all listings
* `get /api/listings/:id` - gets a listing by id
* `post /api/listings` - creates an listing
* `patch /api/listings:id` - edit a product with the given id (if the user owns the listing)
* `delete /api/listings/:id` - delete a product with the given id (if the user owns the listing)

## Reviews

* `post /api/listings/:listing_id/reviews` - make a comment
* `patch /api/reviews/:id` - edit a review (if the user made the review)
* `delete /api/reviews/:id` - delete a review (if the user made the review)

## Cart

* `get /api/users/:id` - all items in a users shopping cart

## Search

how do you make a route for search?? Do I need a route for search?
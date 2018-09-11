# Api::Route for Foodie 

## HTML
* GET / StaticPagesController#root

## users
* GET /api/users - return to main page (search feature)
* POST /api/users - sign up

## session 
* POST /api/users - log-in
* DELETE /api/users - log-out

## businesses
* GET /api/businesses/ - returns all business info
* GET /api/businesses/:id - returns single business info / this will include hours info

## reviews
* GET /api/reviews - returns list of all reviews
* POST /api/reviews - creates a review
* PATCH /api/reviews/:id - edits a review
* DELETE /api/reviews/:id - removes a review

## images
* GET /api/images - return list of all images



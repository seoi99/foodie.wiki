### Our components are organized as follows:

* Root
* App
  * NavBar
  * (main component goes here)
  * Footer

##### The following routes, defined in App will render components in NavBar or Footer.


* /
   * main (search,)

* /login
   * SessionForm
* /signup
   * SessionForm

* /businesses 
    * BusinessIndex

* /businesses/search?query=stringtype
    * BusinessIndex that matches with string type

* /businesses/:businessId
    * BusinessIndexItem
    * ReviewIndex 

* /businesses/:businessId/reviews/new
    * createReviewForm

* /businesses/:businessId/reviews/:reviewId
    * editReviewForm











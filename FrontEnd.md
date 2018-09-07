### Our components are organized as follows:

* Root
* App
  * NavBar
  * (main component goes here)
  * Footer

##### The following routes, defined in App will render components in NavBar or Footer.


* /
   * main 

* /login
   * SessionForm
* /signup
   * SessionForm
* /businesses 
    * BusinessIndex
* /businesses/:businessId
    * BusinessIndexItem
* /businesses/:businessId/reviews
    * ReviewIndex 
* /businesses/:businessId/reviews/new
    * ReviewForm
* /businesses/:businessId/reviews/new
    * ReviewForm
* /users/:userId
    * ShowReview
    * EditReview










# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.

## Shop

### Create Shop

* As a logged in user, I want to be able to create a shop to store all my products.
    * Shop will have :
        * name
        * description
    * After creating shop user is redirected to owner Shop's page where products can be managed.

## Products

### Create Product

* As a logged in user, I want to be able to be able to add products to my shop.
    * Product creation will require:
        * Product name
        * Description
        * Price
        * Preview image
    * After creation, user should be redirected to their shop page with new product added.

### Viewing Product

* As a user, logged in or not logged in, I should be able to see a preview of a product on the landing page. Once clicked, I should be redirected to that individual product's page.
    * Individual product page, if not logged in, should show:
        * Product details including name, description, price, image(s), and owner of product.
        * Reviews(newest first)
        * Add to cart option that when clicked should prompt user to login/signup.
    * Individual product page, when logged in, should show same as not logged in but allow product to be added to user's cart and add review option(if not already reviewed).
    * If user is owner of product, show an extra button to redirect user to their shop's page to manage products if desired.

### Updating Product

* As the product owner, all product updates must be done on the owner shop page.
    * Owner shop page will show all products and have an update button on each product.
        * When update is clicked, user will be redirected to edit product form with all fields pre-filled in with current product info.
    * On save of new info, user will be redirected to individual product page with updated information.
        
### Delete Product

* As the product owner, all product delete request must be done on the owner shop page.
    * Owner shop page will show all products and have an delete button on each product.
        * When delete button is clicked, a confirm window will pop up asking user if they are sure they want to delete.
        * If no is clicked, closes window and nothing is deleted.
    * Once deleted, owner will be redirected to owner shop page and deleted product will not be shown anymore.


## Reviews

### Create a Review

* As a logged in user, I should be able to go to a products individual page and leave a review on that product, if I haven't reviewed it already and I am not the seller of the product.
    * On each product there should be a "Leave a Review" button for a user to leave a review
        * The review button will open a modal review form for the user to leave a description(review) and a rating between 1-5 stars.
            * Description and rating are required to leave a review.
        * Once form is submitted, user will be redirected to individual product page and their review will be at the top of reviews list.

### Viewing Reviews

* As a logged in user, the reviews list on a product page will always show the user's reviews, if they left one, at the top and the rest of the reviews will be from newest to oldest.
* If not logged in, it will show the reviews from newest to oldest. 
* An average rating of all reviews will also be shown on the page with the number of reviews in parenthesis. 

### Updating a Review

* As a logged in user and creator of the review, user's review will have an update button on the review.
    * When update button is clicked, the popup modal form will open with previous review information already populated.
        * Once updated, user will redirected to product page and the user review will be updated with new info.
        * Product average rating will also be updated if necessary. 

### Delete a Review

* As a logged in user and creator of the review, user's review will have an delete button on the review.
    * When the delete button is clicked, a confirmation popup modal will open that will have a yes or no option to delete review
        * If no is clicked, nothing will happen to review and modal will close.
        * If yes is clicked, user will be redirected to product page and review will be deleted from reviews list.


## Shopping Cart

### Viewing Shopping Cart

* As a logged in user, the user's shopping cart should persist on each page with number of items in cart displayed with cart logo.
    * If cart logo is clicked, user will be redirected to their shopping cart. 
        * In the shopping cart, a list of products that have been added to the cart will be shown.
            * Each product will have the product info and include a quantity next to it and a price reflecting the quantity of the product.
                * Each product will also have a delete button to remove product from shopping list. When clicked product will be deleted from cart and shopping cart page re-rendered to not show deleted product.
        * There will be total price for all products on the page and an option to checkout.
            * When checkout button is clicked, a new modal will open to enter payment information.
                * The only interactable option on payment modal will be a button that reads 'Fake Checkout' which will auto-populate form with fake info.
            * After payment is made, modal will close and user will be redirected to an empty shopping cart with a popup message that says Transaction complete.
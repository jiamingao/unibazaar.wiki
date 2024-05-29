## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up modal, so that I can create a new account.
  - When I click the sign up button on the landing page, a sign up modal appears allowing me to enter my email, username, firstname, lastname, and preferred password.
  - If my sign up is successful, I am automatically logged in and directed to the main page.
  - If I enter invalid data, the website should inform me of the errors and repopulate the form with my valid entries, except my password, to try again.
### Log In
* As a registered and unauthorized user, I want to be able to log in via a login modal, so that I can access my account.
  - When I click the log in button on the landing page, a login modal appears allowing me to enter my email and password.
  - If my login is successful, I am directed to the main page.
  - If I enter invalid data, the website should inform me of the errors and repopulate the form with my valid entries, except my password.
### Demo User
* As an unregistered and unauthorized user, I want to use a demo log in to try the site, so that I can test the site's features without personal credentials.
  - A dedicated demo login button is available on the login modal, which logs me in as a demo user and directs me to the main page.
### Log Out
* As a logged-in user, I want to log out of my account via the logout button, so that I can secure my session.
  - The logout button is accessible from the profile dropdown on any page, and clicking it logs me out and redirects me to the landing page.
## Products
### View Products
* As a user, I want to view all available products as well as products I have listed, so that I can browse the full range of items or check on my own listings.
  - Upon accessing the products page, I should see a list of all products with basic details like name, price, and a thumbnail image.
  - A separate section or filter should allow me to easily view only the products I want to see.
### Create a Product
* As a user, I want to create a new product listing, so that I can offer my items to others on the platform.
  - From the products page, I can click an "Add Product" button which opens a modal with fields for the product name, picture, price, and description.
  - Upon submitting the form, the product should be added to the list of available products, and I should receive confirmation of the listing.
### Update a Product
* As a product owner, I want to update my product details to ensure the listing remains accurate and appealing.
  - Next to each product I own, an "Update" button should be visible.
  - Clicking this button should open a modal with a pre-filled form containing the existing details of the product (name, picture, price, description).
  - I can change any of the details and submit the form to update the product listing, with immediate updates reflected on the product page.
* If I am not the product owner, I will not be able to edit the product.
### Delete a Product
* As a product owner, I want to delete a product listing if I want.
  - Beside each product I own, a "Delete" button should be visible.
  - Clicking this button should open a confirmation modal asking if I'm sure I want to delete the product, with options to cancel or confirm the deletion.
  - Confirming the deletion should remove the product from the listing and notify me that the product has been successfully deleted.
* If I am not the product owner, I will not be able to delete the product.
## Reviews
### View Reviews
* As a user, I want to view all reviews on a product, so that I can gauge other users' opinions and experiences.
### Create a Review
* As a user who is not the product owner, I want to create a review for a product, so that I can share my experience with others.
* A form to submit my rating and comments is available through a modal pop up.
### Update a Review
* As a review author, I want to update my review for a product, so that I can modify my rating or comments if my opinion changes.
* An edit button beside my review opens a modal with a form for updating my review.
### Delete a Review
* As a review author, I want to delete my review from a product, so that I can remove my feedback if I choose.
* A delete sign beside my review opens a modal with delete and cancel options to confirm the deletion.

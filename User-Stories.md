# User Stories
## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
- Will the user enter a username or an email address to login?
    - User will login via email and password
- What routes should we use for login?
    - User will login via /login route
- Where should the user be redirected after login?
    - User will be redirected to the /homepage
- Will we allow OAuth authentication via a third party?
    - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
    - Display the message Invalid Login :( please try again.
- What happens if the user enters the wrong password?
    - Display the message Invalid Login :( please try again.
- Should this story include allowing a user to reset their password?
    - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
    - We will use token-based auth for now

### Acceptance Criteria
1. Given that I'm a logged-out user and
    - When I'm on the /login route
    - Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    - Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    - Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
    - Then I will be redirected to the homepage at the / route.
5. Given that I am a logged-in user
    - When I refresh the homepage at the / route
    - Then I will still be logged in
6. Given that I am a logged-out user
    - When I try to navigate to the homepage at the / route
    - Then I will be redirected to the /login route

## Signup

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Comic Collection.

### Questions
    - Will the user enter a username and an email address to signup?
    - Will we confirm their password during signup?
    - What routes should we use for signup?
    - Where should the user be redirected after signup?
    - Will we allow OAuth authentication via a third party?
    - What happens if the user with the username or email already exists?
    - What happens if the user enters the wrong password confirmation?
### Acceptance Criteria
1.  Given that I'm a user who has not signed up yet and
    - When I'm on the /signup route
    - Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
     - Then at the top of the form, I will see a red message User with that email or username already exists.
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
     - Then at the top of the form, I will see a red message Password must be at least 6 characters long.
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - Then I will be redirected to the homepage at the / route.
5. Given that I am a user that just signed up
    - When I refresh the homepage at the / route
    - Then I will still be logged in

## Demo User
As a first-time user who just wants to demo Comic Collection, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Comic Collection without having to go through the trouble of creating a new account.

### Questions
    - Do demo users have full access to all readings and reviews? 
    - Should the demo users be able to post? 
### Acceptance Criteria
    - When I choose the demo user option
        - Then I will be redirected to the Home page with login "demo"
        - I will be logged in as demo user
    - Given that I am a demo user
        - Then I will be able to access pre-populated comic shelves and read statuses.
        - Then I will be able to post persisting reviews and comments under the name "demo".
        - Then I will have all features of a logged in user under "demo".

## Logout

As a logged-in user I want to log out via button on the navigation bar so that I can hide my account information to the rest of the users on this device.

### Questions
    - Can someone access my information after I am logged out?
### Acceptance Criteria
    - When I click the logout button
        - Account information is hidden from the browser
        - Remove the session login status
        - Redirect to login/home page

## Comics

As a user, when I access the home page there is a populated list of comics. I want to be able to search through the comic books by title. I want to be able to click on a comic book and be taken to a page containing details and reviews for the comic.

### Questions
    - What happens when I click on a comic?
        - I am redirected to the comic's info page comics/:id
    - How do we populate without an API?
        - We will find comic information through another source (ie Google Books) and seed the database by hand.
    - What will the details page contain?
        - Comic detail will be: title, description, author, pages, publisher, and published date.
        - Comic reviews will be below the comic details.
    - How will the search function work.
        - Users will be able to enter a string into the header's search bar and have a page containing matching titles returned.
### Acceptance Criteria
    - Given that I am a logged in user and I click on a comic from the home page
        - I will be taken to the comic's details page that will also contain a button to add the comic to a comic shelf.
        - Comic detail will be: title, description, author, pages, publisher, and published date.
        - Comic reviews will be below the comic details.
        - Layout will be similar to Good Reads.
        - Sidebars?
    - Given that I am a public or logged in user
        - When I enter a search string, matching titles will be returned to be in a new page.
        - The layout of the new page will match the layout of the home page.

## Comic Shelves
As a logged in user, I want to access my comic book shelves so that I can keep track of all my books

### Questions
- What happens when I click on a shelf? 
   - I am redirected to the comic book shelf I clicked on
- What happens when I add a book to a shelf
   - The book is added to the shelf specified
- What happens when I add a book to multiple default shelves
   - That action won't be allowed
- What happens when I add a book to both a custom and default book shelf
    - The book is added to both comic bookshelves
   

### Acceptance Criteria
- Given that I am a logged in user
    - When I navigate to the /bookshelves route
    - Then I will be shown a list of all my books
- Given that I am on the bookshelves page
    - When I click on a bookshelf 
    - Then I will be shown all the books on that bookshelf
- Given that I am on the bookshelves page 
    - When I delete a book from a shelf
    - Then that book is deleted from that shelf
- Give that I am on the homepage  
    - When I add a book to a shelf
    - Then that book will be added to that shelf



## Reviews
As a logged in user, I will be able to post a review on any book and have it persist on the database.
### Questions
- Will the reviews be loaded asynchronously with AJAX or will it require a reload of the page?
- Will a user be able to delete/edit a comment? 
- Will there be any constraints on our review (max characters amout?)
- Will there be a textarea input available on the book page or will I need to be redirected to a different page to fill out a review?

### Acceptance Criteria (needs to be reviewed by team)!!!!
- When I am directed to the page of a specific book
    - I will see a textarea input to input a review, with a button to submit my review
- When I submit my review
    - My review will persist under that book 
- When I edit a review
    -  I will be placed into an editing textarea to change my review
    -  My changes will persist on the review
- When I delete a review
    - The review will be removed from the book on the DOM
    - The review will be destroyed in our database / status of deleted will be added(potential recovery)


## Read Status
As a logged in user, I want to be able to update my read status of a book so that I can keep track of the books I want to read and have read. 
### Questions
- How will this function be performed?
    - Through AJAX 
- What will the different statuses be? 
    - Read, Want to read, Currently reading, and null/no click 
- How will the read status be related to the comic-shelves? 
    - These statuses will be made into shelves and books can be added to multiple shelves

### Acceptance Criteria
- Given that I'm a logged-out user and
    - When I'm on the / route
    - Then there will be a option to change the status of a book
- When I change the status of a book, 
    - Then that change will be stored in the database 
- When I add a book to another shelf outside of the read statuses 
    - Then my book will be kept on both shelves 



### Acceptance Criteria

## BONUS - Search Across Multiple Models

## BONUS - Tags

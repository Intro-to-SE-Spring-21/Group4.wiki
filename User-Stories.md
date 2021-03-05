# User Story 1: Login

As a user, I want to be able to login to my account, so I can see my social media page. 

[Core Feature] 

Priority: High 

Risk: High 

Story Points: 3

Sub Stories: 

* As a user, I want to be able to register an account with a unique username and a password.
* As a user, I want to be able to login using the login page.
* As a user, I want to taken to the home page after logging in successfully.

Task Breakdown:

* Create a front page with login/register buttons
* Create login/register page
* Create user table in database
* Add user information to database
* Redirect to login page after registration
* Redirect to home page after login

# User Story 2: Posting a "Tweet"
As a user, I want to be able to post a "tweet" that can be seen by other users. 

[Core Feature] 

Priority: High

Risk: Low

Story Points: 3

Sub Stories: 

* As a user, I want to be able to post a message that can be viewed by other users. 
* As a user, I want to be able to click a post button that posts the message I created to my homepage. 
* As a user, I want the homepage to refresh automatically after posting to see the new "tweet". 

Task Breakdown:

* Create post button that redirects to a post page
* Create text box that can take user input
* Create post model for the database
* Create submit button to save post to database
* Redirect to home page after submitting

# User Story 3: Liking a "Tweet"
As a user, I want to be able to like another user's "tweet."

[Core Feature] 

Priority: Medium

Risk: Low

Story Points: 2

Sub Stories: 

* As a user, I want to be able to click a like button on another user's "tweet."
* As a user, I want to see the number of likes on the "tweet."
* As a user, I want to be able to click an unlike button on another user's "tweet."

Task Breakdown:

* Add likes attribute to post model
* Create button for user to press like
* Increment like attribute in post model 
* Create button for user to press unlike
* Decrement like attribute in post model 

# User Story 4: Following a User
As a user, I want to follow another user.

[Core Feature] 

Priority: Medium

Risk: Low

Story Points: 2

Sub Stories: 

* As a user, I want to be able to click a button to follow a user.
* As a user, I want to be able to click a button to unfollow a user.

Task Breakdown:
[In Progress]

* Create button to follow a user on their page
* Create followers attribute for user model
* Increment followers in the user model database
* Create button to unfollow a user on their page
* Decrement followers in the user model database

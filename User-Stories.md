## Sign Up
As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

_**Acceptance Criteria**_

* Main page should have a login form asking if user is not signed up to create an account. Signup modal should will open upon clicking. 
* For the sign up form modal - the form should have a textbox for full name, username, email, password and confirm password.
* When the continue button is clicked I should be redirected to home page with all the posts.

## Login
As an unauthorized user, I want to be able to login into my account, so that I can access the site's functionality specific to my account.

_**Acceptance Criteria**_

* There should be a login form on the splash page, the first thing I will see when I arrive on the site as unauthorized user.
* For the login form - the form will have a textbox for email and password.
* When the continue button is clicked I should be redirected to home page with all the posts.

## Demo user
As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up.

_**Acceptance Criteria**_

* A demo user login button is clearly visible on both the login form as well as signup modal.


## Posts
As a signed in user, I want to be able to use the posts feature to see other people posts as well as create, edit and delete my own posts.

_**Acceptance Criteria**_

* There should be a button in nav bar accessible at both "/" as well as "/posts/id" pages that will allow me to create a post.
* Once the add posts button is clicked a modal should pop out requesting me to add an image and description of the post.
* After clicking on submit, the modal should close and I should see my new post on the all posts page ("/"). 
* When I click on my post, I will get redirected to the post detail page ("/posts/id"). I should be able to edit and delete my post here. Here I should be able to see the comments users added to my post as well as add/edit/delete my own comments. 
* When I click on other users posts, I will get redirected to the post detail page ("/posts/id"). Here I should be able to see the comments users added as well as add/edit/delete my own comments. 

## Comments
As a signed in user, I want to be able to view other people comments as well as create, edit, and delete my own comments.

_**Acceptance Criteria**_

* On the post detail page ("/posts/id"), I should be able see other users comments.
* I should be able to add a comment to any post including my own posts.
* Once my comment is submitted, I should be able to edit or delete it.

## Followers (Bonus Feature)
As a signed in user, I should be able to follow other users as well as be followed by other users.

_**Acceptance Criteria**_

* When I go to another users profile page, there should be a button for me to follow them or unfollow them.
* When I'm on my profile page, I should be able to see how many people follow me and once clicking on it I would get a list of users that follow me. I should also be able to see how many people I follow and once clicking on it I would get a list of the users I follow.


## Likes (Bonus Feature)
As a signed in user, I should be able to "like" other users posts as well as my own posts.

_**Acceptance Criteria**_

* When I'm on main page, there should be a heart symbol wight below each post. Upon clicking on it I will give it a "like". If clicking again I will "unlike" the post.

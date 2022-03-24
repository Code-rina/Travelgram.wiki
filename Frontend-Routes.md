### Login
#### Route: ```/login```
* If user is not logged in, they would log in here using login form.
* Upon successfully login in, user will be redirected to ```/```.

### Sign Up
#### Route: ```/login```
* If user does not have an account, they would sign up on the /login page. Upon clicking signup, signup modal will open.
* Upon successfully signing up, user will be redirected to ```/```.

### Home/all posts page
#### Route:  ```/```
* For authorized users, this page displays users posts. User can click on the specific post to be redirected to post detail page.

### Post detail page
#### Route: ```/posts/:postId```
* For authorized users, this page displays detailed post with all the comments for the specific post as well. 

### User Profile page
#### Route: ```/users/:userId```
* For authorized users, this page displays users profile page including their name, username, email and posts they have made so far. The posts are clickable and take user to post detail page. 




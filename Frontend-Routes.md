### Login
#### Route: GET ```/login```
#### Route: POST ```/login```
* If user is not logged in, they would log in here using login form.
* Upon successfully login in, user will be redirected to ```/```.

### Sign Up
#### Route: GET ```/signup```
#### Route: POST ```/signup```
* If user does not have an account, they would sign up here using the sign up form.
* Upon successfully signing up, user will be redirected to ```/```.

### Home
#### Route: GET ```/```
* For authorized users, this page displays users posts and comments.

### Users
#### Route: GET ```/users/:userId```
* Profile page with image and user information including the user posts

### Posts
#### Route: GET ```/posts/:postId```
#### Route: POST ```/posts/:postId```
#### Route: PUT ```/posts/:postId```
#### Route: DELETE ```/posts/:postId```
* Page with the specific post displayed

### Comments
#### Route: GET ```/comments/:commentId```
#### Route: POST ```/comments/:commentId```
#### Route: PUT ```/comments/:commentId```
#### Route: DELETE ```/comments/:commentId```
* Page with the comments displayed


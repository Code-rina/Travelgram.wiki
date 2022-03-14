### Planning:

### User Workflows

### Unauthorized User 
## Login / Sign Up
Route: ```/login```
* If user does not have an account, they will click on sign up and sign up modal form will pop up.
* Upon successfully login in/signing up, user will be redirected to ```/```

### Authorized User
## Home
Route: ```/```
* User can view all posts

## User Profile Page
Route: ```/users/:userId```
* Profile page with image and users information including the users posts

## Posts
Route: ```/posts```
* Modal to create a new post

Route: ```/posts/:postId```
* View a specific post

Route: ```/posts/:postId/edit```
* Edit a specific post

Route: ```/posts/:postId/delete```
* Delete a specific post


## Comments
Route: ```/:postId/comments```
* Modal to create a new comment

Route: ```/comments/:commentId```
* View a specific comment

Route: ```/comments/:commentId/edit```
* Edit a specific comment

Route: ```/comments/:commentId/delete```
* Delete a specific comment

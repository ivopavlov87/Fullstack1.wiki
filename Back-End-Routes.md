# Backend Routes

***

## HTML

GET / static_pages_controller#root

***

## API Endpoints

### users

POST request - /api/users - creating a new account

GET request - /api/users - see user account page


***

### session/auth

POST request - /api/session - log in

DELETE request - /api/session - log out

***

### posts

GET request - /api/posts - returns relevant posts (accounts followed by user)

GET request - /api/posts/:id - returns single post

POST request - /api/posts - creates a new post

PATCH request - /api/posts/:id - edits a post

DELETE request - /api/posts/:id - deletes a post

***

### followed accounts

GET request - /api/users/:id/followed_accts - returns accounts followed by user

POST request - /api/users/:id/followed_accts - start following an account

DELETE request - /api/users/:id/followed_accts - stop following an account

### followers

GET request - /api/users/:id/followers - returns a list of accounts following user

***

### comments

POST request - /api/posts/:id/comments - create new comment on post

DELETE request - /api/posts/:id/comments/:id - delete comment

***

### likes

POST request - /api/posts/:id/likes - like a post

DELETE request - /api/posts/:id/likes - unlike a post

***

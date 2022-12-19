# ```/api/follows/:user_id```
relates with table ```follows```
- POST | Request to follow other user
- DELETE | Unfollow or cancel request to follow
- PUT | Accept a request to be followed


# ```/api/reactions/:post_id```
relates with table ```reactions```
- POST | Like a post
- DELETE | Unlike a previously liked post


# ```/api/sessions```
relates with table ```users```
- CREATE | sets a session_token to the the user logging in
- DESTROY | logs a user out, setting the session_token to nil


# ```/api/users```
relates with table ```users```
- POST | User sign up


# ```/api/users/:user_id```
relates with table ```users```
- PUT | Edit a user's settings
- GET | User's profile page


# ```/api/posts```
relates with table ```posts```
- GET | "Explore" page
- POST | Creates a new post


# ```/api/posts/:post_id```
relates with table ```posts```
- GET | Post's show page
- PUT | Edits a post


# ```/api/comments```
relates with table ```posts```
- POST | Creates a new a comment


# ```/api/comments/:post_id```
relates with table ```posts```
- PUT | Edits a comment
- DELETE | Deletes a comment
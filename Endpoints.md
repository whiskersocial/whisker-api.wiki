## API Endpoints

> Any parameter not marked as **required** is optional!

* [User Management](#user-management)
* [Post Management](#post-management)
* [Get Information](#get-information)

### Authentication
Authentication is processed with [JSON Web Tokens](https://jwt.io/).
To get a token, create a user or log in (`POST /users` and `POST /login`, respectively).
You can change the expiration with the `jwt_exp` parameter (see below).
Store this token on the client, be it in cookies, a file, etc.

To use a token, set either header `x-auth-token` or `Authorization` to the following: `Bearer <JWT>`.
To logout a user, simply destroy the local copy of the token (JWT is stateless).

### Authentication-Related Errors
* 400: Invalid authorization header.
* 401: Token not provided/Invalid token.
* 404: User not found.


## User Management

### `POST /users`
Creates a user.

**Parameters:**
* `user` (request body, required)
	* Desired username
* `pass` (request body, required)
	* Password
* `bio`
	* User biography
* `jwt_exp` (request body)
	* How long it takes JWT to expire
	* Number of seconds or a [formatted string](https://github.com/zeit/ms)

**Returns:**
* `ok`: true
* `token`: JWT
* `_id`: User ID

**Errors:**
* 400: Bad user details.
* 400: User already exists.


### `POST /login`
Checks user credentials.

**Parameters:**
* `user` (request body, required)
	* Username
* `pass` (request body, required)
	* Password
* `jwt_exp` (request body)
	* How long it takes JWT to expire
	* Number of seconds or a [formatted string](https://github.com/zeit/ms)

**Returns:**
* `ok`: true
* `token`: JWT
* `_id`: User ID

**Errors:**
* 400: Password is incorrect.
* 404: User does not exist.


### `PATCH /users`
Updates user information.
Requires authentication.

**Parameters:**
* `user` (request body)
	* New username
* `pass` (request body)
	* New password
* `bio`
	* User biography
* `jwt_exp` (request body)
	* How long it takes JWT to expire
	* Number of seconds or a [formatted string](https://github.com/zeit/ms)

**Returns:**
* `ok`: true
* `token`: JWT
* `_id`: User ID

**Errors:**
* 400: User already exists.
* 404: User not found.
* Any Authentication Errors


### `DELETE /users`
Deletes a user.
Requires authentication.

**Parameters:**
* None

**Returns:**
* `ok`: true

**Errors:**
* Any Authentication Errors



## Post Management

### `POST /posts`
Creates a post.
Requires authentication.

**Parameters:**
* `title` (request body)
	* Post title
* `text` (request body)
	* Post body text

**Returns:**
* `ok`: true
* `id`: Post ID

**Errors:**
* 400: Bad post details.
* Any Authentication Errors


### `POST /posts/:post`
Creates a reply to a post.
Requires authentication.

**Parameters:**
* `post` (URL, required)
	* Parent post ID
* `text` (request body)
	* Post body text

**Returns:**
* `ok`: true
* `id`: Post ID

**Errors:**
* 400: Bad post details.
* Any Authentication Errors


### `PATCH /posts/:post`
Edits a post.
Requires authentication.

**Parameters:**
* `post` (URL, required)
	* ID of post to be edited
* `title` (request body)
	* New title
	* This will not affect replies, as they have no title
* `text` (request body)
	* New post body text

**Returns:**
* `ok`: true
* `id`: Post ID

**Errors:**
* 400: Invalid token, not original submitter.
* 404: Post not found.
* Any Authentication Errors


### `DELETE /posts/:post`
Deletes post.
Requires authentication.

**Parameters:**
* `post` (URL, required)
	* ID of post to be deleted

**Returns:**
* `ok`: true

**Errors:**
* 400: Invalid token for post submitter.
* 404: Post not found.
* Any Authentication Errors



## Get Information

### `GET /users/:user, /userid/:userId`
Gets user information.

**Parameters:**
* `user` or `userId` (URL, required)
	* Username or ID of user, depending on URL format

**Returns:**
* `user`: Username
	*  Username
* `_id`: User ID
	* ID of user
* `bio`
	* User biography

**Errors:**
* 404: User not found.


### `GET /users/:user/all/:page, /userid/:userId/all/:page`
Gets all posts and replies made by a user.
Returns the latest 50.
If `page` is supplied, returns latest 50 before and including post # `page*50`.

**Parameters:**
* `user` or `userId` (URL, required)
	* Username or ID of user, depending on URL format
* `page` (URL)
	* Page of results, each is 50 posts
	* Defaults to 0

**Returns:**
* `length`: Amount of replies
* `pages`: Number of pages of posts
* `posts`: Array of `Post`s
	* `_id`: Post ID
	* `user_id`: ID of user who posted
	* `title`: Post title (if applicable)
	* `parent_id`: ID of parent comment (if applicable)
	* `text`: Body text associated with post
	* `created_at`: Time of creation (ISO 8601)
	* `updated_at`: Time of most recent edit (ISO 8601)

**Errors:**
* 404: User not found.


### `GET /users/:user/posts/:page, /userid/:userId/posts/:page`
Gets all posts made by a user.
Returns the latest 50.
If `page` is supplied, returns latest 50 before and including post # `page*50`.

**Parameters:**
* `user` or `userId` (URL, required)
	* Username or ID of user, depending on URL format
* `page` (URL)
	* Page of results, each is 50 posts
	* Defaults to 0

**Returns:**
* `length`: Amount of replies
* `pages`: Number of pages of posts
* `posts`: Array of `Post`s
	* `_id`: Post ID
	* `user_id`: ID of user who posted
	* `title`: Post title (if applicable)
	* `parent_id`: ID of parent comment (if applicable)
	* `text`: Body text associated with post
	* `created_at`: Time of creation (ISO 8601)
	* `updated_at`: Time of most recent edit (ISO 8601)

**Errors:**
* 404: User not found.


### `GET /users/:user/replies/:page, /userid/:userId/replies/:page`
Gets all replies made by a user.
Returns the latest 50.
If `page` is supplied, returns latest 50 before and including post # `page*50`.

**Parameters:**
* `user` or `userId` (URL, required)
	* Username or ID of user, depending on URL format
* `page` (URL)
	* Page of results, each is 50 posts
	* Defaults to 0

**Returns:**
* `length`: Amount of replies
* `pages`: Number of pages of replies
* `replies`: Array of `Post`s
	* `_id`: Post ID
	* `user_id`: ID of user who posted
	* `title`: Post title (if applicable)
	* `parent_id`: ID of parent comment (if applicable)
	* `text`: Body text associated with post
	* `created_at`: Time of creation (ISO 8601)
	* `updated_at`: Time of most recent edit (ISO 8601)

**Errors:**
* 404: User not found.


### `GET /posts/:post`
Gets post information.

**Parameters:**
* `post` (URL, required)
	* ID of post

**Returns:**
* `_id`: Post ID
* `user_id`: ID of user who posted or `-1` if user or post is deleted
* `user`: Username of user with `user_id` or `{deleted: true}` if user or post is deleted
* `title`: Post title (if applicable) or `{deleted: true}` if post is deleted
* `parent_id`: ID of parent comment (if applicable)
* `text`: Body text associated with post or `{deleted: true}` if post is deleted
* `created_at`: Time of creation (ISO 8601)
* `updated_at`: Time of most recent edit (ISO 8601)

**Errors:**
* 404: Post not found.
* 500: Internal server error.


### `GET /posts/:post/replies/:page`
Gets all replies to a psot.
Returns the latest 50.
If `page` is supplied, returns latest 50 before and including post # `page*50`.

**Parameters:**
* `post` (URL, required)
	* ID of post
* `page` (URL)
	* Page of results, each is 50 posts
	* Defaults to 0

**Returns:**
* `length`: Amount of replies
* `pages`: Number of pages of replies
* `replies`: Array of `Post`s
	* `_id`: Post ID
	* `user_id`: ID of user who posted or `-1` if user or post is deleted
	* `user`: Username of user with `user_id` or `{deleted: true}` if user or post is deleted
	* `title`: Post title (if applicable) or `{deleted: true}` if post is deleted
	* `parent_id`: ID of parent comment (if applicable)
	* `text`: Body text associated with post or `{deleted: true}` if post is deleted
	* `created_at`: Time of creation (ISO 8601)
	* `updated_at`: Time of most recent edit (ISO 8601)

**Errors:**
* 404: Post not found.
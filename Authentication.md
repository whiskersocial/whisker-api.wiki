Authentication is done through JSON Web Tokens.

Get a JWT:
* Create an account with `POST /users`
* Login to a preexisting account with `POST /login`

To use a JWT, set either header `x-auth-token` or `Authorization` to the JWT.
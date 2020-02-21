Not the most extensive documentation, but some is better than none, I guess?

`/give_data`: The `server` uses this endpoint to give its data to the central server.

`/ping`: `{"message": "Pong!"}`

`/take_data`: Returns JSON containing status information for all computers

`/get_tokens`: Returns JSON containing all currently registered tokens

`/delete_tokens`: Deletes a token.

NOTES:
* All endpoints perform authentication. If you supply a username and password, you will receive a response containing a token to use for further communication (assuming the username and password is correct), _and the original request will _NOT_ be performed_ .
* By default, tokens expire after 24 hours. The `central-server` will alert `client`s/`server`s when using an expired token, but will not accept the request. 
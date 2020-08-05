Not the most extensive documentation, but some is better than none, I guess?

`/take_data`: The `server` uses this endpoint to give its data to the central server.

`/ping`: `{"message": "Pong!"}`

`/give_data`: Returns JSON containing status information for all computers

`/get_tokens`: Returns JSON containing all currently registered tokens

`/delete_tokens`: Deletes a token.

NOTES:
* All endpoints perform and require authentication. See [the Auth Flows page](https://github.com/hammy3502/comp-status/wiki/Auth-Flows-with-central-server) for more information.
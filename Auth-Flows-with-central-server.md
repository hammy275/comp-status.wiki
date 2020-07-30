NOTE: All requests made should be `application/json`

## Regular Authentication
1. `client`/`server` sends `central-server` (at any endpoint), a `username`, `password`, and the `auth` key set to "password".
2. `central-server` will return a token inside of the `token` key. Note that this response does NOT include the requested data.
3. `client`/`server` sends `central-server` (at any endpoint), a `token` retrieved from step 2 (hereby called a perma-token) and the `auth` key set to "perma_token".
4. `central-server` will return a different token (hereby called a temporary-token) inside of the `token` key.
5. The temporary-token can be used with the `auth` key set to "temp_token" to send and receive data.

## Bad Username or Password
1. `client`/`server` sends `central-server` (at any endpoint), a `username`, `password`, and the `auth` key set to "password".
2. `central-server` responds with a HTTP code 401, and a `message` key of "Unauthorized!"


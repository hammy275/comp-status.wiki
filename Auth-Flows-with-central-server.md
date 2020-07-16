NOTE: All requests made should be `application/json`

## Regular Authentication
1. `client`/`server` sends `central-server` (at any endpoint), a `username`, `password`, and the `auth` key set to "password".
2. `central-server` will return a token inside of the `token` key. Note that this response does NOT include the requested data.
3. On future requests (for the next 24 hours), a `client` or `server` should send that token in the `token` key, along with the `auth` key set to `token`.

## Bad Username or Password
1. `client`/`server` sends `central-server` (at any endpoint), a `username`, `password`, and the `auth` key set to "password".
2. `central-server` responds with a HTTP code 401, and a `message` key of "Unauthorized!"


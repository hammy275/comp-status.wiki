comp-status consists of 3 parts, `central-server`, the server that processes all computer resource information and distributes it, `server`s, the computers that send their resource information to `central-server`, and `client`s that access the data.

`central-server` Setup:

NOTE: This should be done before the setup of either `server` or `client`

1. Download the repository using `git clone https://github.com/hammy3502/comp-status` inside the folder where you want to store the central-server files
2. `cd comp-status/central-server` and run `server_manager.py` to configure the server, making sure to set the following:
    * The port
    * The name of your domain (if using a Let's Encrypt cert)
    * Add at least one user account
3. If using Let's Encrypt, follow [the instructions using Certbot](https://certbot.eff.org/instructions) to get a certificate.
4. Install [Node.js](https://nodejs.org/en/), enter the `comp-status/client/react-ui` directory, and run `npm install` followed by `npm run build`.
5. Run `run_server.py` if using a Let's Encrypt certificate or `app.py` if you're not. 
6. If you want to access resource information outside your LAN, port forward the port configured in step 2.

`server` Setup:
1. Download the repository using `git clone https://github.com/hammy3502/comp-status` inside the folder where you want to store the server files
2. Run `main.py` inside of `comp-status/server` and follow the instructions
3. Configure `main.py` to run from its directory at boot through whatever means your operating system provides

`client` Setup:
1. Visit the URL of the central server (including the port if not using port 80) in your browser
2. Enter the IP address and port of the central server, along with a registered username and password.
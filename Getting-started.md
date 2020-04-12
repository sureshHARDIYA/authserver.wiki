# Prerequisites
- Have [nodejs](#) installed.
- Have [Yarn](#) or [NPM](#) installed.

# Getting started. 

Note that there are three servers working together. 

- [Resource server](#): It is based on `GraphQL` and `MongoDB`. 
- [Authorization server](#):  It is based on `MySQL` and `NODE`. 
- [Web client](#): `WEBCLIENT` It is end clients/mobile app or any other application requesting resources from the resource server.

# Configuring `Authorization server`.
1. Create a `.env` file. It should at least contain the following variables.
```
GLOBAL_SECRET=global_secret
APP_HOST="URI of server"
PORT=3002
SECURE_KEY=hero,zero
WEBCLIENT_URL=
database="database"
username="user on mysql"
password="password on mysql"
host="host connect mysql"
dialect="mysql"
```
2. Your `MySQL` database with the `users` table with required rows should be there. Read more about `users` table from [here]().
3. Start your authentication server. `node src/index.js` or `yarn start`.
4. The communication only takes place over `HTTPS`. So, Both the `WEBCLIENT` and `AUTH SERVER` needs to be running at https. `I used `ngrok` to forward `HTTP` to `https`. Read more how to install and use `ngrok` [here](https://ngrok.com/).

# Configuring `Resource server`
1. Create a `.env` file. It should at least contain the following variables. You can change `PORT` to your available port.

```
# CLIENT_SECRET and CLIENT_ID need same graphql-auth-server
INTROSPECTION_URL=[AUTH SERVER URI]/token/introspection
CLIENT_SECRET=global_secret
CLIENT_ID=global
PORT=3000
```

# Configuring Web client

1. Create a `.env` file. It should at least contain the following variables. You can change `PORT` to your available port.

```
PORT=3005
OAUTH_URL="URI of graphql-auth-server"
CLIENT_ID=global
GRAHPQL_URL=""URI of intromat-fhir/4_0_0/$graphql"
```

2. `yarn dev` or `yarn start` to run your web client. 


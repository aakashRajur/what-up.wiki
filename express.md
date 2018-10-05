```jsx
const {getApolloServer} = require("./graphql/apollo");  
const express = require('express');  
const cors = require('cors');
const http = require('http');  
const {authenticateUser, getDB} = require('./utils/library');

let server = null, postgres = null;

//convenience function to stop the server and disconnect Postgres
async function stopServer() {  
  if (!server) return;  
  console.info('shutting down server');  
  postgres && await postgres.disconnect();  
  server.close();  
  console.info('server shut down');  
  process.exit(0);  
}

//somewhat like a main function
function startServer() {  
  return new Promise((resolve, reject) => {
    
    let apollo = null,
      app = express(),
      corsConfig = {
        origin: FRONTEND_URL.split(','),
        credentials: true,
        allowedHeaders: [
          'session',
          'content-type'
        ],
        exposedHeaders: [
          'Access-Control-Allow-Methods',
          'Access-Control-Allow-Headers'
        ],
        optionsSuccessStatus: 200
      };  
    postgres = getDB();  
    apollo = getApolloServer(postgres);
    
    app.use(cors(corsConfig));
    app.options('*', cors(corsConfig));
    app.use('*', authenticateUser);
    
    apollo.applyMiddleware({cors: corsConfig, app});
    server = http.createServer(app);
    apollo.installSubscriptionHandlers(server);
    
    app.get('/', async (req, res) => res.send('hello world'));
    
    server.listen(PORT, err => {
    if (err) return reject(err);
      resolve(`🚀 Server ready at http://localhost:${PORT}${apollo.graphqlPath}\n🚀 Subscriptions ready at ws://localhost:${PORT}${apollo.subscriptionsPath}`);
    })
  });
}
```

### Explanation
* Our backend lies at heroku, hence we need to enable `CORS` on our server. `corsConfig` exposes `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` to enable it. `optionsSuccessStatus` is 200 because few browser choke at 302 which is default if unspecified.
* We also allow `session` and `content-type` request headers on the `corsConfig`. We manage user session over the `session` header and `content-type` is enabled to allow `application/json` to pass-through.
* `getDB` is a singleton instance to establish a single connection to our database. We acquire a pooled connection for performance gain. We also define convenience functions over a class to interact with the database. See more at https://github.com/aakashRajur/what-up/blob/master/server/modules/db.js.
* Now that we've our postgres instance, we call our `getApolloServer` defined in [server/graphql/apollo.js](https://github.com/aakashRajur/what-up/blob/master/server/graphql/apollo.js) with this postgres instance as an argument.
* Enable `CORS` on our `express` app.
* We've defined a convenience middleware for our `express` app which would also apply to `graphql` routes as well. Essentially what it does is intercept `session` header and verify and decode it. `session` is essentially a `jwt` string. See more at [server/util/library.js](https://github.com/aakashRajur/what-up/blob/6e2c91ea4a776e2d85dfaa79d7806a7dae96ded6/server/utils/library.js#L69)
* `apollo.applyMiddleware` essentially wraps your `express` app and hooks itself onto the necessary routes. It also needs `CORS` config separately, which we provide. (This was one of the gotchas!)
* `apollo.installSubscriptionHandlers` will establish or hook up apollo `websocket` for subscriptions.
Explore more at [server/index.js](https://github.com/aakashRajur/what-up/blob/master/server/index.js)
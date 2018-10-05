> ApolloServer links you queries and your resolver to finally expose an endpoint you can hit physically.

[REFERENCE](https://www.apollographql.com/docs/apollo-server/v2/)

```jsx
const {ApolloServer} = require('apollo-server-express');
const {resolverGenerator} = require("./resolver");  
const {typeDefs} = require('./query');

function getApolloServer(postgres) {  
  return new ApolloServer({
    typeDefs,
    resolvers: resolverGenerator(postgres),
    subscriptions: {
      onConnect: async (connectionParams, webSocket) => {
        let {remoteAddress, remotePort} = webSocket._socket;
        console.info(`websocket connected to ${remoteAddress}:${remotePort}`);
      },
      onDisconnect: webSocket => {
        let {remoteAddress, remotePort} = webSocket._socket;
        console.info(`websocket disconnected from ${remoteAddress}:${remotePort}`);
      } 
    },
    context: ({req, payload}) => {
	  if (payload) {
	    const {variables} = payload;
	    return {...variables};
	  }
	  const {token, user, isExpired = false} = req;
	  return {token, user, isExpired};
	}
  });
}  
  
module.exports = {  
  getApolloServer  
};
```

### Explanation
* we import our defined schema `typeDefs` and resolvers `resolverGenerator` and provide them to `ApolloServer`.
* We also show client connection info when any client connects over `websocket`/`subscription`.
* with `context`, we can provide resolvers with additional info from `req` object of `express`. In our case we pass the header `session` to the resolvers.
* `session` is required in the resolvers as it passed on along `TaskUpdate` payload. This helps us differentiate between channels, in our case users. As a result we don't send notification belonging to one user to everyone.
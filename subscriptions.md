

> with subscriptions, we can send data to client in a schema defined format. `ApolloServer` uses `websockets` to achieve this.

## Mechanism
`ApolloServer` utilises `websockets` and `PubSub` mechanism to send data directly to the client. Client subscribes to available events described in the schema and server sends back the relevant information to client for subscribed events. `Apollo` further has provision to define channels on subscriptions. This allows isolating data within the defined channel; So subscriber on a different channel won't receive data for some other channel.

### query for subscription
```graphql
type Subscription {
	"subscription to listen to user task stat changes"
	TASKS_CHANGED(
		"session token to create a unique channel"
		token: String
	): Stat!
}
```

### resolver for subscription
```jsx harmony
const {withFilter} = require('apollo-server-express');
const getPublisher = require('../modules/publisher');
const publisher = getPublisher();

function resolverGenerator(postgres){
  return {
    Subscription: {
      [TASKS_CHANGED]: {
        subscribe: withFilter(
          (_, {token}) => {
            //extra logic to send user tasks stats as 
            //soon as a connection is established
            try {
              const user = decodeSession(token);
              publisher.notifyDeferred(TASKS_CHANGED,
                async () => ({
                  ...await getStats(user),
                  token
                })
              ); 
            } catch (e) {
              console.error(e);
            }
            //this is the main thing that is required from the resolver
            return publisher.asyncIterator([TASKS_CHANGED]);
          },
          ({[TASKS_CHANGED]: {token}}, {token: _token}) => token === _token
        )
      }
   };
}
```

### Explanation
* `withFilter` helps us add channel filter to our subscriptions.
*  `getPublisher` is provides us with a singleton instance of `PubSub` implementation to use across the server.
*  `withFilter` expects your subscription resolver as first argument and a `filter function` as second argument that infers the data being sent over `PubSub` belongs to the right channel or not. This function receives the actual `payload` and `variables` with which the client established the `websocket` connection with.
* We use client's session token itself to create custom channels for each user. We have client's session throughout the `resolverGenerator` function, which you'll see later as to how do we manage that. we pass this with subscription payload to establish channel isolation. 
* Since `Stat` type defined in graphQL schema has no `token` defined in it's type definition, It is simply filtered out and ignored while sending it to client over wire.
* You can further inspect subscriptions at [server/graphql/resolver.js](https://github.com/aakashRajur/what-up/blob/master/server/graphql/resolver.js).
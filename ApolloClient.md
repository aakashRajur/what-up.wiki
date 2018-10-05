> `ApolloClient` abstracts away all the boilerplate code to establish a `websocket` to enable subscriptions to the server. It also provides you with a convenience to simply use queries defined earlier not worry about transforming and providing `variables` etc to name few. 

```jsx
import {InMemoryCache} from "apollo-cache-inmemory";  
import ApolloClient from "apollo-client/ApolloClient";  
import {ApolloLink, split} from "apollo-link";  
import {createHttpLink} from "apollo-link-http";  
import {WebSocketLink} from "apollo-link-ws";  
import {getMainDefinition} from "apollo-utilities";  
import {API_URL, WS_URL} from "../utils/constants";  
import {parseCookie} from "../utils/library";  
  
export default function getApolloClient() {
  //create our `websocket` link to handle subscriptions
  const wsLink = new WebSocketLink({
    uri: WS_URL,
    options: {
      timeout: 600000,
      inactivityTimeout: 0,
      reconnect: true,
      reconnectionAttempts: 3
    }
  }),
  //create `httpLink` to handle queries and mutations
  httpLink = createHttpLink({
    uri: API_URL,
    credentials: 'include'  
  }),
  
  authMiddlewareHttp = new ApolloLink((operation, forward) => {
    operation.setContext(({headers = {}}) => {
      const {session} = parseCookie();
      if (!session) return headers;
      return {
        headers: {
          ...headers,
          session
        }
      }; 
    });
    return forward(operation);
  }), 
  {subscriptionClient} = wsLink;  
  
  subscriptionClient.maxConnectTimeGenerator.duration = () =>  
  subscriptionClient.maxConnectTimeGenerator.max;  
  
  return new ApolloClient({
    link: ApolloLink.from([  
      onError(
        ({graphQLErrors, networkError}) => {...} ),
      authMiddlewareHttp,  
      split(
        ({query}) => {
          const {kind, operation} = getMainDefinition(query);
          return kind === 'OperationDefinition' && operation === 'subscription';
        },
        wsLink,  
        httpLink  
      )  
    ]),
    cache: new InMemoryCache()
  });
}
```

### Explanation
* `WebSocketLink` establishes your `subscriptions` over `websocket`.
* `subscriptionClient.maxConnectTimeGenerator.duration` is set to `max` because client timesout on inactivity and closes our `websocket` connection.
* We maintain our `session` in cookies. You can send `cookies` in request but that doesn't happen if your hosting domain (github.io) is different from serving domain (herokuapp.com). Essentially you cannot access cookies belonging to a different domain. Hence we read `session` from cookies and send it over `session headers`. ***Thumbs Up for security***. `authMiddlewareHttp` handles this on every request we make through the `ApolloClient`.
* `onError` is also a middleware to enable error logging.
* `split` distributes requests to `ApolloClient` between `httpLink` and `wsLink` based on the type of operation.

See [DOCS](https://www.apollographql.com/docs/react/advanced/network-layer.html)  
Explore more at [src/graphql/client.js](https://github.com/aakashRajur/what-up/blob/master/src/graphql/client.js)
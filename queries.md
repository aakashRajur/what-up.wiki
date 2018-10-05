```jsx
import gql from "graphql-tag";

export const FETCH_TASKS = gql`
  query fetchTasks($filter: String!, $timestamp: String){
    tasks(filter: $filter, timestamp: $timestamp) {
      id, 
      description, 
      status, 
      created, 
      updated
    }
  }`
;

export const ADD_TASK = gql`  
 mutation addTask($description: String!) {
   add(description: $description)
 }`
;
```

### Explanation
* `gql` translates our query string to an object with all the necessary details for `ApolloClient` to make requests. You can try `console.log` on `FETCH_TASKS` or `ADD_TASK`.
* Explore other queries on https://github.com/aakashRajur/what-up/blob/master/src/graphql/query.js
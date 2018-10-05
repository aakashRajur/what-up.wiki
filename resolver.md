
source can be found at https://github.com/aakashRajur/what-up/blob/master/server/graphql/resolver.js
 > here we link our abstract `graphQL` schema with code that actually provides you data in the defined format.
 ```jsx harmony
 function resolverGenerator(postgres) {
   return {
     Query: {
       tasks: async (root, {filter, timestamp}, context) => {
         return postgres.getTasks(context.user, filter);
       }
     },
     Mutation: {
       add: async (root, {description}, context) => {
         let result = await postgres.addTask(context.user, description);
         return result.add_task;
       } 
     }
   };
}
 ```
### Explanation
* `ApolloServer`which is our `graphQL` engine here, expects an object which has functions corresponding to those functions defined in the schema (https://github.com/aakashRajur/what-up/wiki/graphQL).
* A `const` object can also be defined and exported. We use a function is this case to provide `postgres` handle which is actually responsible for handling our requests.
* PG DB setup file is located at [what-up-db.sql](https://github.com/aakashRajur/what-up/blob/master/server/utils/what-up-db.sql). This file is run on DB setup which will create all convenience routines to perform business operations.
* We define `Query -> tasks` and `Mutation -> add`, previously. Corresponding to that, we define functions with same name in the object returned by this function. 
* These functions can be a normal function or async/promise functions. `ApolloServer` expects you to return the result in the same shape as described in your schema. You can pass additional key but they will be ignored unless included in the schema as well.
* you can further explore the file at [server/graphql/resolver.js](https://github.com/aakashRajur/what-up/blob/master/server/graphql/resolver.js).
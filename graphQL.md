https://graphql.org/
> GraphQL is a query language for APIs and a runtime for fulfilling those queries with your existing data. 

It's a spec that gives the ability to organise and maintain data flows while standardising API endpoints. With all the organisation and standardisation, it allows you to write documentation as you develop, caching of data at application layer rather than transport layer and extend your already made existing resource requests.

```graphql  
"possible states any task can be in"  
    enum TASK_STATUS {  
        CREATED,  
        COMPLETED,  
        CANCELLED  
    }  
      
    "data structure to represent a task"  
    type Task {  
        "task generated ID"  
        id: String!,  
        "task description set by user"  
        description: String!,  
        "status of the task, can be any one of TASK_STATUS"  
        status: TASK_STATUS  
        "timestamp when this task was created"  
        created: String!,  
        "timestamp when this task was last updated"  
        updated: String!  
    }
      
    "root query schema"  
    type Query {
        "list of all tasks belonging to the user"  
        tasks(  
            "task filter, can be on of TASK_STATUS"  
            filter: String,  
            "timestamp to invalidate cache"  
            timestamp: String  
        ): [Task],  
        "create or restore user session"  
        session: String!  
    }  
  
    type Mutation {  
        "add new task for the user, returns the taskID"  
        add(  
            "description of the new task"  
            description: String!  
        ): String! 
    } 
```
### Explanation:
* `type Task` is a data-type. So is `TASK_STATUS`(specifically enum).
* `query` is a list of `GET` requests.
* `mutation` is a list of `POST` requests.
* `query` and `mutation` have methods defined within themselves with arguments defined along with their respective types. They can be compound types as well.
* string enclosed in double-quotes describe each segment of the schema.
* `query -> tasks` method fetches list of all `Tasks`. 
	* `filter` is used to limit the list `Tasks` of type defined in `enum TASK_STATUS` defined above. (Please note that the `query` ideally should be taking `TASK_STATUS` as the type for `filter`, the case not being here because `react-apollo` doesn't support enums out of the box)
	* `timestamp` is used for cache-busting.
* `mutation -> add` method adds new task to user's task-list. 
	* `description` is any string that describes user's new task.
	* new task is automatically assigned `CREATED` TASK_STATUS upon addition.
* You can further explore the schema at [server/graphql/query.js](https://github.com/aakashRajur/what-up/blob/master/server/graphql/query.js)
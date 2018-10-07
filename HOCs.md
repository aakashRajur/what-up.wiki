Apollo allows you to run queries, mutations or subscriptions in two ways:
1. Using `Query` component
```jsx harmony
const TaskList = ({ tasks }) => (
  <Query query={FETCH_TASKS}>
    {({ loading, error, data }) => {
      if (loading) return "Loading...";
      if (error) return `Error! ${error.message}`;

      return data.tasks.map(...);
    }}
  </Query>
);
```
2. Using `HOC` component with Apollo's `graphql`

```jsx harmony
import {graphql, compose} from 'react-apollo';  
import {  
  ADD_TASK, 
  FETCH_TASKS
} from "./query";
import Task from "../Task/Task";
import Input from "../Input/Input";

export const withQueryTasks = graphql(FETCH_TASKS, {  
  props: ({data = {}}, ...rest) => ({...data, ...rest}),  
  skip:({action}) => (action === 'SESSION_EXPIRED')  
});

const TaskList = withQueryTasks(
  function({tasks,error,loading}){
    if(error) return (/*error view*/...);
    if(loading) return (/*loading view*/...);
    return tasks.map((task, index) => <Task {...task} index={index} key={index}/>);
  }
);

export const withNewTaskAddition = graphql(ADD_TASK, {  
  props: ({mutate}, result) => ({addNewTask: mutate, result}),  
  options: ({newTask, onDone}) => ({  
    variables: {description: newTask},
    onCompleted: onDone,
    onError: onDone  
  })  
});

const NewTask = withNewTaskAddition(
  function({mutate}){
    function NewTask({newTask, onChange, addNewTask, ...rest}) {
      //suppress react warnings, ignore!
      let inputProps = {...rest};
      delete inputProps.onDone;
      return (
      <Input value={newTask} onChange={onChange}
             onValueReturn={addNewTask} {...inputProps}/>
       );
     }
   }
);
```

### Explanation
* The second method was chosen because IMO it is much cleaner approach where we have our prop forwarding logic abstracted away from the component that is supposed to consume it.
* This is a much simplified example. In the actual source, We've defined classes and exported them wrapped in these `HOC`.
* `Query HOC` provide you data, while `Mutation HOC` provide a function to trigger that `mutation`.

Explore more at [src/graphql/hoc.js](https://github.com/aakashRajur/what-up/blob/master/src/graphql/hoc.js)
[Method 1 DOC](https://www.apollographql.com/docs/react/essentials/queries.html)
[Method 2 DOC](https://www.apollographql.com/docs/react/api/react-apollo.html#graphql)

## React Apollo's `compose`
[`compose`](https://www.apollographql.com/docs/react/api/react-apollo.html#compose) allows us to chain multiple queries or mutation on top of each other as HOCs.
```jsx harmony
import {compose, graphql} from 'react-apollo';

export const withTaskMutations = compose(...[{
  mutation: CANCEL_TASK,  
  prefix: 'cancel',  
  args: ({id}) => ({id})  
}, {  
  mutation: EDIT_TASK,  
  prefix: 'edit',  
  args: () => ({}),  
  dynamic: true  
}, {  
  mutation: UPDATE_TASK,  
  prefix: 'update',  
  args: ({id, status}) => ({  
  id, status: status === TASK_CREATED ?  
  TASK_COMPLETED : TASK_CREATED  
 })  
}].map(({mutation, prefix, args, dynamic}) => graphql(mutation, {
  props: ({mutate}, result) => {
    return ({
      [`${prefix}Task`]: dynamic ? props => mutate({variables: {...props}}) : mutate
      [`${prefix}Result`]: result ? result.data : null
    })  
  },
  options: props => ({variables: args(props)})  
})));
```

### Explanation
* We compose these `mutations` because`Task` component consumes all of them.
* `map` is being used to construct the composition because they have similar prop forwarding.
* with `prefix`, the trigger fn of the mutation `mutate` is renamed to `cancelTask`, `editTask` and `updateTask` respectively for each triggers. So are it's results.
* with `args` we isolate the props which the `HOC` will receive and also transform it any way if possible.
* `HOC` can directly receive `mutation variables` through `props` or can be override by passing arguments explicitly to the trigger `mutate`. The key `dynamic` is used for this very purpose, wherein we simply forward the `trigger` if variables for the `mutation` is received from the `props` or forward a new function that will receive variables as an arg and call the trigger `mutate` with them.
# Get the code

If you'd like to follow along (which we suggest), get the code from the boilerplate repository.

```
https://github.com/baldwinjj/react-tutorial.git --branch boilerplate
```

If you'd like to get the completed code for this section

```
https://github.com/baldwinjj/react-tutorial.git --branch components
```

If you have already cloned the repository once

```
git fetch
checkout <branchname>
```

# Tutorial

In this section, we are going to start to develop the presentational React components for our TODO app.

## Design

When designing a website, a good place to begin is to draw out the UI for your project. Once the page is drawn out, break up your project into realistic chunks. For a TODO app that might be one big component that contains everything, a component that contains the list of todo items, a component for each TODO item, and a component for TODO inputs.  So here are the components we need:

* App component (already mostly written)
* Input component
* List component
* Todo component

## Create Fake State Data

Later we'll use a library called Redux to manage our state data, but for now let's just create some fake data so that our TODO list displays something. Copy the following into `./src/App.js`:

```
const fakeState = {
  todos: [{
      title: 'boilerplate',
      complete: true
    },{
      title: 'components',
      complete: false
    },{
      title: 'style',
      complete: false
    },{
      title: 'redux',
      complete: false
    }]
}
```

## Create Input Component

Create a new file called `Input.js` in `./src/components`. This component will contain the input field and submit button for adding TODOs to our list. The code should look something like this:

```
import React from 'react'

const Input = () => (
  <form>
    <label>
      Add TODO: 
      <input type="text" name="name"/>
    </label>
    <input type="submit" value="Submit" />
  </form>
)

export default Input

```

We can add this to our project by importing the new component into the _App_ component and putting it between __App__'s div tags.

```
import List from './List'

...

const App = () => (
  <div>
    <Input/>
  </div>
)
```

## Create List

List should generate a list of Todo Elements from our _fakeState_. _App_ will pass the raw data to _List_ through _List_'s props parameter. Remember how each of our components are functions? Each functional element in React has a parameter called props which is an object that can be modified by that component's parent. In this case _App_ passes the list of todos like so:

```
const App = () => (
  <div>
    <Input/>
    <List todos={fakeState.todos}/>
  </div>
);
```

_List_ receives the todos through its props:

```
const List = (props) => (
...
)
```

Now that the todos are available in _props.todos_, let's create the Todo component which knows how to generate each todo with a checkbox. Later, we'll make _List_ generate a list of such components. Create a file in `./src/components/` called `Todo.js`. `Todo.js` will also receive props, only this time it will be only one todo data entry. Implement Todo like so:

```
import React from 'react'

const Todo = (props) => (
  <label>
    {props.todo.title}
    <input type="checkbox" name={props.todo.title} checked={props.todo.complete}/>
  </label>
)

export default Todo
```

Now we can finish _List_. We'll have it iterate through the _todos_ array and create a new _Todo_ component for each todo listed in the raw data.

```
import React from 'react'
import Todo from './Todo'

const List = (props) => (
  <ul>
    {props.todos.map((todo, i) =>
      <li key={i}>
        <Todo todo={todo}/>
      </li>
    )}
  </ul>
)

export default List
```

If run our app with `npm start` and navigate to the localhost:8080 you should see all of our newly created components. They aren't pretty, but it works.

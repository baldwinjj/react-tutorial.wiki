# Tutorial

Now we're going to add some styles to our TODO App. Lets add a directory called `styles` in `./src/`. This is where we'll place our CSS files. 

## App styles

First let's write the CSS for the App component:

```
.app {
  display: inline-block;
  padding: 3em;
  border-radius: 10px;
  background: #ffe5aa;
  margin: auto;
  box-shadow: 5px 5px 5px #aaaaaa;
}
```

Now we need to import the CSS into our component just like we did our other dependencies.

```
import style from '../styles/App.css'
```

Finally we add the newly created _.app_ class to the App component with the className property.

```
const App = () => (
  <div className={style.app}>
    <Input/>
    <List todos={fakeState.todos}/>
  </div>
);
```

It's as easy as that!

## Input

```
./src/styles/Input.css

.text {
  padding: 10px;
  border: none;
  border-bottom: solid 2px #c9c9c9;
  transition: border 0.3s;
  background: none;
}
.text:focus,
.text.focus {
  border-bottom: solid 2px #969696;
  outline: 0;
}

.button {
  border-radius: 50%;
  border: 0;
  font-weight: bold;
  width: 50px;
  height: 50px;
  padding: 0;
  background: #cb4e4e;
  color: #fff;
  box-shadow: 0 3px #ab3c3c;
}
```

```
./src/components/Input.js

import style from '../styles/Input.css'

const Input = () => (
  <form>
    <input className={style.text} type="text" name="name"/>
    <input className={style.button} type="submit" value="Submit" />
  </form>
)

```

## List

```
./src/styles/List.css

.list {
  list-style-type: none;
}
```

```
import style from '../styles/List.css'

const List = (props) => (
  <ul className={style.list}>
    {props.todos.map((todo, i) =>
      <li key={i}>
        <Todo todo={todo}/>
      </li>
    )}
  </ul>
)
```

You can prefetch data from the server and preload the redux store, so your content is ready when served to client. Useful for SEO, i18n, and more. 

```js
import React from 'react'
import { connect } from 'react-redux'
import { fetchTodo } from './todoReducer'

const TodoListView = ({ todo }) => (
  <div className="todo-list-view">
    <ul>
    { todo.list.map((t, i) => (
     <li key={i}>{t}</li>
    )) }
    </ul>
  </div>
)

TodoListView.loadData = (store, req) => {
  return store.dispatch(fetchTodo())
}

const mapStateToProps = state => ({
  todo: state.todo
})

export default connect(mapStateToProps)(TodoListView)

```
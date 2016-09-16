1. Import firebase helper and user action

```js
import { isauth, user } from '../../firebase.js';
import { isAuth, login, logout, addMovie } from '../../actions/user';
```

2. On `componentWillMount`check authentication

```js
componentWillMount() {
  this.props.isAuth();
  ...
}
``` 

3. You can add handle methods

```js
<pre>
  {(() => {
    if (this.props.user.movies) {
      return Object.keys(this.props.user.movies).map((id, key) => {
        const movie = this.props.user.movies[id];
        return (
          <span key={key}>
            <span>{movie.title} - {movie.id}</span>
            <br/>
          </span>
        );
      });
    } else {
      return (<span>nothing here</span>);
    }
  })()}
</pre>

{(() => {
  if (this.props.user.isAuth) {
    return (<button onClick={this.handleLogout.bind(this)}>logout</button>);
  } else {
    return (<button onClick={this.handleAuth.bind(this)}>login</button>);
  }
})()}
```
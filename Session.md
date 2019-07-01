## What is session?
A session can be defined as a server-side storage of information that is desired to persist throughout the user's interaction with the web site or web application. 
## Integrate with nodejs
### Install [express-session](https://www.npmjs.com/package/express-session)
```bash
npm i --save express-session
``` 
### Initialize
```js
...
const session = require('express-session');
...
app.use(session({
    secret: 'A random secret', // for salt encrypt session
    resave: false, // session will not be save on every request
    saveUninitialized: true, // ensure 
    cookie: {
        secure: true // this mean that use cookie for only https
    } //
}));
```
### Usage
Write to session
```js
app.post('/login', (req, res) => {
    ...
    if (user && user.password === password) {
        req.session.isLoggedIn = true; // mark that user logged in and it save to cookie
        req.session.userId = user.id; // store user id
        res.redirect('/');
    }
    ....
});
```
Read from session
```js
app.get('/protectedRoute', (req, res) => {
    const isLoggedIn = req.session.isLoggedIn = true; // get info from session
    const userID = req.session.userId = user.id; // get user id to fetch user data
});
```
### Save session with mongodb
1. install [connect-mongodb-session](https://www.npmjs.com/package/connect-mongodb-session)
    ```bash
    npm i --save connect-mongodb-session
    ```
2. setup
    ```js
    const MongoDBSession = require('connect-mongodb-session')(session);
    const sessionStore = new MongoDBSession({
        uri: '', //input uri to connect to mongo db
        collection: 'session'
    });
    //add store property to session constructor
    app.use(session({
    secret: 'A random secret', // for salt encrypt session
    resave: false, // session will not be save on every request
    saveUninitialized: true, // ensure 
    store: sessionStore
    }));
    ```
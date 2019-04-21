### Concept
A template engine enables you to use static template files in your application. At runtime, the template engine replaces variables in a template file with actual values, and transforms the template into an HTML file sent to the client  
Popular template engine : [pug](https://pugjs.org/api/getting-started.html), [Mustache](https://www.npmjs.com/package/mustache), [ejs](https://www.npmjs.com/package/ejs)  
Comparetitive : [here](https://strongloop.com/strongblog/compare-javascript-templates-jade-mustache-dust/)  

### How to: (example using pug) 
#### Install
```bash
npm install pug --save
```
#### setup
* views, set the template file are located : 
```js
app.set('views', './views')
```
* view engine, set the template engine to use:
```js
app.set('view engine', 'pug')
```
#### usage
Create file in views folder with name index.pug
```pug
html
  head
    title= title
  body
    h1= message
```
then create route to that file
```js
app.get('/', function (req, res) {
  res.render('index', { title: 'Hey', message: 'Hello there!' })
})
```


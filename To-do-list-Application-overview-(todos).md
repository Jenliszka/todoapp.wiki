The To-do app was created using the MVC architectural pattern

### Controller:
The controller handles incoming requests. In a web framework, this would be a declaration of specific URLs that map to specific functionality that composes your request.
### Model:
This is what your data looks like on the back end. In our app this includes such functions as:
* Model.read() Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against.
* Model.create() which creates a new todo model.
### View:
This is the HTML template that is returned after your request is resolved. If the request is successful, you should get a page with your friends. Otherwise, you might get a 404 ‘Not found’ page.

## Dependencies: 
### Node modules:
* [todomvc-common](https://www.npmjs.com/package/todomvc-common) npm package
* todomvc-app-css[todomvc-app-css](https://github.com/tastejs/todomvc-app-css)
###Test:
* Dev dependencies: jasmine-core
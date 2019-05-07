## Routing

### Dynamic paths
If you define a new subclass of `RootController`, cuis web will recognize it in the routes on the fly, for example if you have `BooksController>>#index: aRequest`, it will allow you to perform `GET /books/index`.

### Static paths

> ⚠️ Static paths are handled before Dynamic paths, so if you have both pointing to the same endpoint, the static will handle it first.

Another way to define an explicit way to handle a request is to define an static path, to do this cuis web have `StaticPath` objects which represents rules to handle requests given a url and how to do this.

For example, to define how to handle `GET /books/new`, you have to define a subclass of `StaticPath` which must define two methods:

1. On the class side `#canHandle: aRequest`, you could say that it should handle the request if the url fulfill some condition(s).
2. On the instance side `#handle` which defines what to do with the request.

All the `StaticPath` objects have the request as internal collaborator.

Summing it up:

`StaticPath subclass: #NewBooksPath`
```
NewBooksPath class>>#canHandle: aRequest
    ^ aRequest url = '/books/new'
```
```
NewBooksPath>>#handle
    ^ BooksController new :: new: request
```
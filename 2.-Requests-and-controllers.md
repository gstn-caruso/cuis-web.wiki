Here we'll learn how to handle requests and how to define controllers.

## Request

The web request is represented by the `WebRequest` object, it contains lot of useful information, like:
* Url.
* [HTTP Method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) used by the client.
* Headers.
* Protocol.
* Multipart fields.

And more, you can check `WebRequest` hierarchy.

This object is taken by the `DynamicRoutingWebServer` and assigned to the corresponding `Path` object.

## Controller

Usually, `Path` handlers delegates the job to a controller. `RootController` is the base class of controllers in Cuis Web.

Controllers usually will have a method for each endpoint, like #new, #index, #show, and many more.
Here is an example of an index:

```
GET /books/index

BooksController>>#index: aRequest
	| heading |
			
	heading := Heading with: 'Welcome to our Book store!'.

	^ self respondSuccessfully: request 
               with: heading
```

Here are two new elements:

- `Heading` object, which represents an `H1` html element. You can know more about it [[Here|HTML-Elements]].
- `RootsController>>#respondSuccessfully: aRequest with: htmlContent` which is usually the successful response for a request. 
  - If you want to respond with another kind of response, you can check WebRequest responses protocol.
  - `htmlContent` external collaborator is an object that will receive `#render` message and should return plain html.
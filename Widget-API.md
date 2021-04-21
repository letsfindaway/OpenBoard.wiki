OpenBoard provides an API for interaction between JavaScript widgets and the OpenBoard application.

## API interaction patterns

The API allows four types of interactions:

* **Properties** are simple variables, which are mirrored to the JavaScript engine and can be read by widgets. Note that properties are read-only. Value changes cannot be forwarded from the widgets to the OpenBoard application.
* **Signals** are triggers sent by the OpenBoard application to the widgets. They can also carry parameters.
* **Slots** provide the other direction: They are sent from the widgets to the OpenBoard application. They can also carry parameters.
* **Functions** can be invoked from a widget and are processed by the OpenBoard application. In contrast to slots, functions can have a return value, which is provided asynchronously to the widget.

There are several API objects providing distinct sets of functions, which are described below. Each API is accessible as a global variable through the `window` object.

### Properties

API properties can be accesses just as variables. Their value reflects the value of the property in the OpenBoard application.

Example:

```javascript
var width = window.widget.width;
```

### Signals

Signals are asynchronous events sent from the OpenBoard application to a widget. Currently the APIs don't contain such events.

### Slots

Slots are asynchronous events sent from a widget to the OpenBoard application. They can be triggered by a function invocation.

Example:

```javascript
window.sankore.setPreference("key", "value");
window.widget.openURL("https://www.openboard.org");
```

### Functions

Functions are similar to slots, but return a value. In contrast to the WebKit based widget API, the result is delivered asynchronously. It can be delivered in a callback or a `Promise`.

Examples:

```javascript
// use callback
window.sankore.preference("key","default",function(value){
    // do something with value
});

// use Promise
window.sankore.async.preference("key","default").then(value => {
    // do something with value
});

// use async/await
async function myFunc() {
    var value = await window.sankore.async.preference("key","default");
    // do something with value
}
```

## The `widget` API
 
The `widget` API provides access to basic properties of a widget. It contains the following properties:

* `window.widget.id`<br>
  The id of the widget as taken from the widget metadata.
* `window.widget.name`<br>
  The name of the widget as taken from the widget metadata.
* `window.widget.description`<br>
  The description of the widget as taken from the widget metadata.
* `window.widget.author`<br>
  The author of the widget as taken from the widget metadata.
* `window.widget.authorEmail`<br>
  The author e-mail address of the widget as taken from the widget metadata.
* `window.widget.authorHref`<br>
  The author web page address of the widget as taken from the widget metadata.
* `window.widget.version`<br>
  The version of the widget as taken from the widget metadata.
* `window.widget.width`<br>
  The actual width of the widget.
* `window.widget.height`<br>
  The actual height of the widget.

Additionally it provides the following slot:

* `window.widget.openURL(string)`<br>
  Open the given URL in the built-in browser.

Just for completeness, there is also an obsolete interface to a preference API available at `window.widget.preferences`. Please use instead the `sankore.preferences` API below.
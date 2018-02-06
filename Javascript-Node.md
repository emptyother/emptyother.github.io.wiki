## Error types

ECMA-262, 3rd Edition actually specifies seven error object types. These are used by the JavaScript engine when various error conditions occur and can also be manually created:

* __Error__ – base type for all errors. Never actually thrown by the engine.
* __EvalError__ – thrown when an error occurs during execution of code via eval()
* __RangeError__ – thrown when a number is outside the bounds of its range. For example, trying to create an array with -20 items (new Array(-20)). These occur rarely during normal execution.
* __ReferenceError__ – thrown when an object is expected but not available, for instance, trying to call a method on a null reference.
* __SyntaxError__ – thrown when the code passed into eval() has a syntax error.
* __TypeError__ – thrown when a variable is of an unexpected type. For example, new 10 or "prop" in true.
* __URIError__ – thrown when an incorrectly formatted URI string is passed into encodeURI, encodeURIComponent, decodeURI, or decodeURIComponent.


## Create your own error type that inherits from Error

	function MyError(message){
		this.message = message;
	}
	MyError.prototype = new Error();
	throw new MyError("Hello world!");

## Localstorage, calculate size

Source: http://stackoverflow.com/questions/11613604/how-to-get-total-html5-storage-size-used-by-current-application

Size:

    unescape(encodeURIComponent(JSON.stringify(localStorage))).length

Remaining size:

    var limit = 1024 * 1024 * 5; // 5 MB
    var remSpace = limit - unescape(encodeURIComponent(JSON.stringify(localStorage))).length;


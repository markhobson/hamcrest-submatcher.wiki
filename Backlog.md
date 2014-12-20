* Implement `Submatcher.describeTo`
* Handle exceptions from proxy method invocation
* Add tests for final sub-property types
* Add tests for primitive sub-property types
* Check for `then()` being invoked twice before a `such()`
* Check for multiple `then().*` methods being invoked
* Check for `such()` being invoked before `then()`
* Check for unfinished `then()` invocations
* Add tests for multiple sub-properties
* Add tests for nested sub-properties
* Centralise `invokedMethod` static
* Make `invokedMethod` thread local
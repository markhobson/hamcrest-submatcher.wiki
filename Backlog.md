* Add tests for supertype matchers
* Add tests for final sub-property types
* Check for `that()` being invoked twice before a `such()`
* Check for multiple `that().*` methods being invoked
* Check for unfinished `that()` invocations
* Add tests for multiple sub-properties
* Add tests for nested sub-properties
* Make `SpyHolder` thread local
* Add tests for matches/mismatch when invocation throws exceptions other than `InvocationTargetException`
* Make `Submatcher` extend `FeatureMatcher`
* Cache actual value in `Submatcher` for non-idempotent method invocations (introduce a `CachingFeatureMatcher`)
* Rename `Submatcher` -- it itself takes a submatcher!
* Document invoking methods with arguments

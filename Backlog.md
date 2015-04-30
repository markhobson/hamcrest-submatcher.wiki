* Make `HasValueMatcher` extend `FeatureMatcher`
  * Make `MethodInvocation` generic
  * Handle invocation exceptions in `featureValueOf`
* Add tests for supertype matchers
* Add tests for final method value types
* Check for `that()` being invoked twice before a `such()`
* Check for multiple `that().*` methods being invoked
* Check for unfinished `that()` invocations
* Add tests for multiple method values
* Add tests for nested method value
* Make `SpyHolder` thread local
* Add tests for matches/mismatch when invocation throws exceptions other than `InvocationTargetException`
* Cache actual value in `HasValueMatcher` for non-idempotent method invocations (introduce a `CachingFeatureMatcher`)
* Document invoking methods with arguments

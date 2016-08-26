## ExceptionExtensions

A set of extension methods for `Exception`.

### Methods

* `Flatten` : walks the `InnerException` collection and flattens all located exceptions into a single string with CR/LF separators for each `Message`. Can optionally include the stack trace.
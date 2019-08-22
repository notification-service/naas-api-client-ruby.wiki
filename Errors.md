The errors have a single purpose: **To provide a consistent Error modeling and messaging.**

We will define a handful of errors throughout the client, but expose only a few. This permits us to:

* Capture any underlying exceptions thrown by third-party tools (Faraday or other) and re-package them as our own internal error interface (with full stack trace)
* Throw consistent exceptions in exceptional cases. This means the API client producers will have a specified set of Exceptions they can look for and properly handle in their underlying applications or use cases.
* The errors will have a consistent body as well as signature (Tagged Logging)
* It wraps the standard library for logger and permits us to provide a consistent `progname` to the blocks
* It can be output to a specified log or to `STDOUT` (This is helpful in case a client wants all logs in a single file, separate files, or redirected to their console)
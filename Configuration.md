The configuration has a single purpose: **To provide the highest level access to necessary objects.**

This will handle how we should interact with the API.

* It will take in the `API_HOST` - this is the host you want to use. (`Client.api_host`)
* It will take in the `ACCESS_TOKEN` - this is the token used for secure access (`Client.access_token`)
* It can set default `HTTP` headers or attributes (Content Negotiation)
* It configures how to retrieve the `routes` (`Client.routes`)
* It configures how to connect to the service (`Client.connection`)
* It provides helper mechanisms to make _requests_ with corresponding delegated `Response` objects (`Client.get`, `Client.put`, `Client.post`, `Client.patch`, `Client.head`, `Client.options`, `Client.delete`)
* It providers helper mechanisms for the Logging
  * `Client.request_logger`
  * `Client.request_cache_logger`
  * `Client.application_logger`

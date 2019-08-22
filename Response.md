The response has a single purpose: **To wrap the response from the HTTP Request.**

This will take the response from the [Request](https://github.com/quicksprout/naas-api-client-ruby/wiki/Configuration) and wrap it in a `Response` object that provides helpful methods. It can:

* Return the `body`
* Return a shortcut to the design patterns in the API - `data_attributes` for example.
* Return helper methods to access `pagination` from either the `body` or the `headers`. This permits the response to provide pagination information on _binary_ (non-json) responses where there is no embedded pagination in the body. The signatures of pagination are the same in either place.
* Return helper methods to access `links` from either the `body` or the `headers`. This permits the response to provide links information on _binary_ (non-json) responses where there are no embedded links in the body. The signatures of links are the same in either place.
* Provider wrapper methods to the HTTP headers
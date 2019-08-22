The domain models have a single purpose: **To serialize a response from a specified format**.

> This will typically be JSON, but the API could support output in different formats (CSV, PDF, etc) or schemas within those formats

This means it will take a response body from a [Request Model](https://github.com/quicksprout/naas-api-client-ruby/wiki/Request-Models) and then transform the response into a usable object format.

* It will contain helper methods that match the corresponding request models, only the response will be the serialized domain model and now the raw response.
* It can perform streaming pagination, where it can `auto_paginate` - this will follow the `next` links and collate all results into a single domain model.
* It can return the object as varying primitive structures (`Array`, `Hash`, `JSON`, etc)
* It will properly typecast the data from the response (`Date`, `DateTime`, `Boolean`, `String`, `Integer`, `Float`, `Decimal`, `Object`, etc)
* It will setup proper associations through foreign key relationships. 
* Given the design patterns in the API, there can be:
  * `CollectionResponse` - this is the general collection response that will include `pagination`, `links`, `query`, and `data` (`Array`)
  * `InstanceResponse` - this is the general instance response that will include `pagination`, `links`, `query`, and `data` (`Hash`).
* There are models for design patterns used throughout the API:
  * `Pagination`: This can be parsed from an HTTP header or the JSON response body. It will normalize and return a simple object to work with pagination.
  * `Links`: This can be parsed from an HTTP header or the JSON response body. It will normalize and return a simple object to work with links.
  * `Query`: This can be parsed from the Query String or the JSON response body. It will normalize and return a simple object to work with query (filters, facets, etc).
  * `Errors`: This will be parsed from the HTTP status code or the JSON response body. In the case of `4XX` level errors we can return a collection of `ErrorItems`/`ErrorItem` domain models with specific information on the application errors.

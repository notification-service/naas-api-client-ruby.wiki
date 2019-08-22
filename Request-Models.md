The request models have a single purpose: **To handle the HTTP request**.

This means it will find the corresponding Route from the routes, then it will take in all necessary parameters to issues the request. Some notes here:

* It will adhere to HTTP content negotiation. If you make a request for something as `text/csv` then the response body will be that content. It will be up to the models to serialize _from_ the format accordingly.
* It can handle _bang_ finder methods (`Projects.find_by_id!(id)`) where the result, if not 200, will raise an exception of `Naas::Errors::RecordNotFoundError`.
* It can handle _regular_ finder methods (`Projects.find_by_id(id)`) where the result, if not 200, will return `null` (and write an error to the specified application logger).

What it is not:

* It will not perform streaming pagination. That will be done from those calling into the request (the domain models)
* It will not transform the object into anything. This is handling the raw HTTP Response.
The connection has a single purpose: **To manage the connection to the underlying service.**

This will take in the options from the [Configuration](https://github.com/quicksprout/naas-api-client-ruby/wiki/Configuration) to make a connection to the service. It will:

* Handle the HTTP headers
* Handle the connection
* Handle the timeout rules
* Handle the retry rules
* Handle the HTTP Authorization
* Handle the HTTP User-Agent
* Handle the raw request logger

The only job of this is to ensure we can connect to the service. We can apply different rules for timeouts, retries, etc.
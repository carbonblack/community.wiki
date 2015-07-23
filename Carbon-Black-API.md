# Carbon Black API Overview

At a high level, the APIs provided by Carbon Black can be grouped into two buckets: *read* APIs that provide access to query the data and telemetry collected by Carbon Black, and *write* APIs that provide the ability to inject new threat intelligence into the server (*feeds*) and control sensors monitored by Carbon Black (*Live Response*).

The read API is actually comprised of two complementary APIs: a web-based REST API that provides access to query the information about every process, binary, sensor and threat intelligence hit stored in Carbon Black, and a streaming API that provides real-time sensor telemetry as it arrives at the server. You can think of the REST API as a pull interface, whereas the streaming API pushes telemetry data to your program.

## Documentation Resources

* [Carbon Black REST API endpoints](https://github.com/carbonblack/cbapi/blob/master/client_apis/README.md)
* [Live Response API](https://github.com/carbonblack/cbapi/blob/master/sensor_apis/README.md)
* [Carbon Black Feed documentation](https://github.com/carbonblack/cbfeeds/blob/master/README.md)
* [Carbon Black query syntax](https://github.com/carbonblack/cbapi/raw/master/client_apis/docs/query_overview.pdf)

## API Language Bindings

* Official Carbon Black Python API bindings - [REST API](https://github.com/carbonblack/cbapi/tree/master/client_apis/python)
* Official Carbon Black C# API bindings - [REST API](https://github.com/carbonblack/cbapi/tree/master/client_apis/csharp)
* Elixir language bindings - [REST API](https://github.com/redvers/cbclientapi), [Streaming API](https://github.com/redvers/cbserverapi) (Author: [Redvers Davies](https://github.com/redvers))
* Python ORM-style language bindings - [REST API](https://github.com/jgarman/cbapi2) (Author: [Jason Garman](https://github.com/jgarman))

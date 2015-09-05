# Introduction

At a high level, the APIs provided by Carbon Black can be grouped into two buckets: *read* APIs that provide access to query the data and telemetry collected by Carbon Black, and *write* APIs that provide the ability to inject new threat intelligence into the server (*feeds*) and control sensors monitored by Carbon Black (*Live Response*).

The read API is actually comprised of two complementary APIs: a web-based REST API that provides access to query the information about every process, binary, sensor and threat intelligence hit stored in Carbon Black, and a streaming API that provides real-time sensor telemetry as it arrives at the server. You can think of the REST API as a pull interface, whereas the streaming API pushes telemetry data to your program.

## Getting Started

To get started, you need to acquire a REST API token from the Carbon Black user interface. Log into your Carbon Black server and click your name on the black bar in the top right corner. A popup will appear; click Profile to jump to your user profile page. From there, on the left hand side, you will see a link for API Token. Click that link and a textbox will appear populated with your user’s API token. Each user receives their own, unique API token. This token has the same power and privileges attached to your user and does not expire; so protect it like a password! If your API token is compromised, you can generate a new token by clicking the Reset API Token button; this will also revoke your old, compromised token so it can no longer be used to authenticate to the server.

# Documentation Resources

* [Carbon Black REST API endpoints](https://github.com/carbonblack/cbapi/blob/master/client_apis/README.md)
* [Live Response API](https://github.com/carbonblack/cbapi/blob/master/sensor_apis/README.md)
* [Carbon Black Feed documentation](https://github.com/carbonblack/cbfeeds/blob/master/README.md)
* [Carbon Black query syntax](https://github.com/carbonblack/cbapi/raw/master/client_apis/docs/query_overview.pdf)

# API Language Bindings

* Official Carbon Black Python API bindings - [REST API](https://github.com/carbonblack/cbapi/tree/master/client_apis/python)
* Official Carbon Black C# API bindings - [REST API](https://github.com/carbonblack/cbapi/tree/master/client_apis/csharp)
* Elixir language bindings - [REST API](https://github.com/redvers/cbclientapi), [Streaming API](https://github.com/redvers/cbserverapi) (Author: [Redvers Davies](https://github.com/redvers))
* Python ORM-style language bindings - [REST API](https://github.com/jgarman/cbapi2) (Author: [Jason Garman](https://github.com/jgarman))
* Go language bindings - [Streaming API](https://github.com/sedarasecurity/gocbapi)
* PHP language bindings - [REST API](https://github.com/javabudd/CbApi) (Author: [Andy O'Brien](https://github.com/javabudd))

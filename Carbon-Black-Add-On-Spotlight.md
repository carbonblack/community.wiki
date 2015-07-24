Listed below are some examples of customers & partners releasing open source add-ons using the Carbon Black APIs.

## Add-ons

Add-ons are standalone apps (command line or web-based) that use the Carbon Black API.

* [CarbonBlack Live Response from the comfort of your own terminal](https://github.com/byt3smith/cblrconsole)
* [Multithreaded threat Intelligence hunter-gatherer](https://github.com/byt3smith/Forager)
* [Live analysis of SSL certificates](https://github.com/redvers/sslanalyze)

## Connectors

Connectors provide an ability to integrate Carbon Black with another security appliance or service. These connectors can ingest data from a third party product, take action on endpoints using Live Response based on an alert from another product, or provide enhanced context from the Carbon Black data. There are lots of ways that Carbon Black can take advantage of your existing infrastructure!

* [iSIGHT Threat Intelligence](https://github.com/carbonblack/cb-isight-connector)
* [Carbon Black event forwarder](https://github.com/carbonblack/cb-event-forwarder) - useful to push events into Splunk and other correlation systems
* [SoltraEdge TAXII Connector](https://github.com/carbonblack/cb-taxii-connector)

## Scripts

Scripts are small (usually one file) and accomplish a specific task.

* [Query feed generator](https://github.com/carbonblack/community/tree/master/cb/alliance_feed_examples/query_feed_generator) - creates a Carbon Black query-based feed from a CSV file containing a list of Carbon Black queries
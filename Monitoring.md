# Monitoring
Like any other production system, Mobile Center deployment requires monitoring for performance and availability.

The following types of monitoring should be applied:
* Hardware: memory, CPU, disk space, network consumption
* Services: process/service availability
* Network availability: URL monitoring
* Device availability
* Connector availability
* Database performance (PostgreSQL: https://bucardo.org/check_postgres/ )
* Log files monitoring for exceptions and errors

Mobile Center provides various ways to achieve that:
* REST API (http://mobilecenter.microfocus.com/api/): any action related to MC can be
executed via REST API. It can be used in scripting for monitoring purposes.
* Embedded statistics reporting engine: The MC Server aggregates statistics from the
connector and exposes them via the statsD daemon or Prometheus reporter. Mobile Center Log files are located in the /log folder.

[Next](panama69/mobile-center-admin-best-practices/wiki/Upgrade-Process)
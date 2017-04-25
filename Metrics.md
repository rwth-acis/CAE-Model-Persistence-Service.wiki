In order to use [MobSOS](https://github.com/rwth-acis/mobsos) with the CAE to get meaningful metrics from its usage, a list of stats worthwhile tracking has to be created. This page lists them and is meant to be the place for discussion and development of those metrics. From this list a MobSOS success model will be created.

## List of CAE metrics
* Applications
  * Number of services
  * Number of frontend components
* Microservices
  * Database schema complexity (number of tables, ...)
  * API complexity (are services fulfilling a single purpose or more complex ones?)
    * Number of endpoints / type of endpoints
  * Response media types
* Frontends
  * Number of elements (to measure complexity of frontends)
  * Number / type of backend calls
  * Consumed media types
* General metrics
  * Time spent editing
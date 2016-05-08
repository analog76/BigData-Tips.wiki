Ambari alert configuration tips. 


## How to get all the alert definitions from ambari server

    curl -v -X GET -u  <<username:password>>  -H 'X-Requested-By:ambari' https://localhost:8080/api/v1/clusters/<<cluster_name>>/alert_definitions

For example,

    curl -v -X GET -u  admin:admin -H 'X-Requested-By:ambari' https://localhost:8080/api/v1/clusters/dz/alert_definitions



## How to get details of a particular alert definition

    curl  -X GET -u <<username:password>> http://localhost:8080/api/v1/clusters/<<cluster_name>>/alert_definitions/49


For example,

     curl  -X GET -u admin:admin http://localhost:8080/api/v1/clusters/dz/alert_definitions/19
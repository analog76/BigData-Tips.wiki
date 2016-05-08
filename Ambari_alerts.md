Ambari alert configuration tips. 


How to get all the alert definitions from ambari server

    curl -v -X GET -u  <<username:password>>  -H 'X-Requested-By:ambari' https://localhost:8080/api/v1/clusters/<<cluster_name>>/alert_definitions

For example,

    curl -v -X GET -u  admin:admin -H 'X-Requested-By:ambari' https://localhost:8080/api/v1/clusters/pr/alert_definitions
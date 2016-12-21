This section describes how to fetch json data representing the test execution, links to videos of that test execution, commands, links to additional artifacts such as device logs, pcap files and vitals.

## Getting authorization token:
1.	Get your personal offline token from the perfecto lab
2.	Use your personal offline token to retrieve an access token.
    Access token has limited lifespan and expires after 12 hours.
    Use the following http call to the perfecto auth server:



Method | API | With body parameters
----|----------|---------------
POST | https://<**CQL_Name**>.perfectomobile.com/services/v2.0/auth/access-token |offline_token= <**OFFLINE_TOKEN**>

Will result in the following json:


```groovy
{
   "data": {
    "access_token": "eyJhbGciOiJSUzI1N..."
  },
  "meta": {
    "creationTime": {
      "formatted": "2016-12-15T07:31:40Z",
      "millis": "1481787100048"
    },
    "modelVersion": "1.0",
    "productVersion": "master",
    "tenantId": "qatestlab"
  }
}
```
access_token is the token you need.


## APIs:

Method | API | Usage | Sample
----|----------|--------------- | -------
GET | https://<**reporting-server**>/export/api/v1/test-executions?externalId[0]=<**LAB_ID**> | all test executions in your lab


Method | API | Usage | Sample
----|----------|--------------- | -------
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**> |  single test execution with RTE-ID


Method | API | Usage | Sample
----|----------|--------------- | -------
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**>/commands | command groups of test execution with RTE-ID



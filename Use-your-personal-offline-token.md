Use your personal offline token to retrieve an access token.
    Access token has limited lifespan and expires after 12 hours.
    Use the following http call to the perfecto auth server:



Method | API | With body parameters
----|----------|---------------
POST | https://<**CQL_Name**>.perfectomobile.com/services/  v2.0/auth/access-token |offline_token= <**OFFLINE_TOKEN**>

For example:

<img border="10" src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep4.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">


####Will result in the following json:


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
####access_token is the token you need.


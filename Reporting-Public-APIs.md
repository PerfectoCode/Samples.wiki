Export your entire test execution content in JSON format. The export structure represents the test commands by execution order and includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

# Getting authorization token:
##1.	[Get Offline token from the Perfecto CQ Lab](https://github.com/PerfectoCode/Samples/wiki/Get-Offline-token) 

####Step 1:
Click *More -> Create security token* in the right top cornar
<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep1.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">

####Step 2:
Enter your password in the popup window
<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenstep2.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">

####Step 3:
Get your access token:

<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep3.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">


##2.	Use your personal offline token to retrieve an access token.
    Access token has limited lifespan and expires after 12 hours.
    Use the following http call to the perfecto auth server:



Method | API | With body parameters
----|----------|---------------
POST | https://<**CQL_Name**>.perfectomobile.com/services/v2.0/auth/access-token |offline_token= <**OFFLINE_TOKEN**>

For example:

<img border="10" src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep4.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">


#####Will result in the following json:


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
#####access_token is the token you need.


# APIs:

##### all test executions in your lab

Method | API | Sample
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions?externalId[0]=<**LAB_ID**> 

#####  single test execution with RTE-ID

Method | API  | Sample
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**> | 

#####  command groups of test execution with RTE-ID


Method | API | Sample
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**>/commands



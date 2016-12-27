Export your entire test execution content in JSON format.  
The export structure represents test commands by execution order and includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

#### Using the API, requires the following steps:
###1. Get your personal offline token from the Perfecto CQ Lab 
***

#####Step 1:
Click *More -> Create security token* in the right top corner
<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep1.png" >

#####Step 2:
Enter your password in the popup window and press the *Get new token* button
<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep2.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">

#####Step 3:
Get your access token:

<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep3.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">

#####Step 4:
Click the *Copy to clipboard* link and save your new access token 


###2. Use your personal offline token to retrieve an access token.  
***
Access token has limited lifespan and expires after 12 hours.  
Use the following http call to the Perfecto auth server:



Method | API | With body parameters
----|----------|---------------
POST | https://<**CQL_Name**>.perfectomobile.com/services/  v2.0/auth/access-token |offline_token= <**OFFLINE_TOKEN**>

For example:

<img border="10" src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/accessTokenStep4.png" alt="One Lab, One Script: Ensure Digital Quality Across Platforms">


Will result in the following json:


```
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
**access_token** property is the token you need.




###3.	Use the desired API to export data:
***
* [Execution/driver report (includes multiple tests/methods)](https://github.com/PerfectoCode/Samples/wiki/Execution-driver-Report)
* [Commands of a single test report](https://github.com/PerfectoCode/Samples/wiki/Single-Test-Commands)
        


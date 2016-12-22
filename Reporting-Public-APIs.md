Export your entire test execution content in JSON format. The export structure represents the test commands by execution order and includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

# Getting authorization token:
####1.	[Get Offline token from the Perfecto CQ Lab](https://github.com/PerfectoCode/Samples/wiki/Get-Offline-token) 


####2.	[Use your personal offline token to retrieve an access token](https://github.com/PerfectoCode/Samples/wiki/Use-your-personal-offline-token)

####3.	Use the desired API to export data:
* [Execution/driver Report (includes multiple tests/methods)](https://github.com/PerfectoCode/Samples/wiki/Execution-driver-Report)
        

# APIs:

##### all test executions in your lab

Method | API | Sample
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions?externalId[0]=<**Driver execution id**> 

#####  single test execution with RTE-ID

Method | API  | Sample
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**> | 

#####  command groups of test execution with RTE-ID


Method | API | Sample
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**>/commands



Use the Reporting HTTP API to retrieve your entire test execution content in JSON format. There are two types of test execution data that can be retrieved - 

* __Execution Driver Report__ - presents a list of all executions performed. This report includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

* __Single Test Commands Report__ - presents the test commands of a particular test execution. The test commands are presented according to their execution order and includes the metadata (time and length of execution) for the test execution.

## Reporting API Terminology

Using the Reporting API requires that you be acquainted with some information:

* _CQL_NAME_ - For example https://demo.perfectomobile.com CQL_NAME=demo
* _Reporting Server_ - Perfecto Reporting information is stored in a repository on the _reporting server_. The URI of the reporting server depends on the name of the Perfecto CQ Lab you work with and its geographic location. See the table below to identify the relevant reporting server.

| Geographic Location | Reporting Server Address
|----------|---------|
| United States | https://**<_CQL_NAME_>**.reporting-01.perfectomobile.com |
| Europe | https://**<_CQL_NAME_>**.reporting-12.perfectomobile.com |
| Australia | https://**<_CQL_NAME_>**.reporting-12.perfectomobile.com |

* _Driver Execution ID_ - Each execution has a unique identifier. To obtain the id for a particular execution use the following code sequence in your automation script:

```
Capabilities capabilities = driver.getCapabilities();
String executionId = (String) capabilities.getCapability("executionId");
```

* _Access Token_ - Part of the Perfecto Lab security controls. This is a token derived from the user's security token and provides authentication for accessing the reporting information from the reporting server. The _access token_ is valid for only 12 hours and a new token would need to be generated after this period.

## Using the API, involves the following steps:
####1.	[Get your personal offline token from the Perfecto CQ Lab](https://github.com/PerfectoCode/Samples/wiki/Reporting-Public-APIs#1-get-your-personal-offline-token-from-the-perfecto-cq-lab) 


####2.	[Use your personal offline token to retrieve an access token](https://github.com/PerfectoCode/Samples/wiki/Reporting-Public-APIs#2-use-your-personal-offline-token-to-retrieve-an-access-token)

####3.	Use the desired API to export data:
* [Execution/driver report (includes multiple tests/methods)](https://github.com/PerfectoCode/Samples/wiki/Reporting-Public-APIs#1-executiondriver-report-includes-multiple-testsmethods)
* [Commands of a single test report](https://github.com/PerfectoCode/Samples/wiki/Reporting-Public-APIs#2-commands-of-a-single-test-report)  
        
## Code Sample
[Java code sample](https://github.com/PerfectoCode/Samples/wiki/Code-Sample  )
   
## Detailed Steps:

##1. Get your personal offline token from the Perfecto CQ Lab 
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



##2. Use your personal offline token to retrieve an access token  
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
    "tenantId": "MyTenantID"
  }
}
```
The **access_token** property is the token you need. Save it to use later in the API calls.


<br>
<br>
<br>
<br>


##3.	Use the desired API to export data:
***
###1. Execution/driver report (includes multiple tests/methods)
Retrieves a list of the test executions in your lab

Method | API 
----|----------
GET | https://<**reporting-server**>/export/api/v1/test-executions 


#### Parameters

The following URL query parameters can be added to the URL to limit the number of returned executions.


Name | Value | Description 
----|----------|----------
startExecutionTime[0]  |  **<**Unix time**>**  |  The start time, in milliseconds from midnight January 1, 1970 GMT - [Epoch/Unix Time](http://www.epochconverter.com/) 
endExecutionTime[0]  |  **<**Unix time**>**  |  The end time, in milliseconds from midnight January 1, 1970 - GMT [Epoch/Unix Time](http://www.epochconverter.com/) 
externalId[0]  |  **<**Driver execution id**>**  |  Filter the data to a specific driver execution

**Notes:** 

* The _endExecutionTime_ parameter is only relevant if the _startExecutionTime_ is included.
* If using the [Epoch Converter tool](http://www.epochconverter.com/) to generate the _Unix time_ - convert the resulting time to milliseconds by multiplying the result by 1000.
* To programmatically convert human readable dates to _Unix time_ use the information provided at the end of the [Epoch Converter page](http://www.epochconverter.com/) under the heading **_Convert from human readable date to epoch_**, but do not divide the result by 1000 to maintain the millisecond Unix time value.

#### Headers
##### Add the following headers to the request:   

Name | Value 
----|---------
TENANTID |<**CQL_Name**>
Authorization |**Bearer** <**Your personal access token**> 

<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/PostRequestAPI.png" >

Example:

```
{  
   "resources":[  
      {  
         "id":"sklghjfwekrghslkdfghsdjgh",
         "name":"Demo execution #3",
         "owner":"devuser1",
         "startTime":1475744497630,
         "endTime":1475744500321,
         "uxDuration":2164,
         "status":"PASSED",
         "externalId": "9e680d09-ee43-4ba6-ae65-5c18a0debab7",
         "platforms":[  
            {  
               "deviceId":"#456",
               "deviceType":"MOBILE",
               "os":"ANDROID",
               "osVersion":"4.3",
               "screenResolution":"720x1280",
               "location":"New-York",
               "mobileInfo":{  
                  "manufacturer":"Samsung",
                  "model":"Galaxy S3",
                  "imei":"",
                  "imsi":"",
                  "phoneNumber":"",
                  "distributor":"",
                  "firmware":"",
                  "operator":"",
                  "operatorCountry":"",
                  "email":"",
                  "description":""
               },
               "persona":{  
                  "name":"Sara",
                  "description":"an amazing person",
                  "settings":[  
                     {  
                        "name":"VNetwork",
                        "script":"2G Strong",
                        "custom":{  
                           "persona":"GilPalTam",
                           "value":"3G LTE Poor"
                        },
                        "standard":{  
                           "persona":"Georgia",
                           "value":"4G LTE Poor"
                        }
                     },
                     {  
                        "name":"Location",
                        "script":"Jerusalem",
                        "standard":{  
                           "persona":"Georgia",
                           "value":"New York, NY"
                        }
                     }
                  ]
               },
               "videos":[  
                  {  
                     "startTime":1475744495734,
                     "endTime":1475744637831,
                     "format":"MP4",
                     "streamingUrl":"https://2b8c1b2b591acbcf1db7568ec8690e536826e763fc.mp4",
                     "downloadUrl":"https://b8c1b2b591acbcf1db7568ec8690e536826e763fc.mp4",
                     "screen":{  
                        "width":950,
                        "height":1267
                     }
                  }
               ]
            }
         ],
         "job":{  
            "name":"MyJobName-2",
            "number":13577
         },
         "tags":[  
            "Red team",
            "Nightly"
         ],
         "artifacts":{  
            "pcap":"https://...some value",
            "vitals":" https://...some value",
            "deviceLogs":" https://...some value"
         }
      }
   ],
   "meta":{  
      "createdAt":"1452419076769",
      "apiVersion":"v1",
      "userId":"MyUserID@perfectomobile.com",
      "tenantId":"MyTenantID"
   }
}
```

<br>
<br>
<br>
<br>

###2. Commands of a single test report


Method | API 
----|----------
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**>/commands



##### Add the following parameters to the header section of the request::   

1.    TENANTID: <**CQL_Name**>  
2.    Authorization: **Bearer** <**Your personal access token**> 
<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/PostRequestAPI.png" >


Example:

```
{  
   "resources":[  
      {  
         "testExecutionId":"57f612f1c6c46111b02db94f",
         "commands":[  
            {  
               "name":"Command_vhsc2",
               "status":"SUCCESS",
               "startTime":1475744497372,
               "endTime":1475744498152,
               "uxDuration":551
            },
            {  
               "name":"Command_iofcw",
               "status":"FAILURE",
               "message":"Stacktrace:\n0…",
               "startTime":1475744498157,
               "endTime":1475744499611,
               "uxDuration":0,
               "screenshots":[  
                  "https://...sample-data/jpg.jpeg"
               ],
               "expectedData":[  
                  {  
                     "type":"TEXT",
                     "value":"TEXT_0"
                  }
               ],
               "resultData":[  
                  {  
                     "type":"TEXT",
                     "value":"TEXT_0"
                  }
               ]
            },
            {  
               "name":"Command_hi dsffsdf dsfdsssb",
               "status":"FAILURE",
               "message":"Stacktrace…",
               "startTime":1475744499618,
               "endTime":1475744521762,
               "uxDuration":0,
               "screenshots":[  
                  "https://...sample-data/jpg.jpeg",
                  "https://...sample-data/png.png",
                  "https://...sample-data/png.png",
                  "https://...sample-data/png.png"
               ],
               "expectedData":[  
                  {  
                     "type":"TEXT",
                     "value":"TEXT_0"
                  },
                  {  
                     "type":"IMAGE_KEY",
                     "value":"https://...sample-data/sample64.jpeg"
                  },
                  {  
                     "type":"TEXT",
                     "value":"TEXT_3"
                  }
               ],
               "resultData":[  
                  {  
                     "type":"TEXT",
                     "value":"TEXT_0"
                  },
                  {  
                     "type":"IMAGE_KEY",
                     "value":"https://...sample-data/sample65.jpeg"
                  },
                  {  
                     "type":"TEXT",
                     "value":"TEXT_3"
                  }
               ]
            }
         ]
      }
   ],
   "meta":{  
      "createdAt":"1452419076769",
      "apiVersion":"v1",
      "userId":"MyUserID@perfectomobile.com",
      "tenantId":"MyTenantID"
   }
}
```
        


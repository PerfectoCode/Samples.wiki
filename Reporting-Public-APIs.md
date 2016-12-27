Export your entire test execution content in JSON format.  
The export structure represents test commands by execution order and includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

## Using the API, requires the following steps:
####1.	[Get your personal offline token from the Perfecto CQ Lab](https://github.com/PerfectoCode/Samples/wiki/Get-personal-offline-token) 


####2.	[Use your personal offline token to retrieve an access token](https://github.com/PerfectoCode/Samples/wiki/Use-your-personal-offline-token)

####3.	Use the desired API to export data:
* [Execution/driver report (includes multiple tests/methods)](https://github.com/PerfectoCode/Samples/wiki/Execution-driver-Report)
* [Commands of a single test report](https://github.com/PerfectoCode/Samples/wiki/Single-Test-Commands)
        





Export your entire test execution content in JSON format.  
The export structure represents test commands by execution order and includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

#### Using the API, requires the following steps:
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
    "tenantId": "qatestlab"
  }
}
```
**access_token** property is the token you need.




##3.	Use the desired API to export data:
***
###1. Execution/driver report (includes multiple tests/methods)
Get test executions in your lab

Method | API 
----|----------
GET | https://<**reporting-server**>/export/api/v1/test-executions 


##### Optional URL Parameters

Add the following optional parameters to the URL to limit the amount of data returned in the list of executions.
* To filter the data to a specific date range append the following parameter(s): 
    * startExecutionTime[0]=<*milliseconds*>
    * endExecutionTime[0]=<*milliseconds*>  
**Note:** _endExecutionTime_ parameter may be omitted - and the data will be provided starting from the _startExecutionTime_ until the last execution time.  

* To filter the data to a specific driver execution append the following parameter:
    * externalId[0]=<*Driver execution id*>

##### Add to header the  following parameters:   

1. TENANTID: <**CQL_Name**>  
2. Authorization: **Bearer** <**Your personal access token**> 
<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/PostRequestAPI.png" >

Example:

```
{  
   "resources":[  
      {  
         "id":"57f612f1c6c46111b02db953",
         "name":"Demo execution #3",
         "owner":"devuser1",
         "startTime":1475744497630,
         "endTime":1475744500321,
         "uxDuration":2164,
         "status":"PASSED",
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
                           "persona":"Giltal",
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
      "userId":"abc@perfectomobile.com",
      "tenantId":"demo"
   }
}
```



###2. Commands of a single test report


Method | API 
----|----------
GET | https://<**reporting-server**>/export/api/v1/test-executions/<**TEST_ID**>/commands



Add to header the  following parameters:   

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
      "userId":"abc@perfectomobile.com",
      "tenantId":"demo"
   }
}
```
        


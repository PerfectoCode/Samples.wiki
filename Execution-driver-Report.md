
Get test executions in your lab

Method | API 
----|----------
GET | https://<**reporting-server**>/export/api/v1/test-executions 


### Optional URL Parameters

Add the following optional parameters to the URL to limit the amount of data returned in the list of executions.
* To filter the data to a specific date range append the following parameter(s): 
    * startExecutionTime[0]=<*milliseconds*>
    * endExecutionTime[0]=<*milliseconds*>  
**Note:** _endExecutionTime_ parameter may be omitted - and the data will be provided starting from the _startExecutionTime_ until the last execution time.  

* To filter the data to a specific driver execution append the following parameter:
    * externalId[0]=<*Driver execution id*>

### Add to header the  following parameters:   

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


all test executions in your lab

Method | API | Optional URL Parameters
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions | To filter by date range append the following to the end of the base URL: ?startExecutionTime[0]=<*milliseconds*>&endExecutionTime[0]=<*milliseconds*>  endExecutionTime parameter is optinal and can be omitted  To filter by a specific driver execution append the following to the end of the base URL: ?externalId[0]=<*Driver execution id*>

Example ():

```
{
    "_id" : ObjectId("585b804608321f385839a67c"),
    "name" : "Demo execution #3",
    "owner" : "devuser1",
    "startTime" : NumberLong(1482391622231),
    "endTime" : NumberLong(1482391652693),
    "uxDuration" : NumberLong(28549),
    "status" : "PASSED",
    "platforms" : [ 
        {
            "deviceId" : "#23428",
            "deviceType" : "MOBILE",
            "os" : "ANDROID",
            "osVersion" : "4.3",
            "screenResolution" : "720x1280",
            "location" : "New-York",
            "mobileInfo" : {
                "manufacturer" : "Samsung",
                "model" : "Galaxy S3",
                "imei": "",
                "imsi": "",
                "phoneNumber": "",
                "distributor": "",
                "firmware": "",
                "operator": "",
                "operatorCountry": "",
                "email": "",
                "description": ""
            }
        },
             "persona": {
                "name": "Sara",
                "description": "an amazing person",
                "settings": [
                 {
                    "name": "VNetwork",
                    "script": "2G Strong",
                    "custom": {
                         "persona": "Giltal",
                         "value": "3G LTE Poor"
                     },
                     "standard": {
                     "persona": "Georgia",
                     "value": "4G LTE Poor"
                  }
             },
          {
            "name": "Location",
            "script": "Jerusalem",
            "standard": {
              "persona": "Georgia",
              "value": "New York, NY"
            }
          }
    ],
    "job" : {
        "name" : "MyJobName-2",
        "number" : NumberLong(13577)
    },
    "tags" : [ 
        "Red team", 
        "Nightly"
    ],
    "reportUrl" : "https://qatestlab.perfectomobile.com/nexperience/singletest/report...",
    "version" : "V2",
    "duration" : NumberLong(30462),
    "meta": {
         "createdAt": "1452419076769"
         "apiVersion": "v1",
         "userId": "abc@perfectomobile.com”,
         "tenantId": "demo”
     }
}

```

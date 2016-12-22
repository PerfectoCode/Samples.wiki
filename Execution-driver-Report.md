
#### all test executions in your lab

Method | API | Optional URL Parameters
----|----------|--------------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions | To filter by date range append the following to the end of the base URL: ?startExecutionTime[0]=<*milliseconds*>&endExecutionTime[0]=<*milliseconds*>  
endExecutionTime parameter is optinal and can be omitted  
To filter by a scpecific driver execution append the following to the end of the base URL: ?externalId[0]=<**Driver execution id**>

Method | API 
----|---------- 
GET | https://<**reporting-server**>/export/api/v1/test-executions | 

### Optional URL Parameters

Add the following optional parameters to the URL to limit the amount of data returned in the list of executions.
* To filter the data to a specific date range append the following parameter(s): 
    * startExecutionTime[0]=<*milliseconds*>
    * endExecutionTime[0]=<*milliseconds*>  
**Note:** _endExecutionTime_ parameter may be omitted - and the data will be provided starting from the _startExecutionTime_ until the last execution time.  

* To filter the data to a specific driver execution append the following parameter:
    * externalId[0]=<*Driver execution id*>

_For example:_ provide some examples with filtering ...
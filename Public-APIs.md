This section describes how to fetch json data representing the test execution, links to videos of that test execution, commands, links to additional artifacts such as device logs, pcap files and vitals.

## Getting authorization token:
1.	Get your personal offline token from the perfecto lab

2.	Use your personal offline token to retrieve an access token.
    Access token has limited lifespan and expires after 12 hours.
    Use the following http call to the perfecto auth server:

Method | API | With body parameters
----|----------|---------------
POST | https://auth.perfectomobile.com/auth/realms/<cloud-name>/protocol/openid-connect/token |grant_type=refresh_token, client_id=reportium, refresh_token=<your personal offline token>

Will result in the following json:


```groovy
{
 	 "access_token": "eyJhbGciOiJSUzI1NiJ9…",
 	 "expires_in": 43200,
 	 "refresh_expires_in": 1800,
 	 "refresh_token": "eyJhbGciOiJSUzI1NiJ9…",
 	 "token_type": "bearer",
 	 "id_token": "eyJhbGciOiJSUzI1NiJ9…",
 	 "not-before-policy": 0,
 	 "session_state": "9a5749d5-d5e5-453b-8dbe-18015b5b1bbd"
}
```
access_token is the token you need.


## APIs:

Method | API | Usege
----|----------|---------------
GET |  [https://<reporting-server>/export/api/v1/test-executions/57f612f1c6c46111b02db953]() | fetch a single test execution with RTE-ID “57f612f1c6c46111b02db953”
GET | [https://<reporting-server>/export/api/v1/test-executions/57f612f1c6c46111b02db953/commands]() | fetch command groups of test execution with RTE-ID “57f612f1c6c46111b02db953”
GET | [https://<reporting-server>/export/api/v1/test-executions?externalId[0]=9e680d09-ee43-4ba6-ae65-5c18a0debab7]() | fetch all test executions of a certain mcm execution id “9e680d09-ee43-4ba6-ae65-5c18a0debab7”

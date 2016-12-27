Export your entire test execution content in JSON format.  
The export structure represents test commands by execution order and includes links to all artifacts (can be downloaded via the links to them): video, screenshots, device logs, PCAP files, vitals and PDF reports (Summary PDF, Single Test Report PDF).

## Using the API, requires the following steps:
###1. Get your personal offline token from the Perfecto CQ Lab 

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


####2.	[Use your personal offline token to retrieve an access token](https://github.com/PerfectoCode/Samples/wiki/Use-your-personal-offline-token)

####3.	Use the desired API to export data:
* [Execution/driver report (includes multiple tests/methods)](https://github.com/PerfectoCode/Samples/wiki/Execution-driver-Report)
* [Commands of a single test report](https://github.com/PerfectoCode/Samples/wiki/Single-Test-Commands)
        


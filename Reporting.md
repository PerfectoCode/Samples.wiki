Welcome to Perfecto Reporting

### Introduction

Perfecto Reporting is a multiple execution digital report, that enables quick navigation within your latest build execution. Get visibility of your test execution status and quickly identify potential problems with an aggregated report.

Hone-in and quickly explore your test results all within customized views, that includes logical steps and synced artifacts.

Distinguish between test methods within a long execution. Add personalized logical steps and tags according to your team and organization.

:information_source: Currently available as a Private Beta <br/>
:information_source: Supported for Selenium and Appium

- [Sample Projects](https://github.com/PerfectoCode/Samples/tree/master/Reporting)
- [Perfecto Community](https://community.perfectomobile.com)

![Example Report](https://github.com/PerfectoCode/Samples/blob/master/Reporting/ExampleReport2.png)

## Get started
### Installation

1.	[Download the Perfecto plugin](https://www.perfectomobile.com/download-integrations).
2.	[Download Reporting](Download)
3.	[Integrate Reporting into your test](Test-Authoring)

:information_source: It is recommended to get started using a dependency management system such as [Maven](https://maven.apache.org/what-is-maven.html). Click [here](https://community.perfectomobile.com/series/26788/posts/1010021) for a guide.

## Jenkins
**Adding a link to your report from within Jenkins**

You can add a dynamically generated link to the report for a given Jenkins job by using the [Groovy Postbuild Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Groovy+Postbuild+Plugin).

The script should include the following code:

```Java
jobName = manager.build.getProject().getName()
buildNumber = manager.build.getNumber()

summary = manager.createSummary("graph.gif")
summary.appendText("<a href=\"https://reporting.perfectomobile.com/?TENANTID=10000001&jobName=${jobName}&jobNumber=${buildNumber}\">Perfecto Test Report</a>", false)

```

**Grouping tests by job & build in Reporting**

In order to view tests grouped by continuous integration system job and build, you need to provide the job name and build number into reporting as system variables.
This will enable you to group your test executions in reporting first by job name and then by build number, providing you a complete overview of the build quality.

If you are running your tests using Maven or Ivy, you need to add the following JVM parameters:

> -Dreportium-job-name=${JOB_NAME} -Dreportium-job-number=${BUILD_NUMBER}

![Add Jenkins Job Parameters for Reporting](https://github.com/PerfectoCode/Samples/blob/master/Reporting/JenkinsJobParams.png)

![GroupBy Job in Reporting](https://github.com/PerfectoCode/Samples/blob/master/Reporting/ReportGroupByJob.png)

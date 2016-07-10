## Adding a link to your report from within Jenkins

You can add a dynamically generated link to the report for a given Jenkins job by using the [Groovy Postbuild Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Groovy+Postbuild+Plugin).

The script should include the following code:

```Java
jobName = manager.build.getProject().getName()
buildNumber = manager.build.getNumber()

summary = manager.createSummary("graph.gif")
summary.appendText("<a href=\"https://reporting.perfectomobile.com/?TENANTID=10000001&jobName=${jobName}&jobNumber=${buildNumber}\">Perfecto Test Report</a>", false)

```

## Grouping tests by job & build in Reporting

In order to view tests grouped by continuous integration system job and build, you need to provide the job name and build number into reporting as system variables.
This will enable you to group your test executions in reporting first by job name and then by build number, providing you a complete overview of the build quality.

If you are running your tests using Maven or Ivy, you need to add the following JVM parameters:

> -Dreportium-job-name=${JOB_NAME} -Dreportium-job-number=${BUILD_NUMBER}

![Add Jenkins Job Parameters for Reporting](https://github.com/PerfectoCode/Samples/blob/master/Reporting/JenkinsJobParams.png)
![Add Jenkins Job Parameters for Reporting](https://github.com/PerfectoCode/Samples/wiki/img/JenkinsJobParams.png)

![GroupBy Job in Reporting](https://github.com/PerfectoCode/Samples/blob/master/Reporting/ReportGroupByJob.png)
![GroupBy Job in Reporting](https://github.com/PerfectoCode/Samples/wiki/img/ReportGroupByJob.png)

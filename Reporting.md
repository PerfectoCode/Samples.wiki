Welcome to Perfecto Reporting

### Introduction

Perfecto Reporting is a multiple execution digital report, that enables quick navigation within your latest build execution. Get visibility of your test execution status and quickly identify potential problems with an aggregated report.

Hone-in and quickly explore your test results all within customized views, that includes logical steps and synced artifacts.

Distinguish between test methods within a long execution. Add personalized logical steps and tags according to your team and organization.

** Currently available as a Private Beta

- [Sample Projects](https://github.com/PerfectoCode/Samples/tree/master/Reporting)
- [Perfecto Community](https://community.perfectomobile.com)

![Example Report](https://github.com/PerfectoCode/Samples/blob/master/Reporting/ExampleReport2.png)

## Get started
### Installation

It is recommended to get started using a dependency management system such as [Maven](https://maven.apache.org/what-is-maven.html).<br/>
Click [here](https://community.perfectomobile.com/series/26788/posts/1010021) for a guide.

1.	Download the [Perfecto plugin](https://www.perfectomobile.com/download-integrations).
2.	Download [Maven](https://maven.apache.org/what-is-maven.html).
3.	Create a Maven project.
4.	Add the Perfecto Reporting plugin to your pom.xml file.<br/>
    Base *pom.xml* file including all required Perfecto dependencies is available [here](https://community.perfectomobile.com/posts/915224).<br/>
	Sample *pom.xml* file including reporting property and dependencies is available [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/testng-sample/pom.xml).
<pre>
    ```
<properties>
    <reportium-sdk.version>{latest-reporting-version}</reportium-sdk.version>
</properties>
<repositories>
    <repository>
        <id>perfectomobile</id>
        <name>Perfecto mobile</name>
        <url>http://repository-perfectomobile.forge.cloudbees.com/public</url>
    </repository>
</repositories>
<dependencies>
    <!-- Reportium SDK -->
    <dependency>
        <groupId>com.perfecto.reporting-sdk</groupId>
        <artifactId>reportium-java</artifactId>
        <version>${reportium-sdk.version}</version>
        </dependency>
    <dependency>
        <groupId>com.perfecto.reporting-sdk</groupId>
        <artifactId>reportium-testng</artifactId>
        <version>${reportium-sdk.version}</version>
    </dependency>
</dependencies>
```

</pre>

### Test Authoring

**Creating the Reporting client**

1.	Create the RemoteWebDriver.<br/>
    Java Template available [here](https://github.com/PerfectoCode/Templates/blob/master/Selenium/Java/src/RemoteWebDriverTest.java).

    ```Java
String browserName = "mobileOS";
DesiredCapabilities capabilities = new DesiredCapabilities(browserName, "", Platform.ANY);
String host = "myHost.perfectomobile.com";
capabilities.setCapability("user", "myUser");
capabilities.setCapability("password", "myPassword");

//TODO: Change your device ID
capabilities.setCapability("deviceName", "12345");

// Use the automationName capability to define the required framework - Appium (this is the default) or PerfectoMobile.
// capabilities.setCapability("automationName", "PerfectoMobile");

// Call this method if you want the script to share the devices with the Perfecto Lab plugin.
PerfectoLabUtils.setExecutionIdCapability(capabilities, host);

// Add a persona to your script (see https://community.perfectomobile.com/posts/1048047-available-personas)
//capabilities.setCapability(WindTunnelUtils.WIND_TUNNEL_PERSONA_CAPABILITY, WindTunnelUtils.GEORGIA);

// Name your script
// capabilities.setCapability("scriptName", "RemoteWebDriverTest");

RemoteWebDriver driver = new RemoteWebDriver(new URL("https://" + host + "/nexperience/perfectomobile/wd/hub"), capabilities);
    ```

2.	Create the Reporting client, and add 
    Tags are used as a freestyle text that is used for filtering in the Reporting app.<br/>
    For example: `.withContextTags("Regression")`<br/>
    Template available [here]().

    ```Java
PerfectoExecutionContext perfectoExecutionContext = new PerfectoExecutionContext.PerfectoExecutionContextBuilder()
        .withProject(new Project("Sample Reportium project", "1.0"))
        .withContextTags("Regression")
        .withWebDriver(driver)
        .build();
ReportiumClient reportiumClient = new ReportiumClientFactory().createPerfectoReportiumClient(perfectoExecutionContext);

    ```


**Starting a new test**

```Java
@Test
public void myTest() {
reportiumClient.testStart("myTest", new TestContext());
…
}

```

**Adding test steps**

Separate your test into actions using *test steps*.

```Java
@Test
       public void myTest() {
       reportiumClient.testStart("myTest", new TestContext());

       //test step – login to app
reportiumClient.testStep("Login to application");
       WebElement username = driver.findElement(By.id("username"));
       Username.sendText("myUser");
       Driver.findElement(By.name("submit")).click();

       //test step – open a premium acct
       reportiumClient.testStep("Open a premium account");
       WebElement premiumAccount = driver.findElement(By.id("premium-account"));
       assertTrue(premiumAccount.getText(), "PREMIUM");
       premiumAccount.click();

       reportiumClient.testStep("Transfer funds");
       …
       }

```

**Stopping the test**

```Java
@Test
       public void myTest() {
              reportiumClient.testStart("myTest", new TestContext());

              try {
                     reportiumClient.testStep("Login to application");
                     WebElement username = driver.findElement(By.id("username"));
                     Username.sendText("myUser");
                     Driver.findElement(By.name("submit")).click();
              
                     reportiumClient.testStep("Open a premium account");
                     WebElement premiumAccount = driver.findElement(By.id("premium-account"));
                     assertTrue(premiumAccount.getText(), "PREMIUM");
                     premiumAccount.click();
              
                     reportiumClient.testStep("Transfer funds");
                     …
                     //stopping the test - success
                     reportiumClient.testStop(TestResultFactory.createSuccess());
              } catch (Throwable t) {
                     //stopping the test - failure
                     reportiumClient.testStop(TestResultFactory.createFailure(t.getMessage("Test stop failure."), t));
              }
       }

```

**Getting the report**

To get the report link, make sure to call the reporting client before quitting the driver.

```Java
System.out.println(reportiumClient.getLink());
driver.quit();
```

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

![GroupBy Job in Reporting](https://github.com/PerfectoCode/Samples/blob/master/Reporting/ReportingGroupByJob.png)

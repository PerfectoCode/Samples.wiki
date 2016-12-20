## Quick Start

### How to use Perfecto Reporting – Video

<a href="https://youtu.be/QgRI628kMvE"><img src="https://github.com/PerfectoCode/Samples/wiki/img/ExampleReport_PlayVideo.png" alt="Introduction to Perfecto Reporting"></a>

Complete the below to easily get started with Reporting.

:information_source: Click [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/Java/testng-sample/testng-full/src/main/java/com/perfecto/reporting/sample/AbstractPerfectoSeleniumTestNG.java) for a complete sample.

:information_source: Click [here](http://perfectomobiledev.github.io/reporting-sdk/) for the JavaDoc documentation.

**Import**

Add the following import statements to the base test class:

```Java
import com.perfecto.reportium.client.ReportiumClient;
import com.perfecto.reportium.client.ReportiumClientFactory;
import com.perfecto.reportium.exception.ReportiumException;
import com.perfecto.reportium.model.PerfectoExecutionContext;
import com.perfecto.reportium.model.Project;
import com.perfecto.reportium.test.TestContext;
import com.perfecto.reportium.test.result.TestResultFactory;
```

**TestNG configuration methods**


Create an instance of the ReportiumClient used to log test start/step/end events:

```Java
protected WebDriver driver;
protected ReportiumClient reportiumClient;

@BeforeClass(alwaysRun = true)
public void baseBeforeClass() throws MalformedURLException {
    driver = createDriver();
    reportiumClient = createReportiumClient(driver);
}

@AfterClass(alwaysRun = true)
public void baseAfterClass() {
    // Print the report url to the console
    System.out.println("Report url = " + reportiumClient.getReportUrl());
}

@BeforeMethod(alwaysRun = true)
public void beforeTest(Method method) {
    // Automatically report the test name to Perfecto reporting using the test class and method name
    String testName = method.getDeclaringClass().getSimpleName() + "::" + method.getName();
    reportiumClient.testStart(testName, new TestContext("Sanity"));
}

@AfterMethod(alwaysRun = true)
public void afterTest(ITestResult testResult) {
    // Automatically report the test result to Perfecto reporting
    int status = testResult.getStatus();
    switch (status) {
        case ITestResult.FAILURE:
            reportiumClient.testStop(TestResultFactory.createFailure("An error occurred", testResult.getThrowable()));
            break;
        case ITestResult.SUCCESS_PERCENTAGE_FAILURE:
        case ITestResult.SUCCESS:
            reportiumClient.testStop(TestResultFactory.createSuccess());
            break;
        case ITestResult.SKIP:
            // Ignore
            break;
        default:
            throw new ReportiumException("Unexpected status " + status);
    }
}

private static WebDriver createDriver() {
    return new FirefoxDriver();
}

private static ReportiumClient createReportiumClient (WebDriver driver) {
    // Create a new instance of the Perfecto reporting client
    PerfectoExecutionContext perfectoExecutionContext = new PerfectoExecutionContext.PerfectoExecutionContextBuilder()
            .withWebDriver(driver)
            .build();
    return new ReportiumClientFactory().createPerfectoReportiumClient(perfectoExecutionContext);
}
```
## Additional Sample

The below snippets include an additional sample without using context methods.

:information_source: Click [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/Java/main-sample/test-after-reporting/src/main/java/com/perfectomobile/appTest/App.java) for a complete sample.

**Creating the Reporting client**

1.	Create the RemoteWebDriver.<br/>
    Java Template available [here](https://github.com/PerfectoCode/Templates/blob/master/Selenium/Java/SeleniumTemplate.java).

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

    ```Java
PerfectoExecutionContext perfectoExecutionContext = new PerfectoExecutionContext.PerfectoExecutionContextBuilder()
        .withProject(new Project("Sample Reportium project", "1.0"))
        .withJob(new Job("IOS tests", 45))
        .withContextTags("Regression")
        .withWebDriver(driver)
        .build();
ReportiumClient reportiumClient = new ReportiumClientFactory().createPerfectoReportiumClient(perfectoExecutionContext);

    ```


**Starting a new test**

```Java
@Test
public void myTest() {
reportiumClient.testStart("myTest", new TestContext("Sanity"));
…
}

```

**Adding test steps**

Separate your test into actions using *test steps*.

```Java
@Test
public void myTest() {
reportiumClient.testStart("myTest", new TestContext("Sanity"));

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
       reportiumClient.testStart("myTest", new TestContext("Sanity"));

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
              reportiumClient.testStop(TestResultFactory.createFailure(t.getMessage(), t));
       }
}

```

## Getting the report

Get a link to the online summary report by either:
* Retrieving from the Reportium Client:

```Java
String reportURL = reportiumClient.getReportUrl();
System.out.println("Report URL - " + reportURL);
if (Desktop.isDesktopSupported()) {
	Desktop.getDesktop().browse(new URI(reportURL));
}
```

This URL can be used, from a browser, to connect to the online **Summary Report** for the test suite. The summary report includes identification of the component Single Test Reports (STR) that correspond to, for example, the test _steps_ or TestNG _@Test_ methods. Individual STR can be [exported as PDF](https://github.com/PerfectoCode/Samples/wiki/PDF-Export) reports.

* Retrieving the link from the driver capability:

```Java
String reportURL = (String)(driver.getCapabilities().getCapability("reportPdfUrl"));
```

This URL can be used, from a browser, download the PDF format of the summary report. This PDF report includes a link, labeled: **_Click here to view online report_**, that brings you to the online **Summary Report**, as above.
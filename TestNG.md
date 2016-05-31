# TestNG
You can easily integrate Perfecto Reporting with a TestNG project. Integrate either -
* Existing TestNG project with minimal changes and generate a report that identifies the start and stop of each test, possibly incorporating Step annotations from third-party annotation tools.  
* Use the full set of Reporting extensions to generate rich reports that include not only indicators of the start, steps, and stop test flags but also statistical data on the test results.  

## TestNG Based Reporting  

Perfecto supplies a [TestNG listener](http://testng.org/doc/documentation-main.html#testng-listeners) that uses the TestNG method annotations to identify the *start* and *stop* of a test and adds the annotations to the report. Defining logical steps within the test is supported through the use of third-party annotation tools, for example a tool like Allure.  
### Basic TestNG Integration  
To integrate the Perfecto Reporting listener to your TestNG project you need to perform the following:
* Define an extension class of the ReportiumTestNgListener class that connects to the ReportiumClient. For example, the following code defines the CustomReportingTestListener -  

```
    import com.perfecto.reportium.client.ReportiumClient;   
    import com.perfecto.reportium.client.ReportiumClientFactory;  
    import com.perfecto.reportium.testng.ReportiumTestNgListener;  
    import org.testng.ITestResult;  
      
    import static com.perfecto.reporting.sample.TodoMvcWithListenerTest.IS_LOCAL_DRIVER;  
      
    /**  
     * TestNG listener using custom credentials for connecting to Reportium  
     **/  
    public class CustomReportingTestListener extends ReportiumTestNgListener {  
      
        @Override  
        protected ReportiumClient createReportiumClient(ITestResult testResult) {  
            if (!Boolean.parseBoolean(System.getProperty(IS_LOCAL_DRIVER))) {  
                return super.createReportiumClient(testResult);  
            }  
            else {  
                return new ReportiumClientFactory().createLoggerClient();  
            }  
        }  
    }  
``` 
* Define your test class to *implement* the **WebDriverProvider class** and Override the `public WebDriver getWebDriver()` method. The method should return the pointer of the Selenium RemoteWebDriver.

* Use the TestNG @Listeners annotation (`import org.testng.annotations.Listeners`) to declare the listener class, defined above, as the listener for the Test class. Alternatively, specify the listener class as part of the *Maven Surefire Plugin* configuration as explained in the **Using Custom Listeners** section [here](http://maven.apache.org/surefire/maven-surefire-plugin/examples/testng.html).

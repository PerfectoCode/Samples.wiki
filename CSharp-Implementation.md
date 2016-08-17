## Quick Start

Complete the below to easily get started with Reporting.

:information_source: Click [here](https://github.com/PerfectoCode/Samples/tree/master/Reporting/CSharp/UnitTesting) for a complete sample.

**using**

Add the following import statements to the base test class:

```CSharp
//Reportium required using statements 
using Reportium.test;
using Reportium.test.Result;
using Reportium.client;
using Reportium.model;
```

**UnitTesting configuration methods**


Create an instance of the ReportiumClient used to log test start/step/end events:

```CSharp
[ClassInitialize]
public static void beforeClass(TestContext testContextInstance)
{
   ...

   //Initialize Reportium Client
   reportiumClient = CreateReportingClient();
}

private static ReportiumClient CreateReportingClient()
{
   PerfectoExecutionContext perfectoExecutionContext = new PerfectoExecutionContext.PerfectoExecutionContextBuilder()
      .withProject(new Project("My first project", "v1.0")) //optional 
      .withContextTags(new[] { "sample tag1", "sample tag2", "c#" }) //optional 
      .withJob(new Job("Job name", 12345)) //optional 
      .withWebDriver(driver)
      .build();
   new Platform.PlatformBuilder().build();
   return PerfectoClientFactory.createPerfectoReportiumClient(perfectoExecutionContext);
}
```
## Test Steps

**Starting a new test**

```CSharp
[TestMethod]
public void RemoteWebDriverExtendedTest()
{
   //Starting a test with the following context tags.
   reportiumClient.testStart("MyTestName", new TestContextTags("MyTagName1", "MyTagName2", "MyTagName3"));
   
   ...

}
```

**Adding test steps**

Separate your test into actions using *test steps*.

```CSharp
reportiumClient.testStep("Navigate to google and search PerfectoCode GitHub");
driver.Navigate().GoToUrl("https://www.google.com");
```

**Stopping the test**

```CSharp
[TestCleanup]
public void afterTest()
{
   try
   {
      //test success, generates successful reporting 
      if (testContextInstance.CurrentTestOutcome == UnitTestOutcome.Passed)
      {
         reportiumClient.testStop(TestResultFactory.createSuccess());
      }
      //test fail, generates failure repostiung
      else
      {
         reportiumClient.testStop(TestResultFactory.createFailure("TestFailureMessage", null));
      }
   } 
   catch (Exception ex)
   {
      Console.WriteLine(ex.StackTrace);
   }
}
```

**Getting the report**

Get the report link by calling the reporting client.

```CSharp
[ClassCleanup]
public static void classCleanUpMethod()
{
   //retrieve the test report 
   try
   {
      var url = reportiumClient.getReportUrl();

      driver.Close();
      Console.WriteLine(url);

      //Optional open browser after test finished : 
      System.Diagnostics.Process.Start(url.ToString());
   }
   catch (Exception ex)
   {
      Console.WriteLine(ex.StackTrace);
   }

   //Close connection and ends the test
   driver.Quit();
}
```
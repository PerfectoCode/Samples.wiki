## Quick Start

Complete the below to easily get started with Reporting.

:information_source: Click [here](https://github.com/PerfectoCode/Samples/tree/master/Reporting/JavaScript/protractor-sample) for a complete sample.

:information_source: The below snippets are a standalone script that does not use any execution testing framework.

**Requires**

Add the following require statement to the test script:

```JavaScript
const Reporting = require('perfecto-reporting');
```

**Create the WebDriver**

:information_source: Click [here] (https://community.perfectomobile.com/series/27942) for a getting started with Protractor guide.

**Creating the Reporting client**

Create a instance of the ReportiumClient used to log test start/step/end events:

```JavaScript
function setupReportingClient(webdriver) {
  // Setup Perfecto reporting client
  const perfectoExecutionContext = new Reporting.Perfecto.PerfectoExecutionContext({
    webdriver,
    job: new Reporting.Model.Job("Job name" , 1234), // optional
    project: new Reporting.Model.Project("Project name" , "v0.1"), // optional
    tags: ['optional tag 1', 'optional tag 2'] // optional
  });
  return Reporting.Perfecto.PerfectoReportingClient(perfectoExecutionContext);
}
```

**Starting a new test**

```JavaScript
function myTest() {
  try {
    reportingClient.testStart('myTest');
    …
  }
```

**Adding test steps**

Separate your test into actions using _test steps_.

```JavaScript
…//selenium code
reportingClient.testStep('Do this');
…//selenium code
```

**Stopping the test**

```JavaScript
…//selenium code
reportingClient.testStep('Do that');
    // More Selenium code...
 
    reportingClient.testStop({
      status: Reporting.Constants.results.passed
    });
  } catch (err) {
    reportingClient.testStop({
      status: Reporting.Constants.results.failed,
      message: JSON.stringify(err)
    });
  }
}
```

**Getting the report**

Get the report link by calling the reporting client.

```JavaScript
reportingClient.getReportUrl()
        .then((url) => {
          console.log(`Report url ${url}`);
        });
```

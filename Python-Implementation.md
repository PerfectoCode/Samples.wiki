## Quick Start

Complete the below to easily get started with Reporting.

:information_source: Click [here](https://github.com/PerfectoCode/Samples/tree/master/Reporting/Ruby/test-unit) for a complete sample.

:information_source: The below snippets are a standalone script that does not use any execution testing framework.

**Requires**

Add the following import statement to the test's script:

```Python
from perfecto import PerfectoExecutionContext, TestResultFactory, TestContext, PerfectoReportiumClient
```

**Create the WebDriver**

**Creating the Reporting client**

Create a instance of the ReportiumClient used to log test start/step/end events:

```Python
# By default context_tags, job, project will be set to None
def create_reporting_client(self):
    perfecto_execution_context = PerfectoExecutionContext(self.driver, context_tags=None, job=None, project=None)
    self.reporting_client = PerfectoReportiumClient(perfecto_execution_context)
```

**Starting a new test**

```Python
@reportiumClient.testStart('Test Name', TestContext.new('Tag1', 'Tag2', 'Tag3'))
```

**Adding test steps**

Separate your test into actions using _test steps_.

```Python
…//selenium code
self.reporting_client.test_start('Test name', TestContext('Tag1','Tag2','Tag3'))
…//selenium code
```

**Stopping the test**

```Python
…//selenium code
try:
    if self.currentResult.wasSuccessful():
        self.reporting_client.test_stop(TestResultFactory.create_success())
    else:
        self.reporting_client.test_stop(TestResultFactory.create_failure(self.currentResult.errors,
                                                                                 self.currentResult.failures))
        # Print report's url
    print 'Report-Url: ' + self.reporting_client.report_url() + '\n'
except Exception as e:
    print e.message

self.driver.quit()

```

**Getting the report**

Get the report link by calling the reporting client.

```Python
print 'Report-Url: ' + self.reporting_client.report_url() + '\n'
```

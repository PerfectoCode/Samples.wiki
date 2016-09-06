## Quick Start

Complete the below to easily get started with Reporting.

:information_source: Click [here](https://github.com/PerfectoCode/Samples/tree/master/Reporting/JavaScript/protractor-sample) for a complete sample.

:information_source: The below snippets are a standalone script that does not use any execution testing framework.

**Requires**

Add the following require statement to the test script:

```Ruby
require 'perfecto-reporting'
```

**Create the WebDriver**

**Creating the Reporting client**

Create a instance of the ReportiumClient used to log test start/step/end events:

```Ruby
def create_reportium_client
  perfectoExecutionContext = PerfectoExecutionContext.new(
    PerfectoExecutionContext::PerfectoExecutionContextBuilder
      .withProject(Project.new('Reporting SDK Ruby', '1')) # Optional
      .withJob(Job.new('Ruby Job', 1)) # Optional
      .withContextTags('Test tag1', 'Test tag2', 'Test tag3') # Optional
      .withWebDriver(@driver)
      .build)

  @reportiumClient = PerfectoReportiumClient.new(perfectoExecutionContext)
end
```

**Starting a new test**

```Ruby
@reportiumClient.testStart('Test Name', TestContext.new('Tag1', 'Tag2', 'Tag3'))
```

**Adding test steps**

Separate your test into actions using _test steps_.

```Ruby
…//selenium code
@reportiumClient.testStep('Step1: navigate to google')
…//selenium code
```

**Stopping the test**

```Ruby
…//selenium code
if self.passed?
  @reportiumClient.testStop(TestResultFactory.createSuccess)
else
  @reportiumClient.testStop(TestResultFactory.createFailure(@exception.message, @exception))
end
```

**Getting the report**

Get the report link by calling the reporting client.

```Ruby
@reportiumClient.getReportUrl
```

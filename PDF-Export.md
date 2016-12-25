# Reporting PDF Format
Perfecto Reporting can provide two levels of reports in PDF format:
* Summary PDF Report - provides the full execution summary in PDF format, and provides a link to access the Summary Reports' library grid view, to access the Single Test Reports that comprise the full execution.
* Single Test PDF Report - provides a detailed report of a single test within the full test execution.

## Execution Summary PDF Report
The "Execution Summary PDF Report" contains:
* A header that presents a summary of the results of all tests in an execution. The header is repeated on each page of the report.
* Execution metadata for the full execution: start time, end time, duration, and owner.
* Link to the online Summary Report.
* List of all the single test units within the execution, and a link to view the online STR for the specific test.

<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/SummaryReport.png" alt="Summary Report PDF">

Obtain a URL to download this PDF by using the `reportPdfUrl` capability inside your test script. For example:

```java
String reportPdfUrl = (String)(driver.getCapabilities().getCapability("reportPdfUrl"));
```
You can use this URL in an API call in order to download the actual PDF file.
For more information on how to use reporting public APIs, visit [Reporting public APIs](https://github.com/PerfectoCode/Samples/wiki/Reporting-Public-APIs) page.
## Single Test PDF Report
The "Single Test PDF Report" contains all the details of a single test.

It contains:
* A header that includes the _Test Label_, for example the text associated with the test step, configured in the test script, the status of the test execution (Passed, Failed, or Unknown), and the start time of the execution.
* First page that details the test metadata 
     * Execution details: start time, end time, duration, owner
     * Device details: device type, id, OS, location.
     * Wind Tunnel persona information.
     * Test tags, 
     * Job and project information. 
* Information on the execution of each script step and the commands in each step. This may spread over many pages.

You can obtain the PDF by:

1. Using the link to the right of the single test in the _Summary PDF Report_ (see above), or the test name in the Reporting Library grid.
2. When displaying the online STR, use the **_Download PDF report_** menu item. 

<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/pdf_download_str.png" alt="PDF Download">



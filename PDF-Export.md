## Single Test PDF Report
The "Single Test PDF Report" contains all the details of a single test.

It contains test metadata like: start time, device info, persona, tags, job and project. It also contains all the steps and command details.

You can obtain the PDF by Downloading it from the test page in the Reportium website:

<img src="https://raw.githubusercontent.com/wiki/PerfectoCode/Samples/img/pdf_download_str.png" alt="PDF Download">


## Execution Summary PDF Report
The "Execution Summary PDF Report" contains the results of all tests in an execution. It also contains execution metadata like: start time, duration and owner.

You can obtain a URL to download this PDF by using the `reportPdfUrl` capability inside your test script. For example:

```java
String reportPdfUrl = (String)(driver.getCapabilities().getCapability("reportPdfUrl"));
```
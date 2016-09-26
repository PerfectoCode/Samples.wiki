### Q- How do I get started?
**A-** Complete the following:

1.	[Download the Perfecto plugin](https://www.perfectomobile.com/ni/resources/downloads/add-ins-plugins-and-extensions) (optional).
2.	Download Reporting SDK, [Java](Download-Java-Client), [JavaScript](Download-JavaScript-Client),  [C#](https://github.com/PerfectoCode/Samples/wiki/Download-C%23-Client), [Ruby] (https://github.com/PerfectoCode/Samples/wiki/Download-Ruby-Client), or [Python] (https://github.com/PerfectoCode/Samples/wiki/Download-Python-Client) clients
3.	Integrate Reporting into your test, for [Java](Java-Implementation), [JavaScript](JavaScript-Implementation), [C#](C%23-Implementation), [Ruby](Ruby-Implementation), or [Python](Python-Implementation)

### Q- I cannot log into Perfecto Reporting
**A-** Perfecto Reporting requires a Perfecto CQ Lab user. Use your Perfecto CQ Lab credentials to sign in.

If you are logging in for the first time, a login to the Perfecto CQ Lab is required before logging into Reporting.
Contact your lab admin for support.

### Q- I forgot my password or I want to change my password
**A-** Perfecto Reporting uses your Perfecto CQ Lab credentials. Restore or change your password from your Perfecto CQ Lab.

### Q- How can I manage my users?
**A-** User management is done from your Perfecto CQ Lab. Click here for a complete guide.

### Q- How do I access my Perfecto Reporting grid URL?
**A-** There are 3 alternative ways to access your report library.

1.	Open Reporting from the Reporting tab in your Perfecto CQ Lab.

    Users viewing the reports in the Reporting tab of the Perfecto interface can view the reports only within their own Lab. All execution reports in the lab are available.
2.	Get the report link by calling the reporting client from within your test.

    **Java**

    ```Java
//Open default browser to Report Library
String reportURL = reportiumClient.getReportUrl();
System.out.println("Report URL - " + reportURL);
if (Desktop.isDesktopSupported()) {
Desktop.getDesktop().browse(new URI(reportURL));
}
    ```
    :information_source: Complete code sample is available [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/Java/main-sample/test-after-reporting/src/main/java/com/perfectomobile/appTest/App.java).

    **JavaScript**

    ```JavaScript
reportingClient.getReportUrl()
        .then((url) => {
          console.log(`Report url ${url}`);
        });
    ```

    :information_source: Complete code samples are available [here](https://github.com/PerfectoCode/Samples/tree/master/Reporting/JavaScript/protractor-sample).

    **C#**
    ```CSharp
var url = reportiumClient.getReportUrl();
Console.WriteLine(url);
    ```

    :information_source: Complete code samples are available [here](https://github.com/PerfectoCode/Samples/tree/master/Reporting/CSharp/UnitTesting)

3.	Direct URL using your Perfecto CQ Lab TenantID

    :information_source: For CQ Labs hosted in the US use region code 01, for labs in Europe use region code 11.

    For example: `https://[yourCQLabTenantID].reporting-01.perfectomobile.com`

    Contact your system administrator for your Perfecto CQ Lab TenantID.
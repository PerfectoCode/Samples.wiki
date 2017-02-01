Select one of the following available Reporting download paths described below.

:information_source: Once completed, continue to [Implementation](https://github.com/PerfectoCode/Samples/wiki/Java-Implementation) to integrate Reporting into your test.

## Direct Download

:arrow_down: Direct download is available [here](https://repository-perfectomobile.forge.cloudbees.com/public/com/perfecto/reporting-sdk/reportium-java/).

Click on the latest version and download the `reportium-java-<version>.jar` file and add to your classpath.

Selenium 3 is supported since version 1.1.5

:information_source: If you are using **Allure** annotations download an additional artifact from [here](https://repository-perfectomobile.forge.cloudbees.com/public/com/perfecto/reporting-sdk/reportium-allure-integration/).

Click on the latest version and download the `reportium-allure-integration-<version>.jar` file and add to your classpath.

## Maven

1. Download [Maven](https://maven.apache.org/what-is-maven.html).
2.	Create a Maven project.
3.	Update your pom.xml file.<br/>
	Sample *pom.xml* file including reporting property and dependencies is available [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/Java/testng-sample/pom.xml).
    Instructions on working with Maven are available [here](https://community.perfectomobile.com/posts/915224).<br/>

    Add the Perfecto repository & the reporting dependencies:
    Note: the '<version>${reportium-sdk.version}</version>'is defined in the [properties](https://maven.apache.org/pom.html#Properties) section of the [pom file](http://maven.apache.org/guides/introduction/introduction-to-the-pom.html#Project_Interpolation).

```xml
<repository>
    <id>perfectomobile</id>
    <name>Perfecto mobile</name>
    <url>http://repository-perfectomobile.forge.cloudbees.com/public</url>
</repository>

...

<properties>        
    <reportium-sdk.version>1.1.10</reportium-sdk.version>
</properties>

...

<!-- Reportium SDK -->
<dependency>
    <groupId>com.perfecto.reporting-sdk</groupId>
    <artifactId>reportium-java</artifactId>
    <version>${reportium-sdk.version}</version>
</dependency>

<!-- Reportium SDK addition for Allure users -->
<dependency>
    <groupId>com.perfecto.reporting-sdk</groupId>
    <artifactId>reportium-allure-integration</artifactId>
    <version>${reportium-sdk.version}</version>
</dependency>
```

## Ivy

Add Perfecto’s repository to your `ivysettings.xml`:
```xml
<ivysettings>
    <settings defaultResolver="perfecto"/>
    <property name="perfecto-public"
              value="http://repository-perfectomobile.forge.cloudbees.com/public"/>
    <resolvers>
        <ibiblio name="perfecto" m2compatible="true" root="${perfecto-public}"/>
    </resolvers>
</ivysettings>
```


Add Perfecto jars to `ivy.xml`:
```xml
<!-- Reportium SDK -->
<dependency org="com.perfecto.reporting-sdk" name="reportium-java" rev="${reportium-sdk.version}"/>
<!-- Reportium SDK addition for Allure users  -->
<dependency org="com.perfecto.reporting-sdk" name="reportium-allure-integration" rev="${reportium-sdk.version}"/>
```

## Gradle

Update your build.gradle file with Perfecto’s repository and the required dependencies

```groovy
// Perfecto’s artifact repository
repositories {
    maven {
        url 'http://repository-perfectomobile.forge.cloudbees.com/public/'
    }
}
 
dependencies {
   // Reportium SDK
    compile 'com.perfecto.reporting-sdk:reportium-java:${reportium-sdk.version}'
    // Reportium SDK addition for Allure users
    compile 'com.perfecto.reporting-sdk:reportium-allure-integration:${reportium-sdk.version}'
}

```
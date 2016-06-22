The following describes the available Reporting download paths, including direct jar download, Maven, Ivy, and Gradle.

## Direct Download

Direct download is available [here](https://repository-perfectomobile.forge.cloudbees.com/public/com/perfecto/reporting-sdk/reportium-java/).

Click on the latest version and download the `reportium-java-<version>.jar` file and add to your classpath.

:information_source: **Allure annotations**

If you are using Allure annotations download an additional artifact from [here](https://repository-perfectomobile.forge.cloudbees.com/public/com/perfecto/reporting-sdk/reportium-java-annotations/).

Click on the latest version and download the `reportium-java-annotations-<version>.jar` file and add to your classpath.

## Maven

1. Download [Maven](https://maven.apache.org/what-is-maven.html).
2.	Create a Maven project.
3.	Add the Perfecto Reporting plugin to your pom.xml file.<br/>
    Base *pom.xml* file including all required Perfecto dependencies is available [here](https://community.perfectomobile.com/posts/915224).<br/>
	Sample *pom.xml* file including reporting property and dependencies is available [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/testng-sample/pom.xml).

```xml
<properties>
    <reportium-sdk.version>{latest-reporting-version}</reportium-sdk.version>
</properties>
<repositories>
    <repository>
        <id>perfectomobile</id>
        <name>Perfecto mobile</name>
        <url>http://repository-perfectomobile.forge.cloudbees.com/public</url>
    </repository>
</repositories>
<dependencies>
    <!-- Reportium SDK -->
    <dependency>
        <groupId>com.perfecto.reporting-sdk</groupId>
        <artifactId>reportium-java</artifactId>
        <version>${reportium-sdk.version}</version>
        </dependency>
    <dependency>
        <groupId>com.perfecto.reporting-sdk</groupId>
        <artifactId>reportium-testng</artifactId>
        <version>${reportium-sdk.version}</version>
    </dependency>
</dependencies>
```

## Ivy

Update your Ivy settings with:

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
    compile 'com.perfecto.reporting-sdk:reportium-java-annotations:${reportium-sdk.version}'
}

```
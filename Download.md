The following describes the available Reporting download paths, including direct jar download, Maven, Ivy, and Gradle.

## Direct Download

Direct download is available [here](https://repository-perfectomobile.forge.cloudbees.com/public/com/perfecto/reporting-sdk/reportium-java/).

Click on the latest version and download the `reportium-java-<version>.jar` file and add to your classpath.

:information_source: If you are using **Allure** annotations download an additional artifact from [here](https://repository-perfectomobile.forge.cloudbees.com/public/com/perfecto/reporting-sdk/reportium-java-annotations/).

Click on the latest version and download the `reportium-java-annotations-<version>.jar` file and add to your classpath.

## Maven

1. Download [Maven](https://maven.apache.org/what-is-maven.html).
2.	Create a Maven project.
3.	Add the Perfecto Reporting plugin to your pom.xml file.<br/>
    Base *pom.xml* file including all required Perfecto dependencies is available [here](https://community.perfectomobile.com/posts/915224).<br/>
	Sample *pom.xml* file including reporting property and dependencies is available [here](https://github.com/PerfectoCode/Samples/blob/master/Reporting/testng-sample/pom.xml).
    ```xml
<repositories>
    <repository>
        <id>perfectomobile</id>
        <name>Perfecto mobile</name>
        <url>http://repository-perfectomobile.forge.cloudbees.com/public</url>
    </repository>
</repositories>
```
4. Add the Reporting jar to your dependencies section:

    ```xml
<!-- Reportium SDK -->
<dependency>
    <groupId>com.perfecto.reporting-sdk</groupId>
    <artifactId>reportium-java</artifactId>
    <version>${reportium-sdk.version}</version>
</dependency>

<!-- Reportium SDK addition for Allure users -->
<dependency>
    <groupId>com.perfecto.reporting-sdk</groupId>
    <artifactId>reportium-java-annotations</artifactId>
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
<dependency org="com.perfecto.reporting-sdk" name="reportium-java-annotations" rev="${reportium-sdk.version}"/>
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
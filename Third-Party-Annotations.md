Perfecto reporting can access third-party tool annotations and include them into the report. 
For example, Allure @Step annotations can be added as test steps into the report. This is supported by adding the _reprotium-java-annotations_ dependency to your project and running with aspectj using the following configuration.

Below is a Maven pom.xml example, additional download options are available here.

```
    <properties>
        <aspectj.version>1.8.9</aspectj.version>
    </properties>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>${maven-surefire-plugin.version}</version>
            <configuration>
                <testFailureIgnore>false</testFailureIgnore>
                <argLine>
                    -javaagent:${settings.localRepository}/org/aspectj/aspectjweaver/${aspectj.version}/aspectjweaver-${aspectj.version}.jar
                </argLine>
            </configuration>
            <dependencies>
                <dependency>
                    <groupId>org.aspectj</groupId>
                    <artifactId>aspectjweaver</artifactId>
                    <version>${aspectj.version}</version>
                </dependency>
                <dependency>
                    <groupId>com.perfecto.reporting-sdk</groupId>
                    <artifactId>reportium-java-annotations</artifactId>
                    <version>${latest-reporting-version}</version>
                </dependency>
            </dependencies>
        </plugin>
    </plugins>
```
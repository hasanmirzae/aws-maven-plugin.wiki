# Welcome to the aws-maven-plugin wiki!

# Usage:
`mvn aws-maven-plugin:<goal>@<executionId>`

## Plugin goals:
1. **updateLambda** (to update a aws lambda)
2. **invokeLambda** (to invoke a aws lambda)

## pom.xml configuration

```xml
<pluginRepositories>
	<pluginRepository>
		<id>hasanmirzae-github-aws-maven-plugin-repo</id>
		<url>https://raw.github.com/hasanmirzae/aws-maven-plugin/mvn-repo/repository</url>
		<layout>default</layout>
		<snapshots>
			<enabled>true</enabled>
		</snapshots>
		<releases>
			<enabled>true</enabled>
		</releases>
	</pluginRepository>
</pluginRepositories>

<build>
	<plugins>
		<plugin>
			<groupId>com.epam</groupId>
			<artifactId>aws-maven-plugin</artifactId>
			<version>1.0.0-SNAPSHOT</version>
			<configuratins>
				<!-- common configuration for all goals (executions) -->
			</configuratins>
			<executions>
				<execution>
					<id>EXEC_1</id>
					<configuration>
						<!-- configuratins for spesific EXEC_1 -->
					</configuration>
				</execution>
				<execution>
					<id>EXEC_1</id>
					<configuration>
						<!-- configuratins for spesific EXEC_2 -->
					</configuration>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
```
Possible **common** configurations
```xml
<configuration>
	<lambdaName>LAMBDA_NAME</lambdaName>
	<region>AWS_REGION</region>
	<path>PATH_TO_LAMBDA_JAR</path>
        <!-- credential profile in ~/.aws/credentials -->
	<credentialProfile>CREDENTIAL_PROFILE</credentialProfile>
        <!-- you can also provide credentials by adding accessKey and secrecKey explicitly -->
        <accessKey>A_KEY</accessKey>
        <secretKey>A_SECRET</secretKey>
</configuration>
```
Possible **updateLambda** goal configurations
```xml
<configuration>
        <!-- lambdaName required -->
        <lambdaName>LAMBDA_NAME</lambdaName>
        <!-- region required -->
        <region>AWS_REGION</region>
        <!-- path required -->
	<path>PATH_TO_LAMBDA_JAR</path>
        <!-- description optional -->
	<description>Some explanation</description>
        <!-- alias optional-->
	<alias>DEV</alias>
        <!-- Map of key/value variable as lambda environment variables (optional) -->
	<variables>
		<var1>val1</var1>
		<someInt>123</someInt>
		<someString>Some string variable</someString>
	</variables>
</configuration>
```

Possible **invokeLambda** goal configurations
```xml
<configuration>
        <!-- lambdaName required -->
        <lambdaName>LAMBDA_NAME</lambdaName>
        <!-- region required -->
        <region>AWS_REGION</region>
        <!-- version or alias (optional) -->
	<qualifier>VER/ALIAS</qualifier>
        <!-- lambda payload (optional) -->
        <payloadJson>PATH_TO_JSON</payloadJson>
</configuration>
```
## Example of plugin configuration

```xml
<plugin>
<groupId>com.epam</groupId>
<artifactId>aws-maven-plugin</artifactId>
<version>1.0.0-SNAPSHOT</version>
<executions>
    <execution>
        <id>update-function</id>
        <phase>install</phase>
        <configuration>
            <path>target/lambda-1.0-SNAPSHOT.jar</path>
            <alias>DEV</alias>
            <variables>
                <someIntValu>123</someIntValu>
                <someFloatValue>123.123</someFloatValue>
                <someStringValue>Some text</someStringValue>
            </variables>
        </configuration>
        <goals>
            <goal>updateLambda</goal>
        </goals>
    </execution>
    <execution>
        <id>invoke-function</id>
        <phase>install</phase>
        <configuration>
            <payloadJson>${project.basedir}/src/main/resources/payload.json</payloadJson>
            <qualifier>DEV</qualifier>
        </configuration>
        <goals>
            <goal>invokeLambda</goal>
        </goals>
    </execution>
</executions>
<configuration>
    <region>eu-central-1</region>
    <lambdaName>DemoLambda</lambdaName>
    <credentialProfile>myCredentials</credentialProfile>
</configuration>
</plugin>
```
> 
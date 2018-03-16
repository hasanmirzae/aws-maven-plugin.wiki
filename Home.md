# Welcome to the aws-maven-plugin wiki!

# Usage:
`mvn aws-maven-plugin:<goal>@<executionId>`

## Plugin goals:
1. **updateLambda** (to update a aws lambda)
2. **invokeLambda** (to invoke a aws lambda)

## pom.xml configuration
```xml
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
## Possible **common** configurations
<configuration>
	<lambdaName>DemoLambda</lambdaName>
	<region>eu-central-1</region>
	<path>target/demo-lambda.jar</path>
        <!-- credential profile in ~/.aws/credentials -->
	<profile>hasanmirzae</profile>
        <!-- you can put accessKey and secrecKey explicitly -->
        <accessKey>A_KEY</accessKey>
        <secretKey>A_SECRET</secretKey>
</configuration>

## Possible **updateLambda** goal configurations
<configuration>
	<lambdaName>DemoLambda</lambdaName>
	<region>eu-central-1</region>
	<path>target/demo-lambda.jar</path>
	<profile>hasanmirzae</profile>
	<description>Some explanation</description>
	<alias>DEV</alias>
	<variables>
		<var1>val1</var1>
		<someInt>123</someInt>
		<someString>Some string variable</someString>
	</variables>
</configuration>
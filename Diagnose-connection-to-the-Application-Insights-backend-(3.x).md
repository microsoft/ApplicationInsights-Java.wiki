# Connection string check

First, please check the value of the [connection string](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-standalone-config#connection-string).

# Application Insights test

If you still have a connection problem, please follow the instruction below.

## You use a JDK 

Please download [agent-test.jar](https://aijava.blob.core.windows.net/tools/agent-test.jar).

If you use APPLICATIONINSIGHTS_CONNECTION_STRING environment variable to set the connection string, execute the following command line:

```bash
java -jar agent-test.jar
```


If you define the connection string in a configuration file, please read [this page](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-standalone-config#configuration-file-path) to adapt the command line above and be sure to have the

self-diagnostics features configured at the TRACE level:

```json
{
  "connectionString": "...",
  "selfDiagnostics": {
    "destination": "file+console",
    "level": "TRACE"
  }
}
```

## You use a JRE

Please download [app.jar](https://aijava.blob.core.windows.net/tools/app.jar) and the [last version of Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-in-process-agent#enable-azure-monitor-application-insights).

Please execute the following command line with [your connection string configured](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-standalone-config), [Application Insights enabled with a JVM argument](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-spring-boot#enabling-with-jvm-argument) and the [self-diagnostics at the TRACE level](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-standalone-config#self-diagnostics):

```bash
java -jar app.jar 
```


## Results

After the execution of the command line, the application will exit.

If the backend connectivity works, you should notice a TRACE on the Application Insights UI (_Transaction search_):

![trace-ai](https://user-images.githubusercontent.com/14811066/198268533-2edc08f9-8062-4229-935e-4023c40f9ebe.png)

Please send all log lines to Microsoft support and indicate if you can see the TRACE on the Application Insights UI.
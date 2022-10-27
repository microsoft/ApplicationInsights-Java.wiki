First, please check the value of the [connection string](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-standalone-config#connection-string).

Then, if you still have a connection problem, please download [agent-test.jar](https://aijava.blob.core.windows.net/tools/agent-test.jar).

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

After the execution of the command line, the application will exit.

If the backend connectivity works, you should notice a TRACE on the Application Insights UI (_Transaction search_):

![trace-ai](https://user-images.githubusercontent.com/14811066/198268533-2edc08f9-8062-4229-935e-4023c40f9ebe.png)

Please send all log lines to Microsoft support and indicate if you can see the TRACE on the Application Insights UI.
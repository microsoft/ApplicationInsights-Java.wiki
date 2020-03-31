# Configuration file

An example of ApplicationInsights.json configuration file:

```java
{
  "instrumentationSettings": {
    "connectionString": "InstrumentationKey=00000000-0000-0000-0000-000000000000",
    "preview": {
      "roleName": "Something Good",
      "roleInstance": "xyz123",
      "jmxMetrics": [
        {
          "objectName": "java.lang:type=Memory",
          "attribute": "HeapMemoryUsage.init",
          "display": "Initial Heap Memory"
        },
        {
          "objectName": "java.lang:type=ClassLoading",
          "attribute": "LoadedClassCount",
          "display": "Current Class Loaded Count"
        }
      ],
      "sampling": {
        "fixedRate": {
          "percentage": 10
        }
      },
      "heartbeat": {
        "enabled": true,  //<-- default
        "intervalSeconds": 900  //<-- default
      },
      "instrumentation": {
        "logging": {
          "threshold": "warn"  //<-- default
        }
      },
      "httpProxy": {
        "host": "myproxy",
        "port": 8080
      },
      "selfDiagnostics": {
        "destination": "console",   //<-- default
        "level": "error"  //<-- default
      }
    }
  }
}
```
# Logging threshold configuration

Threshold configuration values and how they correspond to logging levels in different logging frameworks:

| Threshold    | JUL     | Logback | Log4j  |
|--------------|---------|---------|--------|
| OFF          | OFF     | OFF     | OFF    |
| FATAL        | SEVERE  | ERROR   | FATAL  |
| ERROR/SEVERE | SEVERE  | ERROR   | ERROR  |
| WARN/WARNING | WARNING | WARN    | WARN   |
| INFO         | INFO    | INFO    | INFO   |
| CONFIG       | CONFIG  | DEBUG   | DEBUG  |
| DEBUG/FINE   | FINE    | DEBUG   | DEBUG  |
| FINER        | FINER   | DEBUG   | DEBUG  |
| TRACE/FINEST | FINEST  | TRACE   | TRACE  |
| ALL          | ALL     | ALL     | ALL    |


# Sending the agent logs to a file:

```java
      "selfDiagnostics": {
        "destination": "file",
        "directory": "/var/log/applicationinsights",
        "level": "error",
        "maxSizeMB": 10
      }
```
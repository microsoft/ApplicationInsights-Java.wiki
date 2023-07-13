This page aims to help to troubleshoot [JMX metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-jmx-metrics-configuration).

First, [download JMXTerm](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fjiaqi%2Fjmxterm%2Freleases%2Fdownload%2Fv1.0.2%2Fjmxterm-1.0.2-uber.jar&sa=D&sntz=1&usg=AOvVaw2m3E2DyM0RX3I09iemadRV).

After, start JMXTerm: `java -jar jmxterm-1.0.2-uber.jar`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/14f2ab9f-86b6-4e78-8ee6-a24bf7ad6f96)

Type `jvms` to have the PIDs of the Java applications.

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/cf74280a-c4dc-4d18-8bd9-5dae168319d1)

The `jvms` command may not work ([see](https://docs.cyclopsgroup.org/jmxterm/faq)). In this case, you can use the `jcmd` or `jps` Java command to retrieve the PID of your application before using JMXTerm.

Open a connection to your application: `open <PID>`.

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/47eb6b2a-c8e0-4f0f-8cc8-6f462c26ec1b)

Display the available domains: `domains`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/d890baa4-8174-4d27-bdb2-14bf3f302efa)


Select the wanted domain: `domain <domain-name>`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/e6a5454c-a8af-4294-b6f0-e4470f136126)

Display the MBeans for this domain: `beans`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/1aa7f782-e326-4f3f-aa3a-d5a84b9fc86e)

Select the wanted MBean: `bean <object-name>`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/2e5cac4e-de70-40d1-8b02-ff5a5e3c2287)

Display the attributes of this bean: `info`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/2f05f019-d219-4515-8a9d-822db7a882c1)

You can then evaluate an attribute: `get <attribute-name>`

![image](https://github.com/microsoft/ApplicationInsights-Java/assets/14811066/8d531751-3b20-42d5-af4d-5c241017316e)

_JMXTerm has added a `:` at the end of the objectName._

The  [JMX metrics configuration](https://learn.microsoft.com/en-us/azure/azure-monitor/app/java-jmx-metrics-configuration) has to contain available objectName and attribute name.

```json
"jmxMetrics": [
      {
        "name": "Troubleshoot JMX metric",
        "objectName": "java.lang:type=OperatingSystem",
        "attribute": "Name"
      }
]
```







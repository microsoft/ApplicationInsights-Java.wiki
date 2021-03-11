:warning: This feature is in preview

:warning: 3.0.3-BETA or later is required in order to use OpenTelemetry 1.0.0

## Enabling this feature

To enable this preview feature, add the following to your `applicationinsights.json` file:

```
{
  "preview": {
    "opentelemetryApiSupport": true
  }
}
```

## Adding OpenTelemetry API to your application

```
<dependencies>
  <dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
    <version>1.0.0</version>
  </dependency>
</dependencies>
```

## Adding custom dimensions to your request telemetry

```
Span.current().setAttribute("mydimension", "myvalue");
```

Note: if your code is inside of a Spring controller, `Span.current()` will reference the `InProc` dependency that represents the controller call. In this case, you will need to add your code to a web filter that runs before the Spring controller, at which time `Span.current()` will refer to the request.

Note: if you set an attribute named `enduser.id`, the value will be stored in the `user_Id` column in the Application Insights Logs table instead of as a custom dimension.

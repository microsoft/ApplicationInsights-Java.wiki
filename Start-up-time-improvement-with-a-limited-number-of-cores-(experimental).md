#

This feature is `experimental` and available from _Application Insights 3.4.6_.

## How to configure this feature?
First, create a `jvm-disable-c2.json` file with the following content:

```
[
  {
    match: [
      "*::*"
    ],
    c2: {
      Exclude: true
    }
  }
]
```

After that, add `-XX:+UnlockDiagnosticVMOptions -XX:CompilerDirectivesFile=path/jvm-disable-c2.json -Dapplicationinsights.experiment.clear-compiler-directives-after-initialization=true` to your JVM configuration.


## How to measure the startup time improvement with this feature?

You can measure the agent initialization time from the `JVM running for part` of the following log type:
`INFO  c.m.applicationinsights.agent - Application Insights Java Agent 3.4.6 started successfully (PID 3196, JVM running for 2.496 s).`

You can do this with and without this feature and compare the results.
Performance Counters Collection is done periodically (by default every minute)

You can be notified before and after the collection is done by implementing the _PerformanceCountersCollectionPlugin _interface (You can check [SamplePCPlugin](https://github.com/Microsoft/ApplicationInsights-Java/blob/master/samples/src/main/java/com/microsoft/applicationinsights/sample/SamplePCPlugin.java) example in 'samples')

You will need to implement the '_preCollection_' and '_postCollection_' methods.

Then you will need to configure that in the ApplicationInsights.xml under the __PerformanceCounters __tag. Example:

`		<PerformanceCounters>`

`		   <Plugin>com.microsoft.applicationinsights.sample.SamplePCPlugin</Plugin>`

`		</PerformanceCounters>`

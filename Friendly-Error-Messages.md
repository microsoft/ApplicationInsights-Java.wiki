## List of Friendly Error messages thrown by Java agent:

|No.| Message | Root cause | Possible Solution |
|---|--------------------------------------------------|--------------------------------------------------------|-----------------------------------------|
|1.|No connection string or instrumentation key provided| User didnot provide the connection string in config.| User has to provide connection string in config.|
|2.|ApplicationInsights Java Agent failed to connect to CdsProfiler end point. Unable to find valid certification path to requested target.| Customer probably using a custom Java keystore. | Customer might need to import the Application Insights endpoint SSL certificates into their Java Keystore.|
|3.|ApplicationInsights Java Agent failed to connect to Live metric end point. Unable to find valid certification path to requested target.| Customer probably using a custom Java keystore. | Customer might need to import the Application Insights Live Metric endpoint("https://rt.services.visualstudio.com") SSL certificates into their Java Keystore.|
|4.|ApplicationInsights Java Agent failed to send telemetry data. Unable to find valid certification path to requested target.|  Customer probably using a custom Java keystore. | Customer might need to import the Application Insights endpoint SSL certificates into their Java Keystore.|
|5.|ApplicationInsights Java Agent failed to connect to CdsProfiler end point. Unable to find valid certification path to requested target.| Customer probably using a custom Java keystore. | Customer might need to import the Application Insights endpoint SSL certificates into their Java Keystore.|
|6.|Telemetry processor configuration does not have valid regex: `user provided regex`| User did not provide a valid regex in telemetry processor config| User has to provide a valid regex in config.|
|.||||
|.||||
|.||||
|.||||
|.||||
|.||||
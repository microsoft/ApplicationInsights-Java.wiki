The Agent lets you know about any 'RuntimeException' that is thrown in your application.

To enable this ability you need to do so in the Agent's configuration file: 'AI-Agent.xml' which should be located in the same folder as the Agent jar.

An example:

`<?xml version="1.0" encoding="utf-8"?>`
`<ApplicationInsightsAgent>`

	`<Instrumentation>`

		`<BuiltIn>`
		         `<RuntimeException stackSize="7">`****
				`<Suppress>NumberFormatException</Suppress>`****

				`<Valid>com.mycompany.package.that.might.throw</Valid>`****
			`</RuntimeException>`****
		`</BuiltIn>`

	`</Instrumentation>`
`</ApplicationInsightsAgent>`

The Tag that enables this is RuntimeException
By default, the SDK will report the full stack trace of the exception. You can change that with the optional attribute 'stackSize' which is set to 7 in our example

By default the SDK will report every runtime exception within the application. You can suppress exceptions with the 'Suppress' keyword. In our example we suppress all 'NumberFormatException's. Please note that you can have multiple 'Suppress' tags

You can use the 'Valid' tag to instruct the Agent to report only RuntimeExceptions which have the 'Valid' package in their stack trace. In our example we ask for RuntimeExceptions which com.mycompany.package.that.might.throw is their stack
Please note that you can have multiple 'Valid' tags


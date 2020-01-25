Like most Java developers I am regularly writing microservices. There are so many basic features of microservices, that I decided to write my own mini-framework to speed up writing new ones and provide consistency between them all.

### Components
Just before we dive in, I will mention components. When you write a service, it will comprise many components, ideally each encapsulating a key feature of the service's functionality. Both my service and component classes are built on top of the [Google Guava Service](https://github.com/google/guava/wiki/ServiceExplained) which provides them with a lifecycle (e.g. startup and shutdown).

## Main class
Ok, so lets just write some code. The first step is to create the main class. There is a basic template for this:
```
public class MyFirstService extends AbstractService {

	/**
	 * Entry point for the service.
	 */
	public static void main(String[] args) {
		MyFirstService service = new MyFirstService(args);
		service.startAsync();
	}

	private final HeartbeatComponent heartbeat = new HeartbeatComponent();
	private final PropertiesComponent properties = new PropertiesComponent();
	private final JettyComponent jetty = new BasicJettyComponent();
	private final LoggingComponent logging = new LoggingComponent();

	public MyFirstService(String[] args) {
		super(args);
	}

	@Override
	protected void startupService() throws Exception {
		start(properties);
		start(logging);
		start(heartbeat);
		start(jetty);
	}

	@Override
	protected void shutdownService() throws Exception {
		stop(jetty);
		stop(heartbeat);
	}
}
```
### Properties File
Because a properties file is common to virtually every application you write, I use the PropertiesComponent by default. The details of this component are given below, but for quick-start purposes create the following empty file:

* `src/main/resources/config/instance1/common.properties`

Make sure the folder `src/main/resources` is included on the classpath. The `instance#` folder is numbered from the `service.instance` property detailed below.

### Command Line Arguments
Once this class has been created, all you need to do is run it! Not quite as simple as it sounds, as there are a few mandatory property (typically set by system properties, cannot be in the properties file):

Property | Description
------------ | -------------
service.name | The service name (e.g. MyFirst)
service.instance | The instance number (starting from 1)
service.port | The base port number (jetty, debug, jmx etc should be offset from this)
service.log.dir | The log directory
user.timezone | Must be UTC (forces all logs and timestamps to be consistent)

For example (JVM arguments):
```
-Duser.timezone=UTC
-Dservice.name=MyFirst
-Dservice.port=8860
-Dservice.instance=1
-Dservice.log.dir=.
```

Once the class is running, view the admin page at http://localhost:8860/ to see the available pages.
* MBean - this page provides a UI for accessing all the platform and custom MBeans
* System - this page provides an overview of the JVM and system it is running on (memory, disk space, threads, etc)
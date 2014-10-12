##Installation

AdminApiMonitor can be run in one of two ways: As a stand-alone executable jar file (java process) or as a managed [Processing Unit](http://docs.gigaspaces.com/xap100/the-processing-unit-overview.html).

We describe the following means of setting up your Monitor installation:

1. [Installer Script](#installer-script)
1. [Manual Installation](#manual-installation)
1. [Processing Unit Deployment](#processing-unit-deployment)
1. [Advanced Configurations](#advanced-configurations)

###Executable jar file deployment

A minimal executable jar file installation consists of the jar file itself, three configuration files, and a target directory into which log output will be deposited.

####Installer script

***By far*** the easiest way to bootstrap a working executable is to build from source by running one of the interactive installer scripts. They are available in the root of the project directory for both [Windows](/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/install.bat) and [non-Windows](/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/install.sh).

Both Windows and non-Windows scripts require [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) and [XAP jar installation](http://docs.gigaspaces.com/xap100/maven-plugin.html#installation).

######Windows:
```
% git clone https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor.git
% cd AdminApiMonitor
% run install.bat :: Follow on-screen instructions.
```

######Non-Windows (bash terminal):
```
% git clone https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor.git
% cd AdminApiMonitor
% ./install.sh # follow in-terminal instructions
```

At the end of the process, an installation directory will exist containing the executable jar file, it's configuration files and a run script.

####Manual installation

#####Step 1: Download the latest build

Downloads are available at [this directory](https://repository-jasonnerothin.forge.cloudbees.com/release/com/gigaspaces/sbp/AdminApiMonitor/). 

Production-quality versions have the name 1.0-mX where X is the milestone version tracked on the [issues page](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues). Download the milestone you wish (latest is usually the greatest). Be sure you are downloading the file named `AdminApiMonitor-1.0-mX-**executable**.jar`.

**Note:** We currently only build against a single version of XAP. Check [here](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/pom.xml#L10) for the version info. 

**Note:** Do not choose release version 1.0-m16. [It's versioned incorrectly.](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues/42)

#####Step 2: Provide JVM properties 

Information about XAP grid setup and some other details are stored in a simple properties file. A well-documented example is available [here](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/properties/admin_api_simple.properties).

Grid info should be passed to the executable as follows:

```
-Dproperties=/full/path/to/admin_api.properties
```
(The name of the file is not important.)

#####Step 3: Configure the logger

Metrics can be reported one metric at a time or in CSV mode (many metrics on one comma-separated line). If CSV mode is desired, the the `-c` param should be passed to the java virtual machine.

The output format is always determined by a logback configuration file. [Logback configuration documentation is given here.](http://logback.qos.ch/manual/configuration.html)

In non-CSV cases, the behavior of the appender may also be configured. Example configuration files are available for [email](/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/logback/logback-email.xml), [stdout](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/logback/logback-stdout.xml), or [CA Wily](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/logback/logback-wily.xml) formats. 

Pass your file to the JVM as follows:
```
-Dlogback.configurationFile=/path/to/config.xml`. 
```
(The name of the file is not important.)

Configuration for output to metrics databases like [Carbon](https://graphite.readthedocs.org/en/latest/carbon-daemons.html) or [InfluxDB](http://influxdb.com) are available, as well.

#####Step 4: Configure alerts

Alerts must be configured, even if they are not being used. Passing an [alerts configuration file](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/alerts-config.xml) to the JVM is accomplished using the `alerts.config` property, which must point to a fully-qualified file path:
```
-Dalerts.config=/full/path/to/alerts.xml
```
(The name of this file does not matter.)

To enable alerts:
```
-Dalerts.reporting=true
```

Either of these properties may alternatively be set in the properties file described in the [above](#step-2-provide-jvm-properties).

######Step 5: Put it all in a run script

```
java -Dproperties=%MONITOR_DIR%\admin-api.properties -Dlog.file=%LOG_DIR%\monitor.csv -Dlogback.configurationFile=%MONITOR_DIR%\logback-csv.xml -jar AdminApiMonitor-1.0-mX-executable.jar -c
```

####Processing Unit deployment

Individual configurations are identical for jar file or Processing Unit runtimes.

(***Under construction***)

Follow steps 1-4 of the [Manual Installation] instructions, but instead download `AdminApiMonitor-1.0-mX-pu.jar`.

#####Step 5: Update GSC_JAVA_OPTIONS environment variable

Add the following directives to a script that get calls during GSC start-up: 

```
GSC_JAVA_OPTIONS="${GSC_JAVA_OPTIONS} -Dproperties=$CONF_DIR\admin-api.properties -Dlog.file=${CONF_DIR}\monitor.csv -Dlogback.configurationFile=${CONF_DIR}\logback-csv.xml -Daam.args=c"
```

####Advanced Configurations

Configuration for distributed time series databases like [Carbon](http://graphite.readthedocs.org/en/latest/carbon-daemons.html) or [InfluxDB](http://influxdb.com) is beyond the scope of this documentation. 
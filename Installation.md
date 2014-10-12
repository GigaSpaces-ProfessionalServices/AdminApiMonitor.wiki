##Installation

AdminApiMonitor can be run in one of two ways: As a stand-alone executable jar file (java process) or as a managed [Processing Unit](http://docs.gigaspaces.com/xap100/the-processing-unit-overview.html).

Individual configurations are identical for jar file or Processing Unit runtimes.

###Executable jar file

A minimal executable jar file installation consists of the jar file itself, three configuration files, and a target directory into which log output will be deposited.

####Installer script

***By far*** the easiest way to bootstrap a working executable is to build from source by running one of the interactive installer scripts. They are available in the root of the project directory for both [Windows](/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/install.bat) and [non-Windows](/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/install.sh).

Both Windows and non-Windows scripts require [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) and [XAP jar installation](http://docs.gigaspaces.com/xap100/maven-plugin.html#installation).

At the end of the process, an installation directory will exist containing the executable jar file, it's configuration files and a run script.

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

####Manual installation

Installing an executable jar file requires the following three configurations be provided: 

1. XAP grid info
1. Metric output
1. Alerts configuration (see issue [#40](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues/40))

#####XAP grid info

Information about XAP grid setup and some other details are stored in a simple properties file. A well-documented example is available [here](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/properties/admin_api_simple.properties).

Grid info should be passed to the executable as follows: `-Dproperties=/full/path/to/admin_api.properties`. (The name of the file is not important.)

#####Metric output

Metrics can be reported one metric at a time or in CSV mode (many metrics on one comma-separated line). If CSV mode is desired, the the `-c` param should be passed to the java virtual machine.

Alternatively, the output is [configured](http://logback.qos.ch/manual/configuration.html) using a logback appender. Example configuration files are available for [email](/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/logback/logback-email.xml), [stdout](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/logback/logback-stdout.xml), or [CA Wily](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/logback/logback-wily.xml) formats. In such a case the configuration should be passed to the executable as follows: `-Dlogback.configurationFile=/path/to/config.xml`. (The name of the file is not important.)

Configuration for output to metrics databases like [Carbon](https://graphite.readthedocs.org/en/latest/carbon-daemons.html) or [InfluxDB](http://influxdb.com) are available, as well.

#####Alerts configuration

Alerts must be configured, even if they are not being used. Passing an [alerts configuration file](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/alerts-config.xml) to the JVM is accomplished using the `alerts.config` property, which must point to a fully-qualified file path. `-Dalerts.reporting=true` enables the alerts.

Both of these properties may be set in the properties file described in the [XAP Grid Info section](#xap-grid-info).
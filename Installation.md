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

Information about XAP grid setup and some other details are stored in a simple properties file. An well-documented example is available [here](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/src/main/resources/properties/admin_api_simple.properties).
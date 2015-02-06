GS Monitor must be run as an executable jar file (java process).

1. [Manual Installation](#manual-installation)
1. [Advanced Configurations](#advanced-configurations)

###Manual installation

####Step 1: Download the latest build

Downloads are available at [this directory](https://repository-jasonnerothin.forge.cloudbees.com/release/com/gigaspaces/sbp/AdminApiMonitor/). 

Production-quality versions have the name 1.0-mX where X is the milestone version tracked on the [issues page](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues). Download the milestone you wish (latest is usually the greatest). Be sure you are downloading the file named `AdminApiMonitor-1.0-mX-**executable**.jar`.

**Note:** We currently only build against a single version of XAP. Check [here](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/pom.xml#L10) for the version info. 

**Note:** Do not choose release version 1.0-m16. [It's versioned incorrectly.](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues/42)

####Step 2: Run it.
```
java -jar AdminApiMonitor-1.0-mX-executable.jar
```
####Step 3: Follow onscreen instructions to set your options.

####Advanced Configurations

Configuration for distributed time series databases like [Carbon](http://graphite.readthedocs.org/en/latest/carbon-daemons.html) or [InfluxDB](http://influxdb.com) is beyond the scope of this documentation. 
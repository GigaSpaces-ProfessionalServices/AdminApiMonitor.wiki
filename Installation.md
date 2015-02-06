GS Monitor must be run as an executable jar file (java process).

1. [Manual Installation](#manual-installation)
1. [Advanced Configurations](#advanced-configurations)

###Manual installation

####Step 1: Download the latest build

The latest build is available [here](https://jasonnerothin.ci.cloudbees.com/job/AdminApiMonitor/28/com.gigaspaces.sbp$AdminApiMonitor/artifact/com.gigaspaces.sbp/AdminApiMonitor/1.0-SNAPSHOT/AdminApiMonitor-1.0-SNAPSHOT-executable.jar). 

**Note:** We currently only build against a single version of XAP. Check [here](https://github.com/GigaSpaces-ProfessionalServices/AdminApiMonitor/blob/master/pom.xml#L10) for the version info. 

####Step 2: Run it.
```
java -jar AdminApiMonitor-1.0-mX-executable.jar
```
####Step 3: Follow onscreen instructions to set your options.

####Advanced Configurations

Configuration for distributed time series databases like [Carbon](http://graphite.readthedocs.org/en/latest/carbon-daemons.html) or [InfluxDB](http://influxdb.com) is beyond the scope of this documentation. 
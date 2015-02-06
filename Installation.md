GS Monitor must be run as an executable jar file (java process).

You need to specify which version of XAP you want to build against, e.g. mvn clean package -Dgigaspaces.version=9.7.1-10800-RELEASE

In the target directory, there’ll be a file named GsMonitor-1.1.jar

java -jar GsMonitor.jar . Follow the onscreen instructions.

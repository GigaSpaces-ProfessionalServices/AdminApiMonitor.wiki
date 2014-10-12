##Installation

AdminApiMonitor can be run in one of two ways: As a stand-alone executable jar file (java process) or as a managed [Processing Unit](http://docs.gigaspaces.com/xap100/the-processing-unit-overview.html).

Individual configurations are identical for jar file or Processing Unit runtimes, though the mechanism for providing the configuration to the runtime differs slightly. (Providing the monitor executable with the relevant configuration files is different than telling the Processing Unit where to find the same files; the files can be identical, however.)

###Executable jar file

Installing an executable jar file requires the following three configurations be provided: 

1. XAP grid info
1. Metric output
1. Alerts configuration (see issue [#40](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues/40))
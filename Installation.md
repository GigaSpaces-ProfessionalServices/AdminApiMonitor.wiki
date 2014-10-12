##Installation

AdminApiMonitor can be run in one of two ways: As a stand-alone executable jar file (java process) or as a managed [Processing Unit](http://docs.gigaspaces.com/xap100/the-processing-unit-overview.html).

Individual configurations are identical for jar file or Processing Unit runtimes. (**However**, we need to use a different mechanism to specify the location of the configuration files for the executable jar file versus the Processing Unit.)

###Executable jar file

If you have access to a development machine, the easiest way to bootstrap a working executable is to run build from source by allowing one of the "installation scripts" to run. They are available in the root of the project directory for both [Windows](/GigaSpaces-ProfessionalServices/AdminApiMonitor/install.bat) and [non-Windows](/GigaSpaces-ProfessionalSerivces/AdminApiMonitor/install.sh).

Installing an executable jar file requires the following three configurations be provided: 

1. XAP grid info
1. Metric output
1. Alerts configuration (see issue [#40](/GigaSpaces-ProfessionalServices/AdminApiMonitor/issues/40))
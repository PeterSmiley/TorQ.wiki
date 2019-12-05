Monit for Dummies
===============

**Monit** is a small open source utility for monitoring and managing UNIX systems. Monit's ease of use makes it the perfect tool for tracking the status of TorQ processes. 

Installation
------------
Monit is included in most Unix distributions but can also be downloaded from [here](https://mmonit.com/monit/#download). This monit addition to TorQ allows the monit config files to be easily generated, based on the contents of the process.csv file. 

The basic monit directory which has been added to TorQ can be seen below: 
```
${TORQHOME}
|---monit
    |---bin
    |   |---monit.sh 
    |---templates 
        |---monitalert.cfg
        |---monitrc
        |---monittemplate.txt
```

It is important to mention that AquaQ will not offer support for **monitalert.cfg** and **monitrc**. Those two files have been added as an example on how **monit** can be configured to monitor your system and to offer an out-of-the-box configuration that you can use to test that **monit** works.  If the monit installation contains an updated version of monitrc, this should be used instead. 

Features
--------
Monit is only available for UNIX and it comes with a bash script that you can use to generate the configuration and start the processes. More details on how you use this script can be found below. 

We have also included a standard **monitrc** which will: 
+ Set the check interval to 30 seconds 
+ Set the location of the **monit.log** file 
+ Set the location of **monit.state** fsile 
+ Define the **mail alert** basic configuration 
+ Define the **e-mail format**
+ Set the **interface port** (11000) **user** and **password**
+ Set the location of the ***.cfg** files 

The **monitalert.cfg** is only an example on how you can configure your own alerts for monitoring your UNIX system. There are no TorQ specific examples in this file. 

The only file which will be updated with future TorQ releases is the **monittemplate.txt** which generates the **monitconfig.cfg**. An example is included below: 

```
check process tickerplant1
  matching "15000 -proctype tickerplant -procname tickerplant1"
    start program = "/bin/bash -c '/home/USER/torqprodsupp/torqdev/deploy/torq.sh start tickerplant1'"
      with timeout 10 seconds
    stop program = "/bin/bash -c '/home/USER/torqprodsupp/torqdev/deploy/torq.sh stop tickerplant1'"
    every "* * * * *"
    mode active
```

Usage Guide
-----------
If you want to use **monit** to monitor your UNIX system and TorQ processes you must first generate the configuration files and then start **monit**. We will assume that you start with a fresh copy of TorQ. 
1. Install TorQ and the any optional customisations (e.g. the TorQ Finanace Starter Pack)
2. Navigate to **${TORQHOME}/monit/bin/**
3. Execute:  
    * `. monit.sh generate all` - to generate all the config, alert and monitrc files 

However, you can also use your own configuration files by either creating a new directory in monit called **config** and moving all the *.cfg files and the **monitrc** file in there or by modifying the last line in the monitrc to point to the folder where the *.cfg files can be found. 

Once all config files have been generated, you can start the monit daemon by running the following command:
```
. monit.sh init
```

## Useful Monit Commands
There are a number of monit commands which have been configured in TorQ to easily track and monitor processes. Each command is executed using the following syntax:
```
. monit.sh <COMMAND>
```
The table below shows some of the functions that can be executed via the `monit.sh` shell script. In each case, the argument, "procname" refers to the service name listed in the `monitconfig.cfg` file which can be found in `${TORQHOME}/monit/config/`

|Command|Arguments|Description|
|--|--|--|
|`init`|N/A|Initialises the monit daemon and starts web interface on specified port|
|`run`|See below|Allows monit commands to be run through one function|
|`quit`|N/A|Kills the monit daemon process|

The following commands show the functions that can be run using the `run` command. Syntax for use of these function is:
```
. monit.sh run <COMMAND> 
```
|Command|Arguments|Description|
|--|--|--|
|`start`|[ all \| procname ]|Starts named services and enables monitoring|
|`stop`|[ all \| procname ]|Stops named services and disables monitoring|
|`restart`|[ all \| procname ]| Restarts named services|
|`monitor`|[ all \| procname ]|Enable monitoring of named services. In the case of named processes, monit will also enable monitoring on all services that this service depends on|
|`unmonitor`|[ all \| procname ]|Disable monitoring of named services. In the case of named processes, monit will also disable monitoring on all services that this service depends on|
|`status`|[ procname ]|Prints service status information. If no argument supplied, will print information for all services|
|`summary`|[ procname ]|Print short status summary. If no argument supplied, will print summary of all processes|
|`report`|[ up \| down \| initialising \| unmonitored \| total ]|Report services state. Output can be easily parsed by scripts. Without arguments, will print a short overview of the process managed by monit|
|`reload`|N/A|Reinitialise the monit daemon. The daemon will reread its configuration, close and reopen log files|

## Alerting with Monit
Monit by default will raise an alert in the following situations:

 - A service does not exist (e.g. process is not running)
 - Cannot read service data (e.g. cannot get filesystem usage)
 - Execution of a service related script failed (e.g. start failed)
 - Invalid service type (e.g. if path points to directory instead of file)
 - Custom test script returned error
 - Ping test failed
 - TCP/UDP connection and/or port test failed
 - Resource usage test failed (e.g. cpu usage too high)
 - Checksum mismatch or change (e.g. file changed)
 - File size test failed (e.g. file too large)
 - Timestamp test failed (e.g. file is older then expected)
 - Permission test failed (e.g. file mode doesn't match)
 - An UID test failed (e.g. file owned by different user)
 - A GID test failed (e.g. file owned by different group)
 - A process' PID changed out of Monit's control
 - A process' PPID changed out of Monit control
 - Too many service recovery attempts failed
 - A file content test found a match
 - Filesystem flags changed
 - A service action was performed by administrator
 - A network link failed
 - A network link capacity changed
 - A network link saturation failed
 - A network link upload/download rate failed
 - Monit was started, stopped or reloaded

### Configuring Alerts
These alerts can be configured to me sent via email to a specified recipient using the monit control file in `${TORQHOME}/monit/config/monitrc`. An account must be configured for monit to use to send emails, with the appropriate SMTP server information. Example configuration for an Office 365 account is shown below:
```
set mailserver smtp.office365.com port 587
	username "[INSERT EMAIL ADDRESS OF SENDER]" password "[INSERT PASSWORD]"
	using tlsv1
	with timeout 30 seconds
```
The format of the mail must also be configured in the `monitrc` file. Example config is shown below:
```
	set mail-format {
	from [INSERT EMAIL ADDRESS OF SENDER]
	subject [$SERVICE] monit alert -- $EVENT at $DATE
	message: Monit Report:
ACTION: $ACTION
SERVICE: $SERVICE
DATE: $DATE
HOST: $HOST
DESCRIPTION: $DESCRIPTION

Powered by Monit

This message has been generated automatically!
	}
```
Once the mail format and the sender have been configured, alert recipients can be specified using:
```
set alert [INSERT RECIPIENT EMAIL]
```
## Additional Information
Logs of information, errors, warnings are stored in the self generated log file stored at `${TORQHOME}/monit/logs/monit.log`

More information on alerts and all other monit services can be found in the [Monit manual](https://mmonit.com/monit/documentation/monit.html)
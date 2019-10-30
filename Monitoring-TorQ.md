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
    * `bash monit.sh generate all` - to generate all the config, alert and monitrc files 

However, you can also use your own configuration files by either creating a new directory in monit called **config** and moving all the *.cfg files and the **monitrc** file in there or by modifying the last line in the monitrc to point to the folder where the *.cfg files can be found. 

Once all config files have been generated, you can start the monit daemon by running the following command:
```
bash monit.sh init
```

## Useful Monit Commands
There are a number of monit commands which have been configured in TorQ to easily track and monitor processes. Each command is executed using the following syntax:
```
bash monit.sh <command>
```
The table below shows some of the functions that can be executed via the `monit.sh` shell script. In each case, the argument, "procname" refers to the service name listed in the `monitconfig.cfg` file which can be found in `${TORQHOME}/monit/config/`

|Command|Arguments|Description|
|--|--|--|
|`init`|N/A|Initialises the monit daemon and starts web interface on specified port|
|`start`|[ all \| procname ]|Starts named services and enables monitoring|
|`stop`|[ all \| procname ]|Stops named services and disables monitoring|
|`restart`|[ all \| procname ]| Restarts named services|
|`monitor`|[ all \| procname ]|Enable monitoring of named services. In the case of named processes, monit will also enable monitoring on all services that this service depends on|
|`unmonitor`|[ all \| procname ]|Disable monitoring of named services. In the case of named processes, monit will also disable monitoring on all services that this service depends on|
|`status`|[ procname ]|Prints service status information. If no argument supplied, will print information for all services|
|`summary`|[ procname ]|Print short status summary. If no argument supplied, will print summary of all processes|
|`report`|[ up \| down \| initialising \| unmonitored \| total ]|Report services state. Output can be easily parsed by scripts. Without arguments, will print a short overview of the process managed by monit|
|`reload`|N/A|Reinitialise the monit daemon. The daemon will reread its configuration, close and reopen log files|
|`quit`|N/A|Kills the monit daemon process|

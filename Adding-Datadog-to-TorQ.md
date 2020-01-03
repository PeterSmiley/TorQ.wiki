# Datadog Monitoring for TorQ
Datadog is a monitoring service for cloud-scale applications, providing monitoring of servers, databases, tools, and services, through a SaaS-based data analytics platform. This basic manual explains how to set up TorQ and Datadog on a Linux VM system. It will explain how to set up generic Datadog checks as well as more customized TorQ checks.

## Prerequisites

Download virtual machine, download ubuntu [here](https://ubuntu.com/download/desktop) and install ubuntu on virtual machine - instructions  [here.](https://websiteforstudents.com/how-to-install-ubuntu-16-04-17-10-18-04-on-vmware-workstation-guest-machines/)

Install curl : 

```sudo apt install curl```

Install git: 

```sudo apt install git```

Install rlwrap:

```sudo apt install rlwrap```

Install netstat:

```sudo apt install net-tools```

Download kdb+ [here](https://kx.com/download) and install kdb+ - instructions [here.](https://code.kx.com/v2/learn/install/linux/)

In .profile file add the following line:

```export PATH=$PATH:"~/q/l32/q"```

Source .profile file:

```source .profile```

In /etc/environment add the append the following to the end of the PATH (changing USERNAME to host username):

```:/home/USERNAME/q/l32/```

Source the file

```source /etc/environment```

### Installing qcon to access processes

The Kx repo can be found [here.](https://github.com/KxSystems/kdb)

Clone the repo in your home directory:

```git clone https://github.com/KxSystems/kdb.git```

Make sure qcon is an executable (run the following command in the kdb/l32 directory):

``` chmod 0755 qcon```

In the .bashrc file of the home directory add the following line:

``` alias qcon='QHOME=~/q rlwrap -r ~/kdb/l32/qcon'```

Then source the .bashrc:

```source .bashrc```

You can now access the processes using qcon:

qcon :\<portnumber\>:\<username\>:\<password\>

### Sign up for datadog and install the datadog agent

Sign up to datadog [here.](https://www.datadoghq.com/)

Create your login details and select "next".

Supply Datadog with additional information, if necessary, and select "next".

Choose your operating system to get installation information for the datadog agent.

Copy and paste the "easy one-step install" line into the terminal. This will install the datadog agent on Linux.
    
After several minutes the Datadog agent installation will be complete.

## Installation of TorQ
To set up TorQ on your Virtual Machine visit the TorQ repository at the AquaQAnalytics GitHub [here.](https://github.com/AquaQAnalytics/)

Find the TorQ (and TorQ-Finance-Starter-Pack (TorQ-FSP) if it being used) repository and copy the clone link.

Make a directory for your TorQ and git clone the repository in the new directory:

```git clone https://github.com/AquaQAnalytics/TorQ.git ```

If you are using TorQ-FSP you will need to git clone it:

```git clone https://github.com/AquaQAnalytics/TorQ-Finance-Starter-Pack.git```

Then run the following line:

``` cp -r ./TorQ-Finance-Starter-Pack/* TorQ/```

In the TorQ directory you will need to choose the base port for your processes in the setenv.sh file. Open the setenv.sh file and edit the following line to contain your desired KDBBASEPORT (6000 is default) and DOGSTATSD_PORT(8125 is default):

```export KDBBASEPORT=6000```

```export DOGSTATSD_PORT=8125 ```

Set the environment by running the following line in the TorQ home directory:

```source setenv.sh```

### Setting up DataDog
To choose which processes will be monitored by Datadog the process.csv file should be edited. The last column of the file should contain a "1" for each process to be added to the process.yaml and a "0" for processes which will not be added. If this file doesn't contain the monitor column then all process will be added to the process.yaml file.

Go to the datadog directory in TorQ and run the setupdatadog.sh file:

```bash setupdatadog.sh```

If you are happy to added a crontab to schedule checks respond to the prompt with y. If not press n and schedule the checks yourself.

### Running Datadog with TorQ

To start the stack in TorQ home directory:

```./torq.sh start all```

Restart the datadog agent with the TorQ stack running:

```sudo service datadog-agent restart```

Note: If the service wrapper is not available on your system, use:

```sudo systemctl restart datadog-agent```

Additional commands:
To check the status of the agent:

```sudo service datadog-agent status```

or

```sudo systemctl status datadog-agent```


To get the stack summary:

```./torq.sh summary```

To stop the stack:

```./torq.sh stop all```

To restart the stack:

```./torq.sh restart all```

If there are any issues in a process running the following line allows you to enter debug mode:

```./torq.sh debug <processname>```

### Adding monitors and a dashboard

#### Importing the example dashboard

Select "Dashboards" on the datadog panel, select "New Dashboard" and then select "New Screenboard". Select the settings icon and "Import dashboard JSON...".

In the terminal open the datadog folder and run the following command:

```cat Example_TorQ_Monitoring_Dashboard.json```

Copy the output (ensure only the output is copied) and paste it using Ctrl + V into the "Import dashboard JSON" window.

You will be prompted whether you want to replace whatever is on the screenboard - select "Yes, Replace". This will load the basic dashboard.

#### Importing default monitors

Select "Monitors" on the datadog panels, select "New Monitor" and select "Import". 

In the terminal open the monitors folder found within the datadog folder. The monitors are separated into their functions - ProcessUp (simple checks to show if process is up or down), SystemChecks (datadog agent check, disk space checks etc.) and TorQSpecific checks (Tickperplant log message count is increasing, date in the RDB is correct etc.).

Run the cat command to print the contents of the file to the terminal.

Copy and paste the JSON formatted text into the "import monitor" box to import the monitor and select "Save".

The monitor will now appear in the "Monitors - Manage Monitors" page. This can also now be added to your dashboard.

#### Adding custom monitors
For all the monitors:

Select "Monitors" on the menu panel on the homepage of the Datadog account and select "New Monitor". Select "Metric" from the next page.

Under "Choose the detection method" select "Threshold Alert".

Use the following monitor sections to fill in the "Define a metric section" and "Set alert conditions".

Under "Say what's happening" the monitor name can be added and a short description such as those in the table can be added below - as well as @username@server.com for the email address which should be alerted. A tag can be added to group together metrics for dashboard features and a separate tag should be used for each type of monitor.
 
Under "Notify your team" the email address added to the description should appear, if not add the email address and select "Save".

#### System Monitors

These monitors can be used to check memory, disk space etc. Suggested tag:systemchecks
Use the table below to create metrics for each feature:

| Monitor  | Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
| Data Disk Space| ```system.disk.in_use``` |below, at least once, 5 minutes | 0.8    |Checks that disk usage does not exceed 80% |
| Host Uptime| ```system.uptime```  |below, at least once, 5 minutes|300   |Checks that system uptime does not fall below 300 seconds |
| Swap Available (%)| ```system.swap.pct_free``` |below, at least once, 5 minutes|  0.15  |Alerts users when Swap memory available is below 15% |

#### Process Monitors

#### Process check
A process check can be used to check if a process is up or not. Suggested tag:processcheck

![](https://i.paste.pics/776b549ca54c55fc00d152c6cf797a0d.png)

| Process| Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
|discovery1| ```system.processes.number{discovery1}```| above, at least once, 5 minutes | 80 | Alerts users when the discovery1 process is down |
|tickerplant1| ```system.processes.number{tickerplant1}```| above, at least once, 5 minutes | 80 | Alerts users when the tickerplant1 process is down |
|rdb1| ```system.processes.number{rdb1}```| above, at least once, 5 minutes | 80 | Alerts users when the rdb1 process is down  80%|
|wdb1| ```system.processes.number{wdb1}```| above, at least once, 5 minutes | 80 | Alerts users when the wdb1 process is down |
|hdb1| ```system.processes.number{hdb1}```| above, at least once, 5 minutes | 80 | Alerts users when the hdb1 process is down %|

#### CPU Usage
Processes can be monitored to make sure they do not exceed a certain threshold of CPU usage. The information in the following table can be used to create process CPU usage monitors. Suggested tag:cpuusage.

| Process| Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:-----------------| 
|discovery1| ```system.processes.cpu.pct{discovery1}```| above, at least once, 5 minutes | 80 | Alerts users when the CPU usage for discovery is above 80%|
|tickerplant1| ```system.processes.cpu.pct{tickerplant1}```| above, at least once, 5 minutes | 80 | Alerts users when the CPU usage for tickerplant is above 80%|
|rdb1| ```system.processes.cpu.pct{rdb1}```| above, at least once, 5 minutes | 80 | Alerts users when the CPU usage for RDB is above 80%|
|wdb1| ```system.processes.cpu.pct{wdb1}```| above, at least once, 5 minutes | 80 | Alerts users when CPU usage for WDB is above 80%|
|hdb1| ```system.processes.cpu.pct{hdb1}```| above, at least once, 5 minutes | 80 | Alerts users when CPU usage for HDB is above 80%|

#### Process System Usage
Processes can be monitored to make sure they do not exceed a certain threshold of process memory. The information in the following table can be used to create process memory usage monitors. Suggested tag:memoryusage.

| Process| Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
|discovery1| ```system.processes.mem.pct{discovery1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|
|tickerplant1| ```system.processes.mem.pct{tickerplant1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for tickerplant is above 80%|
|rdb1| ```system.processes.mem.pct{rdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for RDB is above 80%|
|wdb1| ```system.processes.mem.pct{wdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for WDB is above 80%|
|hdb1| ```system.processes.mem.pct{hdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for HDB is above 80%|

#### TorQ Specific Checks
The tdog.q file in code/common/ is loaded into all TorQ processes and runs specific checks on the tickerplant, RDB, WDB and HDB. Suggested tag:torqchecks 

![](https://i.paste.pics/6e8d0cc0fde88c3a87adbb45d7394bba.png)

These can be added using the table below:

| Process| Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
|tickerplant1 | ```process_tickerplant1_check``` | `below`, `at least once`, `5 minutes` | `1` | Checks that the tickerplant receiving updates |
| rdb1 | ```process_rdb1_check``` | `below`, `at least once`, `5 minutes` | `1` | Checks that the RDB has the correct current date |
| wdb1 | ```process_wdb1_check``` | `below`, `at least once`, `24 hours` | `1` | Checks that the WDB is writing to disk |
|hdb1 | ```process_hdb1_check``` | `below`, `at least once` , `5 minutes` | `1` | Checks that the HDB reload is working, the previous day's data has saved down and that there is data is quote and trade tables. |

### Creating a Dashboard
Select "Dashboards" on the menu panel on the homepage of the Datadog account and further select "New Dashboard" and then enter a name for your dashboard and select "New Screenboard".

#### Monitor Summaries
A monitor summary can show the status of monitors in one place as shown below:

![](https://i.paste.pics/4064b8df79e3c088487f8b35445992b5.png)

To create a summary of the TorQ checks on the "Edit Widgets" section of the dashboard select the monitor summary and drag it to the appropriate place on your dashboard.
Under "Search for monitors to summarize" type ```tag:torqchecks``` or the tag chosen for the TorQ checks. You may change display settings and add a title and select "done".
This monitor will show the status of your checks in one place.

Other tags can be used for create a system monitor summary and process checks summary.

#### Individual data check alerts

The indiviudal TorQ checks can be set up as shown below:
![](https://i.paste.pics/e237d6627299e087fd48e9256793fcbd.png)

To create these tiles select "Edit Widgets" in the dashboard and drag the "Query Value" tile onto the dashboard.
Use the information in the following table to complete the table below:

| Process| Metric | Value | Decimal Places|
| :------- | :---- | :---: |:----| 
|tickerplant1 | process_tickerplant1_check | Last | 0 |
|rdb1 | process_rdb1_check | Last | 0 |
|hdb1| process_hdb1_check | Last | 0 |
|wdb1| process_wdb1_check | Last | 0 |


The following image shows an example rdb1 check set up:
![](https://i.paste.pics/906ae5e87b0c91b389be232894297516.png)

To set when the wdb writes data to disk intraday an additional check can be added. Select "Timeseries" and use the image below to fill in the rest of the check:
![](https://i.paste.pics/38a44518f953a7e58125e23a7a261c58.png)

#### CPU/Process memory consumption of each process (%)
Graphs can be created to show line graphs showing CPU or Process memory usage of each process. This can be useful to easily see spikes or troughs in usage that might indicate some problems early.

To create these select "Edit Widgets" in the dashboard and drag the "Timeseries" tile onto the dashboard. Add the metric as in the CPU monitor table for the CPU usage and as in the Process memory monitor for the Process monitor usage. Add each process to be displayed and name the tile. An example is shown below:
![](https://i.paste.pics/ce4b07ea10f13e4485732cda9cec95e1.png)

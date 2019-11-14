# Datadog Monitoring for TorQ
Datadog is a monitoring service for cloud-scale applications, providing monitoring of servers, databases, tools, and services, through a SaaS-based data analytics platform. This basic manual explains how to set up TorQ and Datadog on a Linux VM system. It will explain how to set up generic Datadog checks as well as more customized TorQ checks.

## Installation of TorQ
To set up TorQ on your Virtual Machine visit the TorQ repository at the AquaQAnalytics GitHub:
[https://github.com/AquaQAnalytics/](https://github.com/AquaQAnalytics/)

Find the TorQ (and TorQ-Finance-Starter-Pack (TorQ-FSP) if it being used) repository and clone it.
Make a directory for your TorQ and git clone the repository.
If you are using TorQ-FSP you will need to git clone it and run the following line:
``` cp -r ../TorQ-Finance-Starter-Pack/* TorQ/```

In the TorQ directory you will need to choose the base port for your processes in the setenv.sh file. Open the setenv.sh file and edit the following line to contain you port number:
```export KDBBASEPORT=6000```

For this to take effect run the following line:
```source setenv.sh```

To start the stack:
```./torq.sh start all```

To get the stack summary:
```./torq.sh summary```

To stop the stack:
```./torq.sh stop all```

To restart the stack:
```./torq.sh restart all```

### Installing qcon to access processes

The Kx repo can be found at:
[https://github.com/KxSystems/kdb](https://github.com/KxSystems/kdb)

To download the required package:
``` alias qcon='rlwrap -r ~/kdb/l32/qcon'```

Make sure qcon is an executable (run the following command in the kdb/l32 directory):
``` chmod 0755 qcon```

In the .bashrc file of the home directory add the following line:
``` alias qcon='QHOME=~/q rlwrap -r ~/kdb/l32/qcon'```

You can now access the processes using qcon:
qcon :(portnumber):(username):(password)

### Sign up for datadog and install the datadog agent

Sign up to datadog at the following website:

[https://www.datadoghq.com](https://www.datadoghq.com/)

Create your login details and select "next".

Supply Datadog with additional information and select "next".

Choose your operating system and to get installation information for installing the datadog agent.
    
For Linux - open a terminal and if curl is not installed use the line - ```sudo apt install curl```

Copy and paste the "easy one-step install" line into the terminal. This will install the datadog agent on Linux. (Also take note of the API key as this will be required later)
    
After several minutes the Datadog agent installation will be complete.

### Setting up DataDog
To choose which processes will be monitored by Datadog the process.csv file should be edited. The last column of the file should contain a "1" for each process to be monitored and a "0" for processes which will not require monitoring.

Open the datadog directory in TorQ and open the createdatadogyaml.sh file and replace the api_key example with your own API key copied when installing the Datadog Agent. Nothing else should be edited in this file.

Close the file and run it:
```bash createdatadogyaml.sh```

Run the createprocessyaml.sh file:
```bash createprocessyaml.sh``` 

To start the agent run:
```sudo service datadog-agent start```
```sudo systemctl start datadog-agent```

To check the status of the agent:
```sudo service datadog-agent status```

You must then add a cronjob to run the checks at specified intervals. An example crontab is shown below where the italics part may need to be edited to correct directories.

```*/5 * * * * echo `date`;. ~/.bashrc; cd _/home/username/torqdog/deploy/_;source setenv.sh; _~/q/l32/q_ ./datadog/datachecks.q```

To add the crontab manual open cron using:
```crontab -e``` 

To add the crontab using command line edit the italics parts of the line to correct directories:
```(crontab -l && echo "*/5 * * * * echo \`date\`;. ~/.bashrc; cd _/home/username/torqdog/deploy/_;source setenv.sh; _~/q/l32/q_ ./datadog/datachecks.q") | crontab -```

### Adding monitors and a dashboard

#### Hardware Monitors
These monitors can be used to check memory, disk space etc.

Select "Monitors" on the menu panel on the homepage of the Datadog account and select "New Monitor". Select "Metric" from the next page.
Use the table below to create metrics for each feature:

| Monitor  | Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
| Data Disk Space| ```system.disk.in_use``` |below, at least once, 5 minutes | 0.8    |Checks that disk usage does not exceed 80% |
| Host Uptime| ```system.uptime```  |below, at least once, 5 minutes|300   |Checks that system uptime does not fall below 300 seconds |
| Swap Available (%)| ```system.swap.pct_free``` |below, at least once, 5 minutes|  0.15  |Alerts users when Swap memory available is below 15% |

Under "Say what's happening" the monitor name can be added and a short description such as those in the table can be added below - as well as @username@server.com for the email address which should be alerted. A tag can be added to group together metrics for dashboard features and "hardware" would be an appropriate tag for these.
 
Under "Notify your team" the email address added to the description should appear, if not add the email address and select "Save".

#### Process Monitors

#### Process check
A process check can be used to check if a process is up or not.

| Process| Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
|discovery1| ```system.processes.number{discovery1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|
|tickerplant1| ```system.processes.number{tickerplant1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|
|rdb1| ```system.processes.number{rdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|
|wdb1| ```system.processes.number{wdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|
|hdb1| ```system.processes.number{hdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|

#### CPU Usage
Processes can be monitored to make sure they do not exceed a certain threshold of CPU usage. The information in the following table can be used to create process CPU usage monitors.

| Process| Metric | Alert Conditions | Threshold| Description |
| :------- | :---- | :----- | :---: |:----| 
|discovery1| ```system.processes.mem.pct{discovery1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for discovery is above 80%|
|tickerplant1| ```system.processes.mem.pct{tickerplant1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for tickerplant is above 80%|
|rdb1| ```system.processes.mem.pct{rdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for RDB is above 80%|
|wdb1| ```system.processes.mem.pct{wdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for WDB is above 80%|
|hdb1| ```system.processes.mem.pct{hdb1}```| above, at least once, 5 minutes | 80 | Alerts users when process memory for HDB is above 80%|
#### 

#### Dashboard
Select "Dashboards" on the menu panel on the homepage of the Datadog account and further select "New Dashboard" and then enter a name for your dashboard and select "New Screenboard".
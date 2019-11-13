# Datadog Monitoring for TorQ
**Datadog** is a cloud based monitoring service which can provide monitoring of servers, database and processes which makes it ideal for track processes in TorQ.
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

Copy and paste the "easy one-step install" line into the terminal. This will install the datadog agent on Linux.
    
After several minutes the Datadog agent installation will be complete.

### Setting up DataDog Checks
To choose which process will be monitored by datadog you
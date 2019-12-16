## Installing a Virtual Machine   
   For this example, VMWare will be used   
   Follow the instructions [here.](https://www.vmware.com/uk/products/workstation-player/workstation-player-evaluation.html)

## Downloading Ubuntu   
   Download Ubuntu [here.](https://ubuntu.com/download/desktop)

## Installing Ubuntu on Virtual Machine   
   Follow the installation instructions for Ubuntu [here.](https://theholmesoffice.com/installing-ubuntu-in-vmware-player-on-windows/)

## Setting up Jupyter Notebooks with Python3 on Ubuntu   
   Follow the instructions for installing Jupyter notebook with Python3 [here.](https://www.digitalocean.com/community/tutorials/how-to-set-up-jupyter-notebook-with-python-3-on-ubuntu-18-04)

## Installing TorQ and TorQ finance Started Pack on Linux terminal
* Create new directory and go into the new directory

   `$ mkdir new_directory`   
   `$ cd new_directory`   
   
* Git clone links for TorQ and TorQ FSP  from github   
 
   `$ git clone https://github.com/AquaQAnalytics/TorQ.git`   
   `$ git clone https://github.com/AquaQAnalytics/TorQ-Finance-Starter-Pack.git`   
   
* Create new folder for your TorQ stack

   `$ mkdir deploy`   
   `$ cd deploy`   

* Within Deploy folder - copy TorQ pack into deploy, then copy everything not already in TorQ from Finance Starter Pack

   `$ cp -r ../TorQ/* ./`   
   `$ cp -r ../TorQ-Finance-Starter-Pack/* ./`   

* Change port number in setenv.sh

   - Edit KDBBASEPORT number with appropriate text editor   
   - In the line `export KDBBASEPORT=1700`, change `1700` to a different number 
   - Save edited setenv.sh file   
   Press the escape key, then type in `:x` to save the edited setenv file   

* **Source the setenv file**

   `$ source setenv.sh`   
   May show:Command 'curl' not found, follow instructions to install curl   

## Install q on Virtual Machine   
   - Download and save appropriate q package from kx downloads from [here.](https://kx.com/connect-with-us/download/)   
   A pop up for opening the appropriate zip file, open the file and extract it's contents into Downloads.  
   - Copy q into home from downloads   
   `$cp - r q /home/$USER`      
   - In home directory, get appropriate library for the download    
   - Check linux version (can do this anywhere within linux terminal)   
   `$uname -m` (this gives options depending on results)   
   I.e for 32-bit download, get the 32-bit library
    `$ sudo apt-get install libc6-i386`   
   For more information on installing kdb+ check out [Installing kdb+.](https://code.kx.com/v2/learn/)
   - Check if kdb+ runs within the home directory (`$cd ~`)   
   `$ q/l32/q`   
     
   -Test that q is working   
   ```q)til 6```  
   ```0 1 2 3 4 5 ```   
   - Set alias for q (rlwrap must be installed for this step)   
      - edit the .bashrc file in your home directory   
      - Add following line to bottom of file: `alias q='QHOME=~/q rlwrap -r ~/q/l32/q'`   
      - Save file and close text editor   
   - In home directory   					
   `$ source .bashrc`   
   May show ```bash:need:not found / bash:alias:to:not found/bash:alias:enable:not found```, but you should be able to type q anywhere in the linux terminal and a q session will open up 

## Install modules for Jupyter Notebook  
   Within the deploy folder, change into the `jupyternb` directory and install all necessary python modules with:   
   `$ bash bashpythoncom.sh`   
      - Install with internet site   
      - Set up system mail name of your choice   

## User Credentials   
   Open the `credentials.csv` and add in your host, username and password   
   Note your host, username and password must be **comma separated**   
i.e host,username,password   
    localhost,admin,admin 

## Setting up routine Jupyter Notebook e-mails   
   To set up the conversion of Jupyter Notebooks to HTML and send them to a specified e-mail(s)   
   - Open the jupyterrun script and edit the e-mail for the Jupyter Notebook-HTML version to be sent to      
   - Edit the e-mail where it says `JUPYTEREMAIL` (line 24) and save the file    
   - Bash the jupyterrun script      
   This will send an e-mail containing HTML version of the notebook checks every 5 mins.   
   for more information on how to set up crontabs, check out: [This link.](https://crontab.guru/)   
   A `no crontab for test1` output may show, in this case type `$ crontab -e` and select an editor. The cronjob should appear when the editor opens. Save and exit the file.

## Running Jupyter Notebooks Manually
To run Jupyter Notebooks manually, you can run   
   `$ jupyter-notebook`   
The notebook will automatically choose a free port number or you can run      
   `$ jupyter-notebook --port xxxx`   
Replace xxxx with a port number of your choice 

## Adding more Jupyter Notebook checks for your processes   
   To add additional checks in the notebook for processes other than tickerplant1, rdb1 and hdb1, copy the appropriate code and change the names of the processes   
   For example:   Adding an additional rdb check   
   - Reveal the hidden code with the button at the top of the notebook   
   - Under `RDB Results` heading, copy the code in the cell and paste to a new cell   
![Change for user Processes](https://i.paste.pics/95c50f06ffb9431ab96876b3c7df5fcf.png)
   - Change `rdb1` in the yellow boxes to your process name and run the cell (SHIFT+ENTER) 

## Troubleshooting
- When installing Ubuntu in VM, there may be an error with the Intel VT/AMD V virtualisation in BIOS
   Follow instructions [here](https://docs.fedoraproject.org/en-US/Fedora/13/html/Virtualization_Guide/sect-Virtualization-Troubleshooting-Enabling_Intel_VT_and_AMD_V_virtualization_hardware_extensions_in_BIOS.html
) to enable this virtualisation 
- When setting an alias for q rlwrap must be downloaded   
   Check if rlwrap is downloaded with:    
   `$rlwrap -v`   
   If rlwrap is installed, rlwrap followed by a version number should be returned 
   If rlwrap is not installed run:   
   `$ sudo apt install rlwrap`
- If port number aren't showing when running . torq.sh summary   
   - install netstat with:   
   `$install netstat`
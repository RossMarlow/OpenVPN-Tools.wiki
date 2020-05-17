# OpenVPN Tools Logs

A log file is created for each SSH server connected. These are stored within a "Logs" folder in the application's directory.

These are also used to populate the list of previous SSH servers in the "Hostname" field.

At the top of the log file (since v1.1.1.5) there will be a line stating the SSH port ("SSH Port=22") originally used to connect to the server. When selecting a previous hostname from the drop down list, the SSH port is autofilled using the one from the text file.

***

Sample Log File: vpn.domainname.co.uk.txt
![](https://github.com/RossMarlow/OpenVPN-Tools/blob/master/Wiki/Logs/vpn.domainname.co.uk.PNG)
Reference: https://openvpn.net/vpn-server-resources/access-server-post-auth-script-host-checking/
***
### Intro
The MAC whitelist functions as a post authentication (username, password, 2FA are correct) python script which checks the connecting device's MAC/UUID against the "whitelisted" ones stored as properties against the user.

***
### The Script
The script provided by OpenVPN using the link above only supports 2 MAC addresses. I've included a modified version of the script in this repository which supports 10 MAC/UUIDs using the below pattern:
 - pvt_hw_addr
 - pvt_hw_addr2
 - ...
 - pvt_hw_addr10

We also add a second property with "_desc" appended as a description of the whitelisted MAC/UUID. For example:
 - "pvt_hw_addr5" = "aa:bb:cc:dd:ee:ff"
 - "pvt_hw_addr5_desc" = "Ross's ZBook LAN"\

NB. Use "pvt_hw_addr1_desc" for "pvt_hw_addr"

***
### How to enable
We have stored the script in a new "plugins" directory: /usr/local/openvpn_as/plugins/macWhitelist.py\
After saving the .py as above, the following three commands will enable it.
 - `cd /usr/local/openvpn_as/scripts;`
 - `./sacli -k auth.module.post_auth_script --value_file=/usr/local/openvpn_as/plugins/macWhitelist.py ConfigPut;`
 - `./sacli start`
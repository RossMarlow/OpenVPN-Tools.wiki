Reference: https://openvpn.net/vpn-server-resources/access-server-post-auth-script-host-checking/

The MAC whitelist functions as a post authentication (username, password, 2FA are correct) python script which checks the connecting device's MAC/UUID against the "whitelisted" ones stored as properties against the user.

The script provided by OpenVPN using the link above only supports 2 MAC addresses. I've included a modified version of the script in this repository which supports 10 MAC/UUIDs using the below pattern:
 - pvt_hw_addr
 - pvt_hw_addr2
 - ...
 - pvt_hw_addr10

We also add a second property with "_desc" appended as a description of the whitelisted MAC/UUID. For example:
 - "pvt_hw_addr5" = "aa:bb:cc:dd:ee:ff"
 - "pvt_hw_addr5_desc" = "Ross's ZBook LAN"\\
(Use "pvt_hw_addr1_desc" for "pvt_hw_addr" or the description will not be next to the MAC in the property list)
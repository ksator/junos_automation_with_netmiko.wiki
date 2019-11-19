# demo 
Let's run the script [validate_bgp_sessions_state.py](https://github.com/ksator/junos_automation_with_netmiko/blob/master/validate_bgp_sessions_state.py). 
It
- uses netmiko to connect to devices and collect show commands in a JSON representation
- it then parse the JSON data collected from the devices   

```
$ python validate_bgp_sessions_state.py
Device 100.123.1.0
session with 192.168.1.1+179 is Established
Device 100.123.1.1
session with 192.168.1.0+65396 is Established

```
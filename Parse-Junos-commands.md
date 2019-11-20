# demo 1

Lets run the script [parse_junos_command.py](https://github.com/ksator/junos_automation_with_netmiko/blob/master/parse_junos_command.py) to collect Junos commands in JSON format and parse the data collected  

```
$ python parse_junos_command.py
the SN of device 100.123.1.0 is: VM5DD38DAF50
```
# demo 2 

Let's run the script [validate_bgp_sessions_state.py](https://github.com/ksator/junos_automation_with_netmiko/blob/master/validate_bgp_sessions_state.py).  

It
- uses netmiko to connect to devices and to collect show commands in a JSON representation
- parses the JSON data collected from the devices to validate BGP sessions state  

```
$ python validate_bgp_sessions_state.py
Device 100.123.1.0
session with 192.168.1.1+179 is Established
Device 100.123.1.1
session with 192.168.1.0+65396 is Established

```
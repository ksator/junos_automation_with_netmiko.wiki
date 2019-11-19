# demo 1

```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
>>> from netmiko import ConnectHandler
>>>
>>> username = 'jcluser'
>>> password = 'Juniper!1'
>>>
>>> vMX1 = {'device_type': 'juniper_junos', 'host': '100.123.1.0', 'username': username, 'password': password}
>>> vMX2 = {'device_type': 'juniper_junos', 'host': '100.123.1.1', 'username': username, 'password': password}
>>> all_vMX = [ vMX1, vMX2]
>>>
>>> conf = 'set system login message "welcome to this netmiko demo"'
>>>
>>> for device in all_vMX:
...   dev = ConnectHandler(**device)
...   output = dev.send_config_set(conf)
...   commit = dev.commit(confirm=False, check=False, comment='commited from netmiko')
...   dev.disconnect()
...

>>>
>>> exit()
```
```
$ ssh jcluser@100.123.1.0
welcome to this netmiko demo
Password:
Last login: Tue Nov 19 16:43:56 2019 from 100.123.35.0
--- JUNOS 17.4R1-S2.2 Kernel 64-bit  JNPR-11.0-20180127.fdc8dfc_buil
jcluser@vMX1> show system commit
0   2019-11-19 16:44:19 UTC by jcluser via cli
    commited from netmiko
jcluser@vMX1> show configuration system login message
message "welcome to this netmiko demo";

jcluser@vMX1> exit

Connection to 100.123.1.0 closed.
```
# demo 2
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from netmiko import ConnectHandler
>>>
>>> username = 'jcluser'
>>> password = 'Juniper!1'
>>>
>>> vMX1 = {'device_type': 'juniper_junos', 'host': '100.123.1.0', 'username': username, 'password': password}
>>> vMX2 = {'device_type': 'juniper_junos', 'host': '100.123.1.1', 'username': username, 'password': password}
>>> all_vMX = [ vMX1, vMX2]
>>>
>>> conf = ['set system syslog host 1.2.3.4 port 516', 'set system syslog host 1.2.3.4 any any', 'set system syslog host 1.2.3.4 match "UI_COMMIT_COMPLETED"']
>>>
>>> for device in all_vMX:
...   dev = ConnectHandler(**device)
...   output = dev.send_config_set(conf)
...   commit = dev.commit(confirm=False, check=False, comment='commited from netmiko')
...   dev.disconnect()
...

>>>
>>> exit()
```
```
$ ssh jcluser@100.123.1.1
welcome to this netmiko demo
Password:
Last login: Tue Nov 19 17:04:16 2019 from 100.123.35.0
--- JUNOS 18.3R1.9 Kernel 64-bit  JNPR-11.0-20180816.8630ec5_buil

jcluser@vMX-addr-1> show configuration | compare rollback 1
[edit system syslog]
+    host 1.2.3.4 {
+        any any;
+        match UI_COMMIT_COMPLETED;
+        port 516;
+    }


jcluser@vMX-addr-1> show system commit
0   2019-11-19 17:04:40 UTC by jcluser via cli
    commited from netmiko

jcluser@vMX-addr-1> exit
```

# demo 3

lets run the script [configure_devices.py](https://github.com/ksator/junos_automation_with_netmiko/blob/master/configure_devices.py). 
- It generates the Junos configuration files from templates and vars
- It load the generated configuration files on devices using Netmiko
- It collects BGP states using Netmiko (JSON format)
- It parses the devices output (JSON format) to validate the state of the BGP sessions  
 
Note: the 2 devices are directly connected from their interface ge-0/0/0.  

```
$ python configure_devices.py
generating and loading configuration
waiting 15 seconds before validating BGP sessions state
Device 100.123.1.0
session with 192.168.1.1+179 is Established
Device 100.123.1.1
session with 192.168.1.0+65396 is Established
```
## About TextFSM  
https://github.com/google/textfsm  

## About NTC TextFSM templates  
https://github.com/networktocode/ntc-templates  

## Netmiko and NTC TextFSM templates integration

### requirements: 
```
$ pip install ntc_templates
```
I ran the above command from the virtual env 
```
$ ls myvenv/lib/python3.6/site-packages/ntc_templates/templates/ | grep juniper
juniper_junos_show_arp_no-resolve.template
juniper_junos_show_chassis_cluster_interfaces.template
juniper_junos_show_chassis_cluster_status.template
juniper_junos_show_chassis_firmware.template
juniper_junos_show_interfaces.template
juniper_junos_show_isis_adjacency.template
juniper_junos_show_ospf_neighbor.template
juniper_junos_show_version.template
juniper_screenos_get_route.template
```
Netmiko looks automatically in `~/ntc-template/templates/index` for the ntc-templates `index` file.  

The ntc-templates `index` file is in the below location because I ran the command `pip install ntc_templates` from the virtual env `myvenv` 
```
$ more myvenv/lib/python3.6/site-packages/ntc_templates/templates/index
```
You can tell Netmiko where to look for the TextFSM template directory by setting the following environment variable:
```
$ export NET_TEXTFSM=myvenv/lib/python3.6/site-packages/ntc_templates/templates/
```
```
$ echo $NET_TEXTFSM
myvenv/lib/python3.6/site-packages/ntc_templates/templates/
```
### commands 
```
$ more myvenv/lib/python3.6/site-packages/ntc_templates/templates/index | grep juniper
juniper_junos_show_chassis_cluster_interfaces.template, .*, juniper_junos, sh[[ow]] ch[[assis]] c[[luster]] i[[nterface]]
juniper_junos_show_chassis_cluster_status.template, .*, juniper_junos, sh[[ow]] ch[[assis]] c[[luster]] s[[tatus]]
juniper_junos_show_chassis_firmware.template, .*, juniper_junos, sh[[ow]] ch[[assis]] fi[[rmware]]
juniper_junos_show_arp_no-resolve.template, .*, juniper_junos, sh[[ow]] a[[rp]] n[[o-resolve]]
juniper_junos_show_isis_adjacency.template, .*, juniper_junos, sh[[ow]] is[[is]] ad[[jacency]]
juniper_junos_show_ospf_neighbor.template, .*, juniper_junos, sh[[ow]] ospf n[[eighbor]]
juniper_junos_show_interfaces.template, .*, juniper_junos, sh[[ow]] inte[[rfaces]]
juniper_junos_show_version.template, .*, juniper_junos, sh[[ow]] ver[[sion]]
juniper_screenos_get_route.template, .*, juniper_screenos, get route
```
so, `sh inte` is a possible abbreviation of `show interfaces`

### demo 1
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
>>> from netmiko import ConnectHandler
>>> from pprint import pprint as pp
>>>
>>> username = 'jcluser'
>>> password = 'Juniper!1'
>>> host = '100.123.1.0'
>>>
>>> junos_device = {'device_type': 'juniper_junos', 'host': host, 'username': username, 'password': password}
>>> dev = ConnectHandler(**junos_device)
>>>
>>> interfaces_with_data_structured = dev.send_command("sh inte ge-0/0/0", use_textfsm=True)
>>>
>>> type(interfaces_with_data_structured)
<class 'list'>
>>>
>>> interfaces_with_data_structured
[{'interface': 'ge-0/0/0', 'link_status': 'Up', 'admin_state': 'Enabled', 'hardware_type': 'Ethernet', 'mtu': '1514'}]
>>> interfaces_with_data_structured[0]['link_status']
'Up'
>>> exit()

```
### demo 2 

lets run this script [netmiko_and_ntc_textfsm_templates.py](https://github.com/ksator/junos_automation_with_netmiko/blob/master/netmiko_and_ntc_textfsm_templates.py)

```
$ python netmiko_and_ntc_textfsm_templates.py
warning: interface ge-0/0/2 admin state is Enabled but op state is Down
warning: interface ge-0/0/3 admin state is Enabled but op state is Down
warning: interface ge-0/0/4 admin state is Enabled but op state is Down
warning: interface ge-0/0/5 admin state is Enabled but op state is Down
warning: interface ge-0/0/6 admin state is Enabled but op state is Down
warning: interface ge-0/0/7 admin state is Enabled but op state is Down
```
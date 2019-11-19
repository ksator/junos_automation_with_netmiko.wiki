## About TextFSM  
https://github.com/google/textfsm  

## About NTC TextFSM templates  
https://github.com/networktocode/ntc-templates  

## Netmiko and NTC TextFSM templates

### requirements: 
```
$ pip install ntc_templates
```
I ran the above command from the virtual env: 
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


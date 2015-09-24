ENV 128

* Hybrid Cloud Node 
+external_api      vlan 1000   162.3.128.0/24 
+tunnel_bearing    vlan 1210   172.28.48.0/20  172.28.48.2-240
+internal_api      vlan 1211(install vlan)
+external_om       vlan 1212
+Reverse proxy IP  162.3.128.50
+Froward proxy IP  162.3.128.51
+NTP main IP       162.3.128.52
+NTP sub IP        162.3.128.53
+NTP Server IP     162.3.110.1
+Default Gateway   162.3.110.1

* Cascaded Node
external_api      vlan 1000   162.3.128.0/24 
tunnel_bearing    vlan 1210   172.28.48.0/20  172.28.49.2-240
internal_api      vlan 1213(install vlan)
external_om       vlan 1214
Reverse proxy IP  162.3.128.60
Froward proxy IP  162.3.128.61
NTP main IP       162.3.128.62
NTP sub IP        162.3.128.63
NTP Server IP     162.3.110.1
Default Gateway   162.3.110.1



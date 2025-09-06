# 建 VLAN + 指定 Port
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name SALES
Switch(config-vlan)# exit

Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

# 設 Trunk
Switch(config)# interface fa0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20

# 驗證
Switch# show vlan brief
Switch# show interfaces trunk
Switch# show spanning-tree

Router on a Stick (Inter-VLAN Routing)
# 1. VLAN + Trunk + STP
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

# 2. Router on a Stick (Inter-VLAN Routing)
Router> enable
Router# configure terminal

Router(config)# interface g0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# no shutdown

Router(config)# interface g0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# no shutdown

# 驗證
Router# show ip interface brief
Router# ping 192.168.10.2

# 3. Static Route + OSPF
# Static Route
Router(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.1

# OSPF 單區域
Router(config)# router ospf 1
Router(config-router)# router-id 1.1.1.1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0

# 驗證
Router# show ip route
Router# show ip ospf neighbor

# 4. ACL
# Standard ACL
Router(config)# access-list 1 permit 192.168.10.0 0.0.0.255
Router(config)# interface g0/0
Router(config-if)# ip access-group 1 in

# Extended ACL
Router(config)# access-list 100 permit tcp 192.168.10.0 0.0.0.255 any eq 80
Router(config)# interface g0/0
Router(config-if)# ip access-group 100 in

# 驗證
Router# show access-lists
Router# ping 8.8.8.8

# 5. NAT
# PAT (最常考)
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255
Router(config)# ip nat inside source list 1 interface g0/0 overload

Router(config)# interface g0/0
Router(config-if)# ip nat inside
Router(config)# interface s0/0
Router(config-if)# ip nat outside

# 驗證
Router# show ip nat translations
Router# ping 8.8.8.8

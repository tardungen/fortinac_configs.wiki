**###SNMP ENFORCEMENT##** - Use if you intend to use SNMP for signaling (SNMP READ / WRITE)
conf t
username fnac privilege 15 secret ********
ip access-list standard FORTINAC-SNMP
permit <IP>
!permit <IP> (If secondary nac server)
snmp-server user fortinac-rw fortinac-group v3 auth sha ******** priv aes 128 ******** access FORTINAC-SNMP
snmp-server group fortinac-group v3 priv read fortinac-snmp-rw write fortinac-snmp-rw notify fortinac-snmp-rw access FORTINAC-SNMP
snmp-server group fortinac-group v3 priv context vlan- match prefix read fortinac-snmp-rw write fortinac-snmp-rw access FORTINAC-SNMP
snmp-server view fortinac-snmp-rw iso included
snmp-server view fortinac-snmp-rw system included
snmp-server view fortinac-snmp-rw interfaces included
snmp-server enable traps snmp coldstart warmstart
snmp-server enable traps mac-notification change move threshold
snmp-server host <IP> traps version 3 priv fortinac-rw mac-notification
!snmp-server host <IP> (Secondary nac server) traps version 3 priv fortinac-rw mac-notification
mac address-table notification change
mac address-table notification mac-move
mac address-table notification threshold
snmp-server enable traps snmp coldstart warmstart
snmp-server enable traps mac-notification change move threshold
do wr mem



**# ##SNMP AS DISCOVERY ONLY##** - Use if you are using RADIUS for signaling.
conf t
username fnac privilege 15 secret ********
ip access-list standard FORTINAC-SNMP
permit <IP>
!permit <IP>(If secondary NAC server)
snmp-server user fortinac-ro fortinac-group v3 auth sha ******** priv aes 128 ******** access FORTINAC-SNMP
snmp-server group fortinac-group v3 priv read fortinac-snmp-ro notify fortinac-snmp-ro access FORTINAC-SNMP
snmp-server group fortinac-group v3 priv context vlan- match prefix read fortinac-snmp-ro access FORTINAC-SNMP
snmp-server view fortinac-snmp-ro iso included
snmp-server view fortinac-snmp-ro system included
snmp-server view fortinac-snmp-ro interfaces included
snmp-server enable traps snmp coldstart warmstart
snmp-server enable traps mac-notification change move threshold
snmp-server host <IP> traps version 3 priv fortinac-ro mac-notification
!snmp-server host <IP>(If secondary NAC server) traps version 3 priv fortinac-ro mac-notification
mac address-table notification change
mac address-table notification mac-move
mac address-table notification threshold
snmp-server enable traps snmp coldstart warmstart
snmp-server enable traps mac-notification change move threshold
do wr mem

## NOTES ##
!Remember to disable linkup linkdown traps if you are using SNMP signaling
no snmp-server enable traps linkup linkdown - global
	no snmp trap link-status - pr. port
**IF L3 SWITCH:**
snmp-server source-interface traps <vlan>
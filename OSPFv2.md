
# Single-Area OSPFv2
 
## Prerequisiti:
>Per procedere bisogna configurare i router presenti nella rete secondo le seguenti istruzioni:
&nbsp;

<details>
<summary>Disabilita la ricerca DNS:</summary>
<br>

```
    R1>enable
    R1#configure terminal 
    R1(config)#no ip domain-lookup
```
</details>
&nbsp;


<details>
<summary>Assegna {password} come password per la modalità privileged EXEC:</summary>
<br>

```
    R1(config)#enable password {password}
```
</details>
&nbsp;

<details>
<summary>Assegna {password} come password per la console:</summary>
<br>

```
    R1(config)#line console 0
    R1(config-line)#password {password}
    R1(config-line)#login
```
```Inoltre includi già che ci sei la registrazione sincrona:```
```
    R1(config-line)#logging synchronous
```

&nbsp;
...e per la vty:
```
    R1(config)#line vty 0 4
    R1(config-line)#password {password}
    R1(config-line)#login
```
</details>
&nbsp;

<details>
<summary>Assegna un messaggio al banner MOTD per avvertire eventuali utenti:</summary>
<br>

```
    R1(config)#banner motd # {message} #    
```
</details>
&nbsp;

<details>
<summary>Assegna ad ogni porta i propri indirizzi IP e setta il clock rate delle porte seriali DCE a {12800}</summary>
<br>

```
    R1(config)#interface fa0/0
    R1(config-if)#ip address {IP_ADDRESS} {MASK}
    R1(config-if)#no shut
    R1(config-if)#exit
```
```
    R1(config)#interface g0/0
    R1(config-if)#ip address {IP_ADDRESS} {MASK}
    R1(config-if)#no shut
    R1(config-if)#exit
```
```
    R1(config)#int s0/0/0
    R1(config-if)#ip address {IP_ADDRESS} {MASK}
    R1(config-if)#no shut
    R1(config-if)#clock rate 64000
    R1(config-if)#exit
```
>Ricorda: &nbsp; fa0/0 per FastEthernet &nbsp; | &nbsp; g0/0 per GigabitEthernet &nbsp; | &nbsp; S0/0/0 per Seriale
</details>
&nbsp;

<details>
<summary>Infine salva la configurazione corrente e copiala sulla configurazione di partenza</summary>
<br>

```
    R1#copy startup-config running-config
```
</details>

&nbsp;

# Procedimento:


<details>
<summary>Configura l'OSPF su tutti i router</summary>
<br>

```
    R1(config)#router ospf 1
    R1(config-router)#network {IP_ADDRESS} {REVERSE_MASK} area 0
```
>Ricorda: devi configurare tutte le reti connesse ad ogni router
</details>
&nbsp;

<details>
<summary>Opzionali</summary>
<br>

---
<details>
<summary>Verifica le reti OSPF vicine</summary>
<br>

```Esegui i comandi per tutti i router``` 
```
R1#show ip ospf neighbor 

    Neighbor ID     Pri   State           Dead Time   Address         Interface
    192.168.23.1      0   FULL/  -        00:00:33    192.168.12.2    Serial0/0/0
    192.168.23.2      0   FULL/  -        00:00:32    192.168.13.2    Serial0/1/0
```
```
R1#show ip route

    Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
        D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
        N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
        E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
        i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
        * - candidate default, U - per-user static route, o - ODR
        P - periodic downloaded static route


    Gateway of last resort is not set

    C    192.168.1.0/24 is directly connected, FastEthernet0/0
    O    192.168.2.0/24 [110/65] via 192.168.12.2, 00:10:13, Serial0/0/0
    O    192.168.3.0/24 [110/65] via 192.168.13.2, 00:09:22, Serial0/1/0
        192.168.12.0/30 is subnetted, 1 subnets
    C       192.168.12.0 is directly connected, Serial0/0/0
        192.168.13.0/30 is subnetted, 1 subnets
    C       192.168.13.0 is directly connected, Serial0/1/0
        192.168.23.0/30 is subnetted, 1 subnets
    O       192.168.23.0 [110/128] via 192.168.12.2, 00:09:22, Serial0/0/0
                        [110/128] via 192.168.13.2, 00:09:22, Serial0/1/0
```
</details>
&nbsp;

<details>
<summary>Verifica le impostazioni dei protocolli OSPF</summary>
<br>

```
R1#show ip protocols 

    Routing Protocol is "ospf 1"
    Outgoing update filter list for all interfaces is not set 
    Incoming update filter list for all interfaces is not set 
    Router ID 192.168.13.1
    Number of areas in this router is 1. 1 normal 0 stub 0 nssa
    Maximum path: 4
    Routing for Networks:
        192.168.1.0 0.0.0.255 area 0
        192.168.12.0 0.0.0.3 area 0
        192.168.13.0 0.0.0.3 area 0
    Routing Information Sources:  
        Gateway         Distance      Last Update 
        192.168.13.1         110      00:29:45
        192.168.23.1         110      00:29:51
        192.168.23.2         110      00:29:47
    Distance: (default is 110)
```
</details>
&nbsp;


<details>
<summary>Verifica le informazioni sui processi OSPF</summary>
<br>

```
R1#show ip ospf

    Routing Process "ospf 1" with ID 192.168.13.1
    Supports only single TOS(TOS0) routes
    Supports opaque LSA
    SPF schedule delay 5 secs, Hold time between two SPFs 10 secs
    Minimum LSA interval 5 secs. Minimum LSA arrival 1 secs
    Number of external LSA 0. Checksum Sum 0x000000
    Number of opaque AS LSA 0. Checksum Sum 0x000000
    Number of DCbitless external and opaque AS LSA 0
    Number of DoNotAge external and opaque AS LSA 0
    Number of areas in this router is 1. 1 normal 0 stub 0 nssa
    External flood list length 0
        Area BACKBONE(0)
            Number of interfaces in this area is 3
            Area has no authentication
            SPF algorithm executed 7 times
            Area ranges are
            Number of LSA 3. Checksum Sum 0x00b9a0
            Number of opaque link LSA 0. Checksum Sum 0x000000
            Number of DCbitless LSA 0
            Number of indication LSA 0
            Number of DoNotAge LSA 0
            Flood list length 0
```
</details>
&nbsp;

<details>
<summary>Verifica le impostazioni delle interfaccie OSPF</summary>
<br>

```Aggiungi brief alla fine del comando per un output più compatto```
```
R1# show ip ospf interface brief

    Interface	PID	Area	IP Address/Mask	 Cost	 State	Nbrs	F/C
    Se0/1/0		1 	0 	  192.168.13.1/30  64 	 P2P 	  1/1
    Se0/0/0		1 	0 	  192.168.12.1/30  64 	 P2P 	  1/1
    fa0/0 		1 	0 	  192.168.1.1/24 	 1 	   DR 	  0/0
```
</details>
&nbsp;

<details>
<summary>Verifica la connessione end-to-end</summary>
<br>

```
PC1>ping 192.168.2.3

    Pinging 192.168.2.3 with 32 bytes of data:

    Reply from 192.168.2.3: bytes=32 time=1ms TTL=126
    Reply from 192.168.2.3: bytes=32 time=1ms TTL=126
    Reply from 192.168.2.3: bytes=32 time=1ms TTL=126
    Reply from 192.168.2.3: bytes=32 time=24ms TTL=126

    Ping statistics for 192.168.2.3:
        Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
    Approximate round trip times in milli-seconds:
        Minimum = 1ms, Maximum = 24ms, Average = 6ms

    PC-A>ping 192.168.3.3

    Pinging 192.168.3.3 with 32 bytes of data:

    Reply from 192.168.3.3: bytes=32 time=2ms TTL=126
    Reply from 192.168.3.3: bytes=32 time=1ms TTL=126
    Reply from 192.168.3.3: bytes=32 time=1ms TTL=126
    Reply from 192.168.3.3: bytes=32 time=1ms TTL=126

    Ping statistics for 192.168.3.3:
        Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
    Approximate round trip times in milli-seconds:
        Minimum = 1ms, Maximum = 2ms, Average = 1ms
```
</details>

---

</details>
&nbsp;

<details>
<summary>Cambia gli ID dei router utilizzando gli inirizzi di loopback</summary>
<br>

```Esegui i comandi per tutti i router cambiando gli indirizzi di loopback``` 
```
    R1(config)#int loopback 0
    R1(config-if)#ip address 1.1.1.1 255.255.255.255
    R1(config-if)#end

    R1#reload
        Proceed with reload? [confirm]
```
```
R1#show ip protocols 

    Routing Protocol is "ospf 1"
    Outgoing update filter list for all interfaces is not set 
    Incoming update filter list for all interfaces is not set 
    Router ID 1.1.1.1
    Number of areas in this router is 1. 1 normal 0 stub 0 nssa
    Maximum path: 4
    Routing for Networks:
        192.168.1.0 0.0.0.255 area 0
        192.168.12.0 0.0.0.3 area 0
        192.168.13.0 0.0.0.3 area 0
    Routing Information Sources:  
        Gateway         Distance      Last Update 
        1.1.1.1              110      00:01:41
        2.2.2.2              110      00:01:41
        3.3.3.3              110      00:01:41
        192.168.23.2         110      00:03:11
    Distance: (default is 110)
```
</details>
&nbsp;

<details>
<summary>Cambia gli ID dei router utilizzando il comando *router-id*</summary>
<br>

```
    R1(config-router)#router-id 11.11.11.11
    R1(config-router)#Reload or use "clear ip ospf process" command, for this to take effect


    R1(config-router)#^Z
    R1#clear ip ospf process
        Reset ALL OSPF processes? [no]: 
```
```
R1#show ip protocols 

    Routing Protocol is "ospf 1"
    Outgoing update filter list for all interfaces is not set 
    Incoming update filter list for all interfaces is not set 
    Router ID 11.11.11.11
    Number of areas in this router is 1. 1 normal 0 stub 0 nssa
    Maximum path: 4
    Routing for Networks:
        192.168.1.0 0.0.0.255 area 0
        192.168.12.0 0.0.0.3 area 0
        192.168.13.0 0.0.0.3 area 0
    Routing Information Sources:  
        Gateway         Distance      Last Update 
        1.1.1.1              110      00:22:46
        2.2.2.2              110      00:02:35
        3.3.3.3              110      00:02:35
        11.11.11.11          110      00:02:37
        192.168.23.2         110      00:24:16
    Distance: (default is 110)
```
```
R1#show ip ospf neighbor

    Neighbor ID     Pri   State           Dead Time   Address         Interface
    2.2.2.2           0   FULL/  -        00:00:34    192.168.12.2    Serial0/0/0
    3.3.3.3           0   FULL/  -        00:00:33    192.168.13.2    Serial0/1/0
```
</details>
&nbsp;

<details>
<summary>Configura le interfaccie passive OSPF</summary>
<br>

```
R1#show ip ospf interface fastEthernet 0/0

    FastEthernet0/0 is up, line protocol is up
    Internet address is 192.168.1.1/24, Area 0
    Process ID 1, Router ID 11.11.11.11, Network Type BROADCAST, Cost: 1
    Transmit Delay is 1 sec, State DR, Priority 1
    Designated Router (ID) 11.11.11.11, Interface address 192.168.1.1
    No backup designated router on this network
    Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
        Hello due in 00:00:04
    Index 1/1, flood queue length 0
    Next 0x0(0)/0x0(0)
    Last flood scan length is 1, maximum is 1
    Last flood scan time is 0 msec, maximum is 0 msec
    Neighbor Count is 0, Adjacent neighbor count is 0
    Suppress hello for 0 neighbor(s)
```
```
    R1(config)#router ospf 1
    R1(config-router)#passive-interface fa0/0
```
```
R1#show ip ospf interface fastEthernet 0/0

    FastEthernet0/0 is up, line protocol is up
    Internet address is 192.168.1.1/24, Area 0
    Process ID 1, Router ID 11.11.11.11, Network Type BROADCAST, Cost: 1
    Transmit Delay is 1 sec, State WAITING, Priority 1
    No designated router on this network
    No backup designated router on this network
    Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
        No Hellos (Passive interface)
    Index 1/1, flood queue length 0
    Next 0x0(0)/0x0(0)
    Last flood scan length is 1, maximum is 1
    Last flood scan time is 0 msec, maximum is 0 msec
    Neighbor Count is 0, Adjacent neighbor count is 0
    Suppress hello for 0 neighbor(s)
```
```
R2#show ip route 

    Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
        D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
        N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
        E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
        i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
        * - candidate default, U - per-user static route, o - ODR
        P - periodic downloaded static route

    Gateway of last resort is not set

        2.0.0.0/32 is subnetted, 1 subnets
    C       2.2.2.2 is directly connected, Loopback0
    O    192.168.1.0/24 [110/65] via 192.168.12.1, 00:39:39, Serial0/0/0
    C    192.168.2.0/24 is directly connected, FastEthernet0/0
    O    192.168.3.0/24 [110/65] via 192.168.23.2, 00:59:54, Serial0/1/0
        192.168.12.0/30 is subnetted, 1 subnets
    C       192.168.12.0 is directly connected, Serial0/0/0
        192.168.13.0/30 is subnetted, 1 subnets
    O       192.168.13.0 [110/128] via 192.168.12.1, 00:39:39, Serial0/0/0
                        [110/128] via 192.168.23.2, 00:39:39, Serial0/1/0
        192.168.23.0/30 is subnetted, 1 subnets
    C       192.168.23.0 is directly connected, Serial0/1/0
```
```
R3#show ip route 

    Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
        D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
        N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
        E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
        i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
        * - candidate default, U - per-user static route, o - ODR
        P - periodic downloaded static route

    Gateway of last resort is not set

        3.0.0.0/32 is subnetted, 1 subnets
    C       3.3.3.3 is directly connected, Loopback0
    O    192.168.1.0/24 [110/65] via 192.168.13.1, 00:41:10, Serial0/0/0
    O    192.168.2.0/24 [110/65] via 192.168.23.1, 00:41:10, Serial0/1/0
    C    192.168.3.0/24 is directly connected, FastEthernet0/0
        192.168.12.0/30 is subnetted, 1 subnets
    O       192.168.12.0 [110/128] via 192.168.13.1, 00:41:10, Serial0/0/0
                        [110/128] via 192.168.23.1, 00:41:10, Serial0/1/0
        192.168.13.0/30 is subnetted, 1 subnets
    C       192.168.13.0 is directly connected, Serial0/0/0
        192.168.23.0/30 is subnetted, 1 subnets
    C       192.168.23.0 is directly connected, Serial0/1/0
```
</details>
&nbsp;

<details>
<summary>Cambia le metriche le interfaccie passive OSPF</summary>
<br>

```
R1#show ip route 

    Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
        D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
        N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
        E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
        i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
        * - candidate default, U - per-user static route, o - ODR
        P - periodic downloaded static route

    Gateway of last resort is not set

        1.0.0.0/32 is subnetted, 1 subnets
    C       1.1.1.1 is directly connected, Loopback0
    C    192.168.1.0/24 is directly connected, FastEthernet0/0
    O    192.168.2.0/24 [110/65] via 192.168.12.2, 00:41:22, Serial0/0/0
==> O    192.168.3.0/24 [110/65] via 192.168.13.2, 00:41:22, Serial0/1/0
        192.168.12.0/30 is subnetted, 1 subnets
    C       192.168.12.0 is directly connected, Serial0/0/0
        192.168.13.0/30 is subnetted, 1 subnets
    C       192.168.13.0 is directly connected, Serial0/1/0
        192.168.23.0/30 is subnetted, 1 subnets
    O       192.168.23.0 [110/128] via 192.168.12.2, 00:41:22, Serial0/0/0
                        [110/128] via 192.168.13.2, 00:41:22, Serial0/1/0
```
```Il costo totale alla rete 192.168.3.0/24 da R1 è 65.```
```
R3>show ip ospf interface 

    [...]
    Internet address is 192.168.3.1/24, Area 0
    Process ID 1, Router ID 3.3.3.3, Network Type BROADCAST, Cost: 1
    [...]  
```
```
R2#show ip ospf interface s0/1/0

    [...]
    Internet address is 192.168.23.1/30, Area 0
    Process ID 1, Router ID 2.2.2.2, Network Type POINT-TO-POINT, Cost: 64

    [...]  
```
```La somma dei costi delle 2 interfaccie è il costo totale per l'instradamento alla rete 192.168.3.0/24 su R3 (1 + 64 = 65), come si può vedere dall'output dal comando "show ip route".```
```
    R1(config)#router ospf 1
    R1(config-router)#auto-cost reference-bandwidth 10000
    % OSPF: Reference bandwidth is changed.
            Please ensure reference bandwidth is consistent across all routers.
```
</details>
&nbsp;

<details>
<summary>Cambia la lunghezza di banda per le interfaccie</summary>
<br>

```
R1#show ip route 

    [ ... ]
    O       192.168.23.0 [110/12952] via 192.168.13.2, 01:02:03, Serial0/1/0
                        [110/12952] via 192.168.12.2, 01:02:03, Serial0/0/0
```
    R1(config)#interface s0/0/0
    R1(config-if)#bandwidth ?
        <1-10000000>  Bandwidth in kilobits
    R1(config-if)#bandwidth 64
```
R1#show ip route 

    [ ... ]
        192.168.23.0/30 is subnetted, 1 subnets
    O       192.168.23.0 [110/128] via 192.168.13.2, 00:03:05, Serial0/1/0
```
</details>
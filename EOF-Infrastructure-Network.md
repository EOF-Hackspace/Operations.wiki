I have set up an internal network for EOF Infrastructure devices.  Due to hardware limitations the setup is a bit convoluted.

```
+---------------------------+
|                           |
|  Makespace Oxford Public  |
|                           |
|   Gateway: 192.168.178.1  |
|                           |
+-------------+-------------+
              | Wireless connection
+-------------v-------------+
|                           |
|        EOF Bridge         |
|     TP-Link TL-MR3020     |  Bridges "Makespace Oxford Public" Wi-Fi network to own Wired network.
|                           |
|   Gateway: 192.168.2.254  |
|                           |
+-------------+-------------+
              | Wired connection
+-------------v-------------+
|                           |  
| EOF Infrastructure (5GHz) |  This is the infrastructure network.  Connect your infrastructure devices to this.
|  TP-Link AC750 Archer C2  |  
|                           |  Exposes a 5GHz Wi-Fi network (ask Yves for passphrase).
|   Gateway: 192.168.3.254  |  Also has a few wired Ethernet ports.
|                           |
+---------------------------+
```
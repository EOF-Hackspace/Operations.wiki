I have set up an internal network for EOF Infrastructure devices.  Due to hardware limitations the setup is a bit convoluted.

```
+---------------------------+
|                           |
|  Makespace Oxford Public  |
|                           |
|   Gateway: 192.168.178.1  |
|                           |
+-------------+-------------+
              |
+-------------v-------------+
|                           |
|        EOF Bridge         |
|     TP-Link TL-MR3020     |
|                           |
|   Gateway: 192.168.2.254  |
|                           |
+-------------+-------------+
              |
+-------------v-------------+
|                           |
| EOF Infrastructure (5GHz) |  <== Connect your wireless infrastructure devices to this AP (ask me for passphrase).
|  TP-Link AC750 Archer C2  |
|                           |  <== Also has Ethernet ports for wired infrastructure devices.
|   Gateway: 192.168.3.254  |
|                           |
+---------------------------+
```
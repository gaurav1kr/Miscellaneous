# Enable Ping (ICMPv4) on Windows VMs

## PowerShell command
Run **PowerShell as Administrator** on the **destination VM** (the VM you want to ping):

```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4 Ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

## Parameter explanation

| Part | Meaning |
|---|---|
| `New-NetFirewallRule` | Creates a new Windows Defender Firewall rule. |
| `-DisplayName "Allow ICMPv4 Ping"` | Gives the rule a recognizable name. |
| `-Protocol ICMPv4` | Applies the rule to IPv4 Internet Control Message Protocol traffic, used by `ping`. |
| `-IcmpType 8` | Matches **ICMP Echo Request** messages (the incoming ping requests). |
| `-Direction Inbound` | Applies the rule to traffic arriving at this VM. |
| `-Action Allow` | Allows matching traffic through the Windows firewall. |

## Verify
From the **other VM**, run:

```cmd
ping <destination-VM-IP>
```

Example for the Arcserve RHA lab:

```cmd
ping 10.55.13.82
ping 10.55.13.84
```

For ping to work in **both directions**, ensure an inbound ICMPv4 Echo Request allow rule exists on **both** Windows VMs.

> **Note:** SSH is not required for ping. Both VMs must also have working network connectivity (appropriate IP/subnet, ESXi port group/VLAN, and connected virtual NIC). This rule allows inbound ICMP Echo Requests; it does not open all firewall traffic.

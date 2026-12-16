# 5.3.1.2 – Skills Integration Challenge

> **Security note:** Credentials shown in this lab (e.g. `cisco`, `class`, `ccna`) are default values from the Cisco Networking Academy activity, used only inside Packet Tracer. They are not real passwords.

**Lab ID:** 5.3.1.2\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Security\
**Tool:** Cisco Packet Tracer\
**Status:** Partially documented – the port security and unused-port commands, an SSH login test, and the activity results were not captured

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

This challenge is performed on a single switch, S1, connected to PC1 and PC2.

The screenshots show S1 being given its basic settings (hostname, encrypted passwords, banner, console login, VLAN 1 address), SSH being configured for remote management, and the resulting state: SSH version 2 enabled, port security on Fa0/1 and Fa0/2, and the unused FastEthernet ports administratively down.

## 2. Objectives

The activity instructions are not stored in this repository, so the objectives are not recorded here (**Not verified**).

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.png`](screenshot/01-network-topology.png)

```text
S1 ──── PC1
S1 ──── PC2
```

- The topology view shows no interface labels. Fa0/1 and Fa0/2 are the only FastEthernet ports that are `up/up` on S1 ([04](screenshot/04-s1-show-ip-interface-brief.png)), so PC1 and PC2 are connected to them (**Inferred**). Which PC is on which port is **Not verified**.
- Both links show an orange indicator on the switch side and a green indicator on the PC side (**Verified**).

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Evidence |
|---|---|---|---|---|
| S1 | VLAN 1 | 10.10.10.2 | 255.255.255.0 | **Verified** [02](screenshot/02-s1-basic-settings-and-vlan1-ip.png), [04](screenshot/04-s1-show-ip-interface-brief.png) |
| PC1 | – | – | – | **Not verified**: the PC IP settings were not captured |
| PC2 | – | – | – | **Not verified** |

## 5. Implementation Steps

### Step 1 – Basic settings and management address (**Verified**, [02](screenshot/02-s1-basic-settings-and-vlan1-ip.png))

```cisco
Switch>enable
Switch#configure terminal
Switch(config)#hostname S1
S1(config)#service password-encryption
S1(config)#enable secret class
S1(config)#banner motd #Warning, unauthorized access is prohibited#
S1(config)#line console 0
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#exit
S1(config)#interface vlan 1
S1(config-if)#ip address 10.10.10.2 255.255.255.0
S1(config-if)#no shutdown
S1(config-if)#exit
```

### Step 2 – Configure SSH (**Verified**, [03](screenshot/03-s1-ssh-configuration.png))

```cisco
S1(config)#ip domain-name cisco.com
S1(config)#username admin secret ccna
S1(config)#crypto key generate rsa
The name for the keys will be: S1.cisco.com
How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
S1(config)#ip ssh version 2
*Mar 1 0:0:45.548: %SSH-5-ENABLED: SSH 1.99 has been enabled
S1(config)#line vty 0 15
S1(config-line)#login local
S1(config-line)#transport input ssh
S1(config-line)#exit
```

The log message reports `SSH 1.99` immediately after `ip ssh version 2` was entered.

### Step 3 – Port security on Fa0/1 and Fa0/2 (**Verified** in `show running-config`, [06](screenshot/06-s1-running-config.png))

The configuration commands were not captured as they were typed. The resulting running configuration is:

```text
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
```

### Step 4 – Shut down unused ports (**Verified** in part, [04](screenshot/04-s1-show-ip-interface-brief.png))

The commands were not captured. `show ip interface brief` shows Fa0/3 to Fa0/24 as `administratively down`. GigabitEthernet0/1 and 0/2 are `down` but not `administratively down`, so they were not shut down (**Inferred**).

### Step 5 – SSH configuration repeated (**Verified**, [07](screenshot/07-s1-ssh-reconfiguration-and-verification.png))

The SSH commands were entered a second time; the RSA keys were replaced:

```cisco
S1#configure terminal
S1(config)#username admin secret ccna
S1(config)#ip domain-name cisco.com
S1(config)#crypto key generate rsa
% You already have RSA keys defined named S1.cisco.com .
% Do you really want to replace them? [yes/no]: yes
How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
S1(config)#ip ssh version 2
*Mar 1 0:12:47.809: %SSH-5-ENABLED: SSH 2 has been enabled
S1(config)#line vty 0 15
S1(config-line)#login local
S1(config-line)#transport input ssh
S1(config-line)#exit
S1(config)#end
```

The same screenshot shows a mistyped command (`how ip ssh`, rejected with `% Invalid input detected`) followed by the correct `show ip ssh`.

## 6. Verification and Testing

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | `show ip interface brief` | Fa0/1, Fa0/2 `up/up`; Fa0/3–Fa0/24 `administratively down`; Gi0/1, Gi0/2 `down`; Vlan1 `10.10.10.2 up/up` | **Verified** [04](screenshot/04-s1-show-ip-interface-brief.png), [05](screenshot/05-s1-interface-ssh-port-security-status.png) |
| 2 | `show ip ssh` | `SSH Enabled - version 2.0`; authentication timeout 120 secs; retries 3 | **Verified** [05](screenshot/05-s1-interface-ssh-port-security-status.png), [07](screenshot/07-s1-ssh-reconfiguration-and-verification.png) |
| 3 | `show port-security` | Fa0/1 and Fa0/2: MaxSecureAddr 2, CurrentAddr 0, SecurityViolation 0, action Shutdown | **Verified** [05](screenshot/05-s1-interface-ssh-port-security-status.png) |
| 4 | `show running-config` | `service password-encryption`, `enable secret 5 <redacted>`, `ip ssh version 2`, `ip domain-name cisco.com`, `username admin secret 5 <redacted>`, port security on Fa0/1 and Fa0/2 | **Verified** [06](screenshot/06-s1-running-config.png), [07](screenshot/07-s1-ssh-reconfiguration-and-verification.png) |
| 5 | SSH login from PC1 or PC2 | – | **Not verified** |
| 6 | Ping between devices | – | **Not verified** |
| 7 | Packet Tracer activity results | – | **Not verified** |

- **Test 3:** `CurrentAddr 0` means no MAC address had been learned on either port when the command was run. The sticky addresses therefore do not yet appear in the running configuration (**Inferred**).
- **Test 3:** the violation action `Shutdown` is the default; no `switchport port-security violation` command appears in the running configuration (**Verified**).
- `show running-config` reports `Current configuration : 1860 bytes` in [06](screenshot/06-s1-running-config.png) and `1880 bytes` in [07](screenshot/07-s1-ssh-reconfiguration-and-verification.png), after the SSH commands were repeated (**Verified**). The cause of the difference is not shown.

## 7. Screenshots / Evidence

### Topology and Configuration

![Network topology](screenshot/01-network-topology.png)

*01 – Topology: S1 connected to PC1 and PC2.*

![S1 basic settings and VLAN 1 address](screenshot/02-s1-basic-settings-and-vlan1-ip.png)

*02 – Hostname, `service password-encryption`, `enable secret`, MOTD banner, console password and login, VLAN 1 address `10.10.10.2/24`.*

![S1 SSH configuration](screenshot/03-s1-ssh-configuration.png)

*03 – Domain name, local user, 1024-bit RSA keys, `ip ssh version 2`, VTY 0–15 with `login local` and `transport input ssh`.*

### Verification

![S1 show ip interface brief](screenshot/04-s1-show-ip-interface-brief.png)

*04 – `show ip interface brief`: Fa0/1–Fa0/2 up, Fa0/3–Fa0/24 administratively down, Vlan1 10.10.10.2 up.*

![S1 interface, SSH and port security status](screenshot/05-s1-interface-ssh-port-security-status.png)

*05 – `show ip interface brief` (same output as 04), `show ip ssh` (version 2.0), and `show port-security` (Fa0/1, Fa0/2: maximum 2, action Shutdown).*

![S1 running configuration](screenshot/06-s1-running-config.png)

*06 – `show running-config`: password encryption, SSH settings, local user, and port security on Fa0/1 and Fa0/2. Password hashes are visible in the image; they are redacted in this document.*

![S1 SSH reconfiguration and verification](screenshot/07-s1-ssh-reconfiguration-and-verification.png)

*07 – SSH commands repeated with RSA keys replaced (`SSH 2 has been enabled`), `show running-config`, and `show ip ssh` (version 2.0).*

The order follows the Windows screenshot timestamps (2026-12-13, 15:36:12 to 15:45:21). Screenshot 04 is fully contained in 05; both are kept.

## 8. Key Concepts Learned

- **`service password-encryption` and `enable secret`** keep passwords out of the configuration in plain text; `enable secret` and `username … secret` are stored as hashes (type 5).
- **SSH requires** a hostname, a domain name, RSA keys, and a local user; the VTY lines then use `login local` and `transport input ssh`.
- **Port security with `maximum 2` and sticky learning** allows up to two MAC addresses per port and saves them in the running configuration once learned.
- **Shutting down unused ports** prevents unauthorized devices from connecting to them.

## 9. Limitations / Missing Evidence

- The port security commands and the commands that shut down Fa0/3–Fa0/24 were not captured; only the results are shown.
- No SSH login from PC1 or PC2 was captured, and no connectivity test (ping) was captured.
- No sticky MAC addresses had been learned when `show port-security` was run (CurrentAddr 0), and `show port-security address` was not captured.
- The IP settings of PC1 and PC2 were not captured.
- The `show running-config` outputs are cut off; the console and VTY line sections and the banner are not shown in the running configuration.
- Why the SSH configuration was entered a second time is not shown.
- No Packet Tracer activity results (score) were captured.
- The `enable secret` and `username admin secret` hashes are visible in screenshots 06 and 07.

## 10. References

- Cisco Networking Academy Packet Tracer activity 5.3.1.2 – Skills Integration Challenge

## 11. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local copy of the Cisco activity file `5.3.1.2 Packet Tracer - Skills Integration Challenge.pka`. It is not published: `.pka` files are excluded by `.gitignore`, and redistribution permission has not been established. Obtain the activity through your Cisco Networking Academy course. |
| [`screenshot/`](screenshot/) | 7 Packet Tracer screenshots |

SHA-256 of the local `.pka`, recorded 2026-12-16 (it may differ from the originally distributed file):

```text
b632f8c1f996e1a7c40b1e5b62967bf95e8dc3ad4ed239c2f429f30e501c6f1b
```

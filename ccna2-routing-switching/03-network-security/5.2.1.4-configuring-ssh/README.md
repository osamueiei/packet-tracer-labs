# 5.2.1.4 – Configuring SSH

> **Security note:** Credentials shown in this lab (e.g. `cisco`) are default values from the Cisco Networking Academy activity, used only inside Packet Tracer. They are not real passwords.

**Lab ID:** 5.2.1.4\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Security\
**Tool:** Cisco Packet Tracer\
**Status:** Partially documented – the SSH configuration and a successful SSH login were not captured

Evidence labels used in this document:

| Label | Meaning |
|---|---|
| **Verified** | Shown directly in a screenshot |
| **Instructions** | Stated in the activity instructions; not shown in a screenshot |
| **Inferred** | Concluded from verified output, not shown directly |
| **Not verified** | No evidence was captured |

## 1. Overview

This activity secures remote management of a switch. Telnet access with plain-text passwords is configured first, the passwords are then encrypted, and finally Telnet is replaced by SSH.

The screenshots cover the first part of the activity: the switch basic settings, Telnet access, password encryption, and an SSH connection attempt from the PC. The SSH server configuration itself (domain name, RSA keys, local user, and VTY settings) was **not captured**, and no screenshot shows a completed SSH session. See [Section 9](#9-limitations--missing-evidence).

The lab was performed in a local Packet Tracer file (`source/5.2.1.4_config_ssh.pkt`), not in the Cisco `.pka` activity. In this file the PC is named `PC0` and the switch is named `Switch1` in the topology view; the switch hostname was set to `S1` in the CLI.

## 2. Objectives

From the activity instructions (**Instructions**):

1. Secure Passwords.
2. Encrypt Communications.
3. Verify SSH Implementation.

## 3. Network Topology

Topology view (**Verified**): [`01-network-topology.jpg`](screenshot/01-network-topology.jpg)

```text
PC0 (PC-PT) Fa0 ──────── Fa0/1 Switch1 (2960-24TT, hostname S1)
```

## 4. Addressing Table

| Device | Interface | IPv4 Address | Subnet Mask | Evidence |
|---|---|---|---|---|
| S1 | VLAN 1 | 10.10.10.2 | 255.255.255.0 | **Verified** [02](screenshot/02-s1-hostname-and-vlan1-ip.jpg), [05](screenshot/05-s1-running-config-and-password-encryption.jpg) |
| PC0 | Fa0 | – | – | **Not verified**: the PC IP settings were not captured |

PC0 reached `10.10.10.2` over Telnet ([04](screenshot/04-pc0-telnet-login-and-save-config.jpg)), so it has an address in the same subnet (**Inferred**).

## 5. Implementation Steps

### Step 1 – Hostname and management address (**Verified**, [02](screenshot/02-s1-hostname-and-vlan1-ip.jpg))

```cisco
Switch(config)# hostname S1
S1(config)# int vlan 1
S1(config-if)# ip add 10.10.10.2 255.255.255.0
S1(config-if)# no sh
```

### Step 2 – Enable password and Telnet access on the VTY lines (**Verified**, [03](screenshot/03-s1-enable-password-and-vty-telnet.jpg))

```cisco
S1(config)# enable password cisco
S1(config)# line vty 0 15
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# transport input telnet
S1(config-line)# end
```

### Step 3 – Telnet login from PC0 and save the configuration (**Verified**, [04](screenshot/04-pc0-telnet-login-and-save-config.jpg))

```text
C:\>telnet 10.10.10.2
Trying 10.10.10.2 ...Open

User Access Verification

Password:
S1>en
Password:
S1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

### Step 4 – Encrypt the passwords (**Verified**, [05](screenshot/05-s1-running-config-and-password-encryption.jpg), [06](screenshot/06-s1-running-config-encrypted-passwords.jpg))

Before encryption, `show running-config` lists the VTY password in plain text:

```text
line vty 0 4
 password cisco
 login
 transport input telnet
line vty 5 15
 password cisco
 login
 transport input telnet
```

```cisco
S1(config)# service password-encryption
```

After encryption, the same lines show a type 7 encrypted password:

```text
line vty 0 4
 password 7 <redacted>
 login
 transport input telnet
line vty 5 15
 password 7 <redacted>
 login
```

### Step 5 – Configure SSH (**Not verified**)

None of the SSH server configuration was captured: the IP domain name, RSA key generation, local user account, SSH version, and the change of the VTY lines to `transport input ssh` and `login local`. These commands are not reproduced here because the values used in this lab cannot be confirmed from the evidence.

### Step 6 – Test Telnet and SSH from PC0 (**Verified**, [07](screenshot/07-pc0-telnet-closed-and-ssh-login-attempt.jpg))

```text
[Connection to 10.10.10.2 closed by foreign host]
C:\>telnet 10.10.10.2
Trying 10.10.10.2 ...Open

[Connection to 10.10.10.2 closed by foreign host]
C:\>ssh -l administrator 10.10.10.2

Password:
```

## 6. Verification and Testing

| Test | Result | Evidence |
|---|---|---|
| Telnet from PC0 to `10.10.10.2` before SSH | Login and privileged EXEC access succeeded; configuration saved `[OK]` | **Verified** [04](screenshot/04-pc0-telnet-login-and-save-config.jpg) |
| Passwords encrypted by `service password-encryption` | VTY passwords shown as `password 7 <redacted>` | **Verified** [06](screenshot/06-s1-running-config-encrypted-passwords.jpg) |
| Telnet from PC0 after the change | The TCP connection opens, then is closed by the switch with no login prompt | **Verified** [07](screenshot/07-pc0-telnet-closed-and-ssh-login-attempt.jpg) |
| `ssh -l administrator 10.10.10.2` | The switch returns a `Password:` prompt | **Verified** [07](screenshot/07-pc0-telnet-closed-and-ssh-login-attempt.jpg) |
| Successful SSH login (`S1>` prompt over SSH) | – | **Not verified** |
| `show ip ssh` / `show ssh` | – | **Not verified** |

- The `Password:` prompt shows that the switch accepted the SSH connection, so an SSH server was running on S1 (**Inferred**).
- The Telnet session that closes before any login prompt is consistent with Telnet no longer being allowed on the VTY lines (**Inferred**).
- Screenshot [07](screenshot/07-pc0-telnet-closed-and-ssh-login-attempt.jpg) also shows the lines ` transport input telnet`, `!`, and `end` below the SSH password prompt. The screenshot does not show which command produced them, so they are not used as evidence here.

## 7. Screenshots / Evidence

![Network topology](screenshot/01-network-topology.jpg)

*01 – Topology view: PC0 Fa0 connected to Switch1 (2960-24TT) Fa0/1.*

![S1 hostname and VLAN 1 address](screenshot/02-s1-hostname-and-vlan1-ip.jpg)

*02 – Hostname `S1` and VLAN 1 address `10.10.10.2/24`, interface enabled with `no shutdown`.*

![Enable password and VTY Telnet configuration](screenshot/03-s1-enable-password-and-vty-telnet.jpg)

*03 – `enable password cisco`, and VTY 0–15 with `password cisco`, `login`, and `transport input telnet`.*

![PC0 Telnet login and save configuration](screenshot/04-pc0-telnet-login-and-save-config.jpg)

*04 – PC0 Telnet to `10.10.10.2`, privileged EXEC login, and `copy running-config startup-config` returning `[OK]`.*

![Running configuration before password encryption](screenshot/05-s1-running-config-and-password-encryption.jpg)

*05 – `show running-config` with plain-text VTY passwords, then `service password-encryption`.*

![Running configuration with encrypted passwords](screenshot/06-s1-running-config-encrypted-passwords.jpg)

*06 – `show running-config` after encryption: VTY passwords stored as `password 7 <redacted>`.*

![Telnet closed and SSH login attempt](screenshot/07-pc0-telnet-closed-and-ssh-login-attempt.jpg)

*07 – Telnet sessions closed by the switch, and `ssh -l administrator 10.10.10.2` reaching the `Password:` prompt.*

## 8. Key Concepts Learned

- **Telnet sends everything in clear text,** including passwords. SSH encrypts the whole management session.
- **`service password-encryption` only hides passwords in the configuration** with the weak type 7 algorithm. It does not protect the session itself.
- **`transport input` controls which protocols the VTY lines accept.** Telnet stopped working once the VTY lines no longer allowed it.

## 9. Limitations / Missing Evidence

- The SSH configuration was not captured: `ip domain-name`, `crypto key generate rsa`, `username … secret …`, `ip ssh version 2`, and the VTY changes (`transport input ssh`, `login local`).
- No screenshot shows a successful SSH login or any command run over SSH.
- `show ip ssh` and `show ssh` were not captured.
- The IP configuration of PC0 was not captured.
- `enable secret` was not captured; only `enable password cisco` is shown.
- No Packet Tracer activity results (score) were captured.
- The order of screenshots 05 and 06 is based on their content (plain text before encryption, encrypted after); the screenshots have no timestamps.

## 10. References

- Cisco Networking Academy Packet Tracer activity 5.2.1.4 – Configuring SSH

## 11. Lab Files

| Path | Contents |
|---|---|
| `source/` | Local Packet Tracer file `5.2.1.4_config_ssh.pkt`. It is not published: `.pkt` files are excluded by `.gitignore`. |
| [`screenshot/`](screenshot/) | 7 Packet Tracer screenshots |

SHA-256 of the local `.pkt`, recorded 2026-12-09:

```text
7dad8f01062bda460e4e1274e03105192b27ca9761b9aad65f3cfc4c59b002ff
```

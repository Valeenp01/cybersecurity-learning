# Windows Network and Service Enumeration

## 1. Objective

The objective of this lab was to inspect the local network configuration of a Windows 11 machine, identify listening TCP ports, associate those ports with running processes and Windows services, and understand the potential security implications.

## 2. Lab Environment

- Operating System: Windows 11 Pro
- RAM: 4 GB
- Storage: SSD
- Tool: Windows PowerShell
- Network connection: Wi-Fi
- Network profile: Public

All commands were executed locally on my own computer. No external devices were scanned.

## 3. Network Configuration

Command used:

```powershell
ipconfig /all
```

Relevant information collected:

| Parameter | Result |
|---|---|
| IPv4 Address | 192.168.0.x |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.0.1 |
| DNS Server | 192.168.0.1 |

### Analysis

- The computer uses a private IPv4 address.
- The subnet mask corresponds to a /24 network.
- The default gateway is the router responsible for forwarding traffic to other networks.
- The router also acts as the DNS server for this computer.

## 4. Listening TCP Ports

Command used:

```powershell
Get-NetTCPConnection -State Listen |
Format-Table LocalAddress,LocalPort,State,OwningProcess
```

Relevant ports identified:

| Port | Associated process or service | Purpose |
|---|---|---|
| 135 | svchost.exe | Windows RPC |
| 139 | System | NetBIOS Session Service |
| 445 | System | SMB |
| 5040 | svchost.exe / CDPSvc | Connected Devices Platform Service |
| 49664–49670 | Windows system processes | Dynamic ports commonly used by RPC |

### Address interpretation

- `0.0.0.0` means the process is listening on all IPv4 interfaces.
- `::` means the process is listening on all IPv6 interfaces.
- A specific local IP means the listener is bound to that interface.

A listening port does not automatically represent a vulnerability. Its security depends on the service, configuration, firewall rules, authentication, and network exposure.

## 5. Process and Service Identification

To identify the processes associated with the listening ports, I used:

```powershell
Get-Process -Id 4,432,5384,820,3288,3100,1940,1544,684,864
```

I then used `tasklist /svc` to identify the services hosted by specific processes.

Examples:

```cmd
tasklist /svc /fi "PID eq 432"
tasklist /svc /fi "PID eq 5384"
tasklist /svc /fi "PID eq 4"
```

Findings:

- PID 432 hosted `RpcEptMapper` and `RpcSs`.
- PID 5384 hosted `CDPSvc`.
- PID 4 corresponded to the Windows System process.

### Why does Windows use svchost.exe?

Windows uses `svchost.exe` to host services implemented as DLLs. Multiple services can share a process, although some are isolated into separate processes.

This architecture helps manage system services and their execution environments.

## 6. Network Profile

Command used:

```powershell
Get-NetConnectionProfile
```

Result:

- Interface: Wi-Fi
- Network category: Public
- IPv4 connectivity: Internet

A Public network profile generally applies more restrictive firewall behavior than a Private profile.

This is an important security setting because it affects how the computer handles network discovery and incoming connections.

## 7. Security Observations

The investigation identified several services and ports that deserve attention:

- SMB (445): used for file and printer sharing. It should be properly configured and restricted to trusted networks.
- RPC (135 and dynamic ports): used by Windows components for remote procedure calls.
- NetBIOS (139): an older networking service that may be unnecessary in some environments.
- CDPSvc (5040): associated with Connected Devices Platform functionality.

These findings do not prove that the computer is vulnerable. They identify components that should be understood and assessed in context.

## 8. Conclusion

This lab demonstrated how to inspect a Windows computer's network configuration, identify listening TCP ports, associate processes with Windows services, and interpret network bindings.

The main lesson is that identifying an open port is only the beginning of a security investigation. The next steps are understanding the service, its permissions, its network exposure, and whether it is necessary.

## 9. Safety Notes

- Only the local computer was inspected.
- No unauthorized network scanning was performed.
- No Windows services or firewall settings were modified.
- Sensitive network information was omitted from this report.

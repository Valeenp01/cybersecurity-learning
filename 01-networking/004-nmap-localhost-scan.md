Lab 004 - Nmap Localhost Scan

1. Objective

Perform a real Nmap scan from an Android device using Termux and understand the results returned by the tool.

2. Environment

- Device: Samsung Galaxy A24
- Operating System: Android
- Terminal: Termux
- Tool: Nmap 7.99
- Target: 127.0.0.1 (localhost)
- Scan type: Default TCP port scan

3. Command Executed

nmap 127.0.0.1

4. Scan Results

Starting Nmap 7.99
Nmap scan report for localhost (127.0.0.1)
Host is up (0.0037s latency).
All 1000 scanned ports on localhost (127.0.0.1)
are in ignored states.
Not shown: 1000 closed tcp ports (conn-refused)

Nmap done: 1 IP address (1 host up) scanned in 0.67 seconds

5. Analysis

The scan confirmed that the local device was active because it responded to Nmap.

The tool examined its 1000 default TCP ports and reported that all of them were closed.

- Host is up: The target responded.
- 127.0.0.1: Loopback address pointing to the local device.
- Closed: No service was accepting connections on the scanned port.
- Connection refused: The connection attempt was rejected.

No open TCP ports were detected among the 1000 ports examined.

6. Security Observations

A closed port does not necessarily mean that the device has no network services. It only describes the state of the ports examined during this scan.

An open port does not automatically represent a vulnerability. Further investigation is necessary to evaluate the service, its configuration and potential security issues.

7. Conclusion

This exercise was my first practical Nmap scan using Termux on Android.

I learned how to execute a basic scan, identify the target status and interpret closed TCP ports.

I also understood that port scanning is an initial step in network reconnaissance and that scan results require further analysis.

8. Status

- [x] Installed Nmap 7.99 on Termux
- [x] Executed a real localhost scan
- [x] Identified the target as active
- [x] Interpreted closed TCP ports
- [x] Distinguished closed and filtered ports
- [x] Understood that open ports do not automatically indicate vulnerabilities

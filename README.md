# IKB21403 – Vulnerability Analysis
## Doomsday CTF Lab: Network Reconnaissance and Vulnerability Assessment

**Student Name:** Siti Zukrina Munawwarah Binti Zul Azri  

**Student ID:** 52215125652

**Class:** L01-B04  

**Lab platform:** VulnHub – Doomsday  

**Attacker machine:** Kali Linux (VirtualBox)  

---

## 1. Introduction

This report documents my practical work on the Doomsday CTF virtual machine environment for Vulnerability Analysis. The purpose of this lab was to practise the early stages of a vulnerability assessment, starting with setting up the virtual network and identifying the machines, followed by scanning the target and checking the services and web application that were available.

I used Kali Linux as the attacker machine and the Doomsday virtual machines as the lab targets. I carried out the checks inside VirtualBox and kept the testing within the host-only lab network. The screenshots in this report show the configuration and the reconnaissance and enumeration work that I completed.

At this stage, the evidence collected mainly covers host discovery, port scanning, service detection and basic web enumeration. I have not included an exploitation result, a recovered flag or proof that the Doomsday device was deactivated because those results are not shown in the screenshots supplied for this report.

## 2. Lab Objectives

The main objectives of this practical were:

- Configure the VirtualBox network so that the lab machines can communicate privately.
- Identify the active machines on the host-only network.
- Determine which ports are open, closed or filtered on the target.
- Identify the services and versions running on the target.
- Inspect the web server and enumerate directories that may need further investigation.
- Record the findings and explain what they mean from a vulnerability-assessment point of view.

## 3. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux 2025.3 running in VirtualBox |
| Target environment | Doomsday CTF Control Server and Doomsday CTF Doomsday Server |
| Virtual network | VirtualBox Host-only Adapter |
| Host-only subnet | `192.168.56.0/24` |
| Host-only adapter address | `192.168.56.1` |
| DHCP server address | `192.168.56.100` |
| DHCP address range | `192.168.56.101` – `192.168.56.254` |
| Kali host-only address observed | `192.168.56.106` |
| Main web target investigated | `192.168.56.104` |
| Other active host observed | `192.168.56.105` |

The Host-only Adapter was used to keep communication between the virtual machines on a private VirtualBox network. The DHCP server was enabled and configured with the address range shown above. Kali also had another network interface for its normal NAT connection, while the host-only interface was used for communication with the lab machines.

The address `192.168.56.104` was the main host investigated during the web and service-enumeration steps because it responded to the scans and served the web page titled **The Stheno Corporation**. The address `192.168.56.105` was also detected as an active host, but the scans shown here did not identify an accessible service on it. I therefore kept the two addresses separate in my notes instead of assuming that they had the same role.

## 4. Tools Used

| Tool / Command | Purpose |
|---|---|
| VirtualBox | Run Kali Linux and the Doomsday virtual machines |
| `ip -br addr` | Check the IP addresses assigned to Kali's network interfaces |
| `ip route` | Check the routes configured on Kali |
| `ping` | Test basic connectivity to a host |
| Nmap | Discover hosts and scan ports and services |
| WhatWeb | Identify basic web-server and website information |
| DIRB | Enumerate common web directories and files |
| `curl -I` | Inspect the HTTP response headers |
| Nikto | Check the web server for common configuration issues |

## 5. Network Configuration and Host Discovery

I first checked the VirtualBox Host-only Network settings. The adapter used the `192.168.56.1/24` address, and the DHCP server was enabled with a pool from `192.168.56.101` to `192.168.56.254`.

After starting the virtual machines, I checked the network interfaces in Kali using:

```bash
ip -br addr
```

The host-only interface (`eth1`) was assigned `192.168.56.106/24`. I also checked the routing table with:

```bash
ip route
```

The route output confirmed that the `192.168.56.0/24` network was connected through `eth1`.

I then used Nmap host discovery on the subnet:

```bash
sudo nmap -sn 192.168.56.0/24
```

The scan identified several active addresses, including `192.168.56.104`, `192.168.56.105` and the VirtualBox host-only network services. This gave me the addresses to investigate further. I did not rely on an assumed target IP; I used the addresses returned by the discovery scan.

### Evidence

![Figure 1](evidence/IMG_5359.png)
*Figure 1. Initial Nmap checks against the discovered host on the VirtualBox host-only network.*

![Figure 2](evidence/IMG_5358.png)
*Figure 2. Follow-up Nmap scan showing the target host's response and filtered or closed service behaviour.*

![Figure 3](evidence/IMG_5357.png)
*Figure 3. Network discovery and interface checks used to confirm the lab subnet and active hosts.*

## 6. Connectivity Checks

I used `ping` to check whether the discovered hosts responded to ICMP requests. The results were not the same for every address. The screenshots show that the host at `192.168.56.104` responded successfully, while attempts to ping `192.168.56.105` returned **Destination Host Unreachable** at that point in the session.

I also checked the route table and repeated host discovery. The later Nmap discovery results showed that `192.168.56.105` was visible as an active host even though the earlier ping test did not receive replies. This is a useful reminder that a host may block or fail to answer ICMP while still being present on the network. Ping results alone are not enough to decide whether a host is unavailable.

## 7. Port and Service Enumeration

After identifying the hosts, I performed Nmap scans against the main web target, `192.168.56.104`. I used service and version detection to identify what was listening on the target.

The scan results showed the following services:

| Port | State | Service / information observed |
|---|---|---|
| `22/tcp` | Open | SSH – OpenSSH 7.9p1 (Debian build) |
| `80/tcp` | Open | HTTP – Apache httpd 2.4.38 (Debian) |
| `110/tcp` | Open | POP3 service detected |
| `30109/tcp` | Open in an earlier scan | Service not identified by Nmap |

The scan also showed that the HTTP page title was **The Stheno Corporation**. Nmap could identify the SSH and HTTP services and collect a POP3 service fingerprint, but it did not identify the service running on port `30109/tcp`. That port needs further investigation before its purpose can be confirmed.

I also scanned `192.168.56.105`. In the scan shown in the evidence, the selected ports (`22`, `80`, `110` and `30109`) were reported as **filtered**. This means that Nmap did not receive a response that would allow it to confirm whether those services were open or closed. It should not be described as proof that the host has no services.

### Commands used

```bash
sudo nmap -sn 192.168.56.0/24
sudo nmap -sS -sV -sC -p- -T3 192.168.56.104
sudo nmap -Pn -sT -p 22,80,110,30109 192.168.56.105
sudo nmap -sV -sC -p 1-1000 192.168.56.104
```

The exact options varied during the practical as I repeated scans to compare the results. The commands above show the main types of scans used: host discovery, TCP port scanning, service/version detection and default script checks.

### Evidence

![Figure 4](evidence/IMG_5366.png)
*Figure 4. The Doomsday web page opened in Kali Linux, displaying the server synchronisation screen.*

![Figure 5](evidence/IMG_5365.png)
*Figure 5. Host discovery results showing the active devices found on the `192.168.56.0/24` network.*

![Figure 6](evidence/IMG_5364.png)
*Figure 6. WhatWeb and directory-enumeration output collected from the web server.*

![Figure 7](evidence/IMG_5338.png)
*Figure 7. Directory-enumeration results showing paths discovered on the target web server.*

![Figure 8](evidence/IMG_5337.png)
*Figure 8. Further directory-enumeration output, including the phpMyAdmin-related paths.*

![Figure 9](evidence/IMG_5371.png)
*Figure 9. Additional Nmap results used to compare the two Doomsday-related hosts.*

![Figure 10](evidence/IMG_5370.png)
*Figure 10. Nmap service and version detection results for the web server.*

![Figure 11](evidence/IMG_5369.png)
*Figure 11. Nmap scan output showing the open services identified on the target.*

![Figure 12](evidence/IMG_5368.png)
*Figure 12. Detailed service-detection output for the target's SSH, HTTP and POP3 services.*

![Figure 13](evidence/IMG_5367.png)
*Figure 13. Additional service scan output used to verify the target's exposed ports.*

### Additional Service Enumeration

Further investigation was conducted on the discovered hosts to obtain more information about the exposed services.

I performed additional Nmap scans to compare the services available on the Control Server and the Doomsday Server. The results showed that the Control Server at `192.168.56.104` exposed SSH, HTTP and POP3 services. Port `30109/tcp` was also detected during some scans, although Nmap could not identify the service.

The results for port 30109 varied between scans, with different states reported. Therefore, further investigation was required before confirming its purpose.

### Additional Evidence

![Figure 14](evidence/IMG_5422.png)
*Figure 14. Kali Linux network interface configuration, routing table and host discovery results showing active devices on the host-only network.*

![Figure 15](evidence/IMG_5420.png)
*Figure 15. Nmap service enumeration results showing the exposed services on 192.168.56.104 and filtered ports on 192.168.56.105.*

![Figure 16](evidence/IMG_5418.png)
*Figure 16. Service fingerprinting of port 30109 and Nikto security assessment results identifying potential web server configuration issues.*

![Figure 17](evidence/IMG_5419.png)
*Figure 17. Manual POP3 service investigation and Nmap POP3 capability detection on port 110.*

## 8. Web Server Enumeration

I opened `http://192.168.56.104` in the Kali browser. The page displayed a screen with the message **“Syncing with server...”** and the heading **“Time until Doomsday device is activated”**. The HTTP page title and the Nmap results identified the site as **The Stheno Corporation**.

I used WhatWeb to collect basic information about the website. It returned an HTTP 200 response and identified Apache 2.4.38 on Debian. I also used:

```bash
curl -I http://192.168.56.104
```

The response confirmed that the server returned `HTTP/1.1 200 OK` and disclosed the Apache server banner and the HTML content type.

Next, I used DIRB with its common wordlist to look for directories and files that were not immediately visible on the home page. The scan reported paths including:

- `/javascript/`
- `/login/`
- `/phpmyadmin/`
- `/resources/`
- `/server-status` (returned a forbidden response in the scan)

The scan also listed paths under `/phpmyadmin/`, such as `doc`, `js`, `locale`, `setup`, `sql` and `themes`. These results show which paths were discoverable, but directory discovery by itself does not prove that a vulnerability can be exploited. Each result would need to be checked carefully in the next stage.

### Administrator Login Page Investigation

During further web application investigation, I accessed the administrator login interface associated with the Doomsday environment.

The page displayed an administrator account type and provided a username field with a Query Email function. I also inspected the login interface, which contained username and password fields.

An unsuccessful login attempt returned the message "Username/Password Does not exist". This indicated that the submitted credentials were not accepted by the application.

At this stage, I had identified the administrator login interface, but I had not successfully authenticated or accessed the administrator account.

### Additional Evidence

![Figure 18](evidence/IMG_5414.png)

*Figure 18. Administrator account interface displaying the username field and Query Email function.*

![Figure 19](evidence/IMG_5415.png)
*Figure 19. Administrator login interface displaying an unsuccessful authentication attempt.*

## 9. Basic Web Security Checks

I ran Nikto against the HTTP service:

```bash
nikto -h http://192.168.56.104
```

The output identified Apache 2.4.38 and reported several missing HTTP security headers. The reported headers included:

- `Referrer-Policy`
- `Permissions-Policy`
- `Strict-Transport-Security`
- `Content-Security-Policy`
- `X-Content-Type-Options`

Nikto also indicated that the Apache version appeared to be outdated compared with the version it expected. This is a finding that should be verified against the system's actual package and patch status before deciding that the server is vulnerable to a particular issue.

The Nikto run did not finish with a completely clean result. It reported connection/time-out errors and said that there was not enough data for a full average result. Because of this, I treated the output as preliminary findings rather than a complete security assessment.

## 10. Findings and Initial Analysis

Based on the scans and web checks completed, I recorded these findings:

| No. | Finding | Evidence / observation | Initial interpretation |
|---|---|---|---|
| 1 | Several services are exposed | SSH, HTTP and POP3 were detected on `192.168.56.104` | Each exposed service increases the attack surface and should be reviewed. |
| 2 | An unidentified service is listening on port `30109` | Nmap reported the port as open but did not identify the service | More enumeration is required before its purpose or risk can be assessed. |
| 3 | Web server information is disclosed | Apache 2.4.38 (Debian) appeared in the HTTP response and scan results | Version banners can help an assessor identify software that may need patch verification. |
| 4 | Web directories are discoverable | DIRB found `/login/`, `/phpmyadmin/` and `/resources/`, among other paths | These paths should be reviewed for access control and unnecessary exposure. |
| 5 | Some recommended HTTP security headers were missing | Nikto reported several missing headers | The web configuration could be improved, although missing headers alone do not confirm an exploitable vulnerability. |
| 6 | The second host did not respond on the selected ports | Nmap reported the selected ports on `192.168.56.105` as filtered | Filtering may be caused by firewall rules; further checks are needed to understand the host's role. |

## 11. Limitations

There are a few limitations in the evidence collected for this report:

- The screenshots mainly show network discovery, scanning and web enumeration.
- The service on port `30109/tcp` was not identified.
- The selected ports on `192.168.56.105` appeared filtered, so I could not confirm the services behind them.
- The Nikto scan reported time-out or connection errors, so its results should be treated as preliminary.
- The directory scan identified paths, but the screenshots do not demonstrate whether those paths allow unauthorised access.
- No successful exploitation, privilege escalation, flag retrieval or device deactivation is demonstrated in the evidence included here.

These limitations are important because a scan result is only an indication that something may need further checking. It should not automatically be reported as a confirmed vulnerability.

## 12. Conclusion

In this practical, I configured and used a VirtualBox host-only network to connect the Kali machine with the Doomsday lab environment. I identified the active hosts, checked the network interfaces and routes, and used Nmap to investigate the target services. I then inspected the web page, used WhatWeb and `curl` to collect HTTP information, used DIRB to find directories, and ran Nikto for basic web-server checks.

The main web target investigated was `192.168.56.104`, which exposed SSH, HTTP and POP3, as well as an unidentified service on port `30109/tcp` in an earlier scan. The web server disclosed its Apache version and several security headers were reported missing. The results give me a starting point for further investigation, but they do not prove that the identified items can be exploited.

Overall, this lab helped me practise the reconnaissance and enumeration stages of vulnerability assessment and understand why findings need to be verified before they are described as confirmed vulnerabilities.

## 13. References

- VulnHub, **Doomsday**: https://www.vulnhub.com/entry/doomsday-1,413/
- Nmap Reference Guide: https://nmap.org/book/man.html
- DIRB: http://dirb.sourceforge.net/
- WhatWeb: https://github.com/urbanadventurer/WhatWeb
- Nikto: https://github.com/sullo/nikto
  

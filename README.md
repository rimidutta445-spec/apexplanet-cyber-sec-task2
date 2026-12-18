# apexplanet-cyber-sec-task2
# Task 2: Network Security & Scanning

**Internship Program:** ApexPlanet Cybersecurity & Ethical Hacking (60-Day Program)  
**Timeline:** Days 13–24  
**Author:** Sibbrata Sasmal  

## Lab Environment
* **Attacker Machine:** Kali Linux
* **Target Machine:** Metasploitable2 (`192.168.18.129`)
* **Network:** Isolated Lab Network (`192.168.18.0/24`)

---

## 1. Reconnaissance
### Passive Reconnaissance
* **WHOIS Lookup (`whois example.com`):** Retrieved domain registration, registrar, name servers, and status information.
* **DNS Lookup (`nslookup example.com`):** Resolved IPv4 and IPv6 addresses and DNS server details.
* **Google Dorking & Shodan:** Explored passive information gathering techniques for publicly exposed files and services.

### Active Reconnaissance
* **Ping Sweep (`nmap -sn 192.168.18.0/24`):** Discovered active hosts in the lab subnet.
* **Banner Grabbing (`nc -nv 192.168.18.129 21`):** Identified the FTP service banner:
  ```text
  220 (vsFTPd 2.3.4)

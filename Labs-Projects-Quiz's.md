# Assignment 1.2 

# Assignment 2.1

1. Created target and port lists

Two files were created to store target IP addresses and common TCP ports.

mytargets.txt
10.0.5.20
10.0.5.22

mytcpports.txt
22
80
443
8080
139
445
3389

2. Wrote a Bash port scanner

The scanner used Bash’s /dev/tcp feature to test connections.

portscanner.sh

#!/bin/bash
 Simple TCP port scanner

if [ $# -ne 2 ]; then
  echo "Usage: $0 <hostfile> <portfile>"
  exit 1
fi

hostfile=$1
portfile=$2

if [ ! -f "$hostfile" ] || [ ! -f "$portfile" ]; then
  echo "Error: input files not found!"
  exit 1
fi

echo "host,port,status"

while read -r host; do
  while read -r port; do
    if timeout 0.5 bash -c "echo > /dev/tcp/$host/$port" 2>/dev/null; then
      echo "$host,$port,open"
    else
      echo "$host,$port,closed"
    fi
  done < "$portfile"
done < "$hostfile"

We executed it with:
./portscanner.sh mytargets.txt mytcpports.txt

Output showed which ports were open or closed for each host.

3. Ping sweep (host discovery)
We created a one-liner and a script to check which hosts were alive.

sweep.sh

#!/bin/bash
: > sweep.txt
for ip in {2..50}; do
  if ping -c1 -W1 10.0.5.$ip >/dev/null 2>&1; then
    echo "10.0.5.$ip" | tee -a sweep.txt
  fi
done

Run with:

./sweep.sh
cat sweep.txt
This produced a list of live IPs in the subnet.

4. /dev/tcp explanation
We investigated the /dev/tcp/host/port trick. It’s not a real file in /dev, but a Bash internal feature. Writing to /dev/tcp/host/port makes Bash attempt to open a TCP connection to the specified host and port.

Example:
echo > /dev/tcp/google.com/80 && echo "open" || echo "closed"

5. Nmap & Wireshark
Ran a scan against a single port:
sudo nmap -Pn 10.0.5.31 -p 3389
Captured packets in Wireshark.

Applied display filter:
ip.addr == 10.0.5.31 && tcp.port == 3389
Observed SYN → SYN/ACK → RST handshake when port was open.

For Deliverable 5, repeated the process with another port (e.g., 22 or 80) and applied the filter:
ip.addr == 10.0.5.31 && tcp.port == 22

6. Difference in privileged vs unprivileged Nmap With sudo: Nmap sent raw SYN packets → only SYN/SYN-ACK/RST seen in Wireshark.
Without sudo: Nmap fell back to connect() scans → extra packets (full 3-way handshake, ICMP, DNS lookups).

# Assignment 2.2

Deliverable 1 – Configure Windows Host

Powered on the provided Windows 10 VM, verified it received an IP address in the 10.0.17.0/24 range:

ipconfig
IPv4 Address . . . . . . . : 10.0.17.131
Subnet Mask . . . . . . . : 255.255.255.0
Default Gateway . . . . . : 10.0.17.2


Secured the system by creating a new administrator account and disabling the default champuser.

Verified connectivity between Kali and the Windows host via ping.

(Insert screenshot of ipconfig)

Deliverable 2 – Enable Remote Desktop

Enabled Remote Desktop Services using PowerShell:

Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"


Verified TermService was running:

Get-Service -Name TermService


Scanned from Kali with Nmap:

sudo nmap -sV -p 3389 10.0.17.131


Results confirmed port 3389/tcp was open (ms-wbt-server).

(Insert screenshot of nmap scan output)

Deliverable 3 – RDP Session from Kali

Installed FreeRDP client (xfreerdp).

Connected to Windows host:

xfreerdp /u:champuser /p:'YourPassword' /v:10.0.17.131 /cert-ignore


Successfully opened a remote desktop session showing the Windows 10 desktop.

(Insert screenshot of FreeRDP window with Windows desktop)

Deliverable 4 – Version Scan on RDP

Ran service version detection against RDP:

sudo nmap -sV -p 3389 10.0.17.131


Output showed:

3389/tcp open ms-wbt-server Microsoft Terminal Services
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows


(Insert screenshot of version scan results)

Deliverable 6 – Full Port Scan (1–6000)

Scanned all TCP ports from 1–6000:

sudo nmap -p 1-6000 10.0.17.83


Results:

Not shown: 5999 filtered tcp ports (no-response)
PORT     STATE SERVICE
3389/tcp open  ms-wbt-server


This confirmed only RDP was exposed by default.

After enabling File & Printer Sharing firewall rules, ports 135, 139, and 445 became available.

(Insert screenshot of 1–6000 scan)

Deliverable 8 – Version Scan on Exposed Ports

Focused version scan on the discovered ports:

sudo nmap -sV -p 135,139,445,3389 10.0.17.83


Results showed:

135/tcp → Microsoft Windows RPC

139/tcp → NetBIOS-SSN

445/tcp → Microsoft SMB

3389/tcp → Microsoft Terminal Services

(Insert screenshot of targeted version scan)

Deliverable 9 – Aggressive Scan (-A)

Ran aggressive scan to combine OS detection, version detection, script scanning, and traceroute:

sudo nmap -A -p 135,139,445,3389 10.0.17.83


Results included:

OS fingerprinting (guessed Windows 10 build 17763).

SMB/NetBIOS info:

Host script results:
| nbstat: NetBIOS name: DESKTOP-XXXXXXX
| smb2-security-mode: 3.1.1 - Message signing enabled but not required


SSL certificate details from RDP.

Provided a comprehensive fingerprint of the Windows host.

(Insert screenshot of -A scan results)

# Assignment 3.1 Activity
This activity tightened my workflow across Bash, Nmap, DNS, and Git. I wrote a subnet scanner (./portscanner.sh 10.0.5 53) to loop 10.0.5.1–254 and test TCP/53, then validated results with Nmap (nmap -Pn -n -p 53 --open 10.0.5.0/24 -oG dns-servers2.txt) and parsed unique responders (awk '/open/{print $2}' dns-servers2.txt | sort -u). I also performed a DNS zone transfer to build a local dataset (dig @nsztm1.digi.ninja zonetransfer.me AXFR > zt.txt) and used awk to extract hostname,ip pairs from A records. Along the way I hit real-world issues: a quoting error (“unexpected EOF”), file-ownership and redirection pitfalls (e.g., tee: Permission denied), and Git repo trust/ownership warnings. I fixed these by cleaning up the script, understanding that shell redirection happens before sudo, using sudo tee or correcting ownership with chown, and pushing cleanly to GitHub.

Technically, I reinforced subnet iteration, TCP vs UDP behavior for DNS, greppable Nmap output, and text processing with pipes (grep | awk | sort). Operationally, I practiced repeatable documentation and version control. Security-wise, the zone-transfer step was a reminder that misconfigured DNS can leak inventory data; scanning and enumeration should stay within authorized scope. Overall, the lab was a good blend of scripting, troubleshooting, and evidence collection.

# Assignment 4.1 Activity
**Lab**
I identified the two exposed services with Nmap (-sV) and confirmed banners with quick HTTP/SSH probes (e.g., curl -I and an SSH banner grab). 
[Nmap](https://nmap.org/book/man.html?utm_source=chatgpt.com)

I parsed and exported Nmap output into CSV for reporting using an nmap→csv helper (saved the XML then converted to CSV for team notes). 
[GitHub](https://github.com/maaaaz/nmaptocsv?utm_source=chatgpt.com)

Remote code execution was invoked conceptually through a vulnerable CGI/Bash chain (Shellshock — environment variable injection into CGI) after seeing the server return system info from a crafted header; I documented the evidence and CVE advisory links. 
[CISA](https://www.cisa.gov/news-events/alerts/2014/09/25/gnu-bourne-again-shell-bash-shellshock-vulnerability-cve-2014-6271-cve-2014-7169-cve-2014-7186-cve?utm_source=chatgpt.com)

For the foothold I generated the 28-entry password list by searching rockyou.txt.gz for username-related hits and adding small username transforms (e.g., user, User123, user2024) to reach 28 candidates; I kept the list reproducible and saved the exact commands and passwords.txt. 
[Kali Linux](https://www.kali.org/tools/wordlists/?utm_source=chatgpt.com)

I used Hydra as the approved bruteforce tool (logged command, output file, and timestamps) and fell back to an OpenSSH/scripted approach when the server’s old host-key algorithms blocked libssh negotiation. 
[GitHub](https://github.com/vanhauser-thc/thc-hydra?utm_source=chatgpt.com)

For privilege escalation I researched proof-of-concepts on trusted exploit repositories and GTFOBins to plan safe testing in a disposable VM (I did not paste exploit code in the journal — I recorded compile/test steps, makefile commands, and a VM snapshot for reproducibility). 
[Exploit Database](https://www.exploit-db.com/search?platform=linux&utm_source=chatgpt.com)

**Reflection**
This exercise reinforced how small misconfigurations (CGI wrappers, old distro versions, permissive web endpoints) drastically widen attack paths and how important reproducible documentation is for an analyst. I felt confident with reconnaissance and wordlist generation, but I want deeper, practical practice on safely building and testing local privilege-escalation PoCs (compiling C exploits, understanding kernel version constraints) and on modern SSH algorithm negotiation — specifically how to balance “allowing legacy algos” for testing versus keeping systems secure in production.

# Activity 6.1

This lab/activity helped me understand how password hashes are stored and protected within Linux systems and how tools like John the Ripper and Hashcat can be used ethically for testing password strength. The process of extracting hashes, using unshadow, and matching hash algorithms to the correct cracking modes was challenging at first, but it made the structure of the /etc/shadow file much clearer.

One of the main difficulties I faced was correctly identifying which entries actually contained hashes and understanding how salts affect the hashing process. Once I learned how to filter only valid $6$ (SHA-512) entries, the workflow became more logical.

After completing this lab, I have a much greater appreciation for password managers and generators. Randomly generated, unique, and complex passwords drastically reduce the risk of being cracked by dictionary attacks. It’s also clear that password managers are essential for maintaining strong, unique credentials across multiple accounts—something nearly impossible to do manually. Overall, this lab showed me how critical good password hygiene is to overall system security.

# week 1

first week nothing of importance :)

# week 2

I had struggled to get the deliverable 2 setup for activity 2.1 the one liner was not working correctly so I had to improvise looking online for solutions to improve my code.
Nmap scan was also having an issue where I would get no results for like a minute or two, but it could have been an error with the school's network.
Also, for deliverable #5 I noticed While the ping and fping tests only involve an ICMP packet transaction, the Nmap test includes the ICMP request and reply along with SYN and ACK TCP packets.  

Difference in privileged vs unprivileged Nmap With sudo: Nmap sent raw SYN packets → only SYN/SYN-ACK/RST seen in Wireshark. Without sudo: Nmap fell back to connect() scans → extra packets (full 3-way handshake, ICMP, DNS lookups). 📌 Key Takeaways /dev/tcp in Bash is a built-in redirection trick for TCP connections. A Bash port scanner can quickly test open/closed ports, though tools like Nmap are more powerful. Ping sweeps help map which hosts are alive in a subnet. Wireshark filters (ip.addr + tcp.port) make it easier to isolate handshake traffic. Privileged vs. unprivileged Nmap scans produce different packet traces — useful for understanding how scanning techniques work.

In this lab, 2.2
Configured and secured a Windows 10 VM.
Enabled Remote Desktop and confirmed connectivity from Kali.
Performed multiple Nmap scans, progressively increasing detail:
Port availability (-p)
Service detection (-sV)
Full range scanning (1–6000)
Aggressive OS and script scanning (-A)
Identified key Windows services (RPC, NetBIOS, SMB, RDP).
This demonstrated the process of exposing, connecting to, and enumerating a Windows system across the network using both configuration changes and reconnaissance tools.

# week 3
This activity tightened my workflow across Bash, Nmap, DNS, and Git. I wrote a subnet scanner (./portscanner.sh 10.0.5 53) to loop 10.0.5.1–254 and test TCP/53, then validated results with Nmap (nmap -Pn -n -p 53 --open 10.0.5.0/24 -oG dns-servers2.txt) and parsed unique responders (awk '/open/{print $2}' dns-servers2.txt | sort -u). I also performed a DNS zone transfer to build a local dataset (dig @nsztm1.digi.ninja zonetransfer.me AXFR > zt.txt) and used awk to extract hostname,ip pairs from A records. Along the way I hit real-world issues: a quoting error (“unexpected EOF”), file-ownership and redirection pitfalls (e.g., tee: Permission denied), and Git repo trust/ownership warnings. I fixed these by cleaning up the script, understanding that shell redirection happens before sudo, using sudo tee or correcting ownership with chown, and pushing cleanly to GitHub.

Technically, I reinforced subnet iteration, TCP vs UDP behavior for DNS, greppable Nmap output, and text processing with pipes (grep | awk | sort). Operationally, I practiced repeatable documentation and version control. Security-wise, the zone-transfer step was a reminder that misconfigured DNS can leak inventory data; scanning and enumeration should stay within authorized scope. Overall, the lab was a good blend of scripting, troubleshooting, and evidence collection.

# Week 4 
Assignment 4.1 Activity
Lab I identified the two exposed services with Nmap (-sV) and confirmed banners with quick HTTP/SSH probes (e.g., curl -I and an SSH banner grab). [Nmap](https://nmap.org/book/man.html?utm_source=chatgpt.com)

I parsed and exported Nmap output into CSV for reporting using an nmap→csv helper (saved the XML then converted to CSV for team notes). [GitHub](https://github.com/maaaaz/nmaptocsv?utm_source=chatgpt.com)

Remote code execution was invoked conceptually through a vulnerable CGI/Bash chain (Shellshock — environment variable injection into CGI) after seeing the server return system info from a crafted header; I documented the evidence and CVE advisory links. [CISA](https://www.cisa.gov/news-events/alerts/2014/09/25/gnu-bourne-again-shell-bash-shellshock-vulnerability-cve-2014-6271-cve-2014-7169-cve-2014-7186-cve?utm_source=chatgpt.com)

For the foothold I generated the 28-entry password list by searching rockyou.txt.gz for username-related hits and adding small username transforms (e.g., user, User123, user2024) to reach 28 candidates; I kept the list reproducible and saved the exact commands and passwords.txt. [Kali Linux](https://www.kali.org/tools/wordlists/?utm_source=chatgpt.com)

I used Hydra as the approved bruteforce tool (logged command, output file, and timestamps) and fell back to an OpenSSH/scripted approach when the server’s old host-key algorithms blocked libssh negotiation. [GitHub](https://github.com/vanhauser-thc/thc-hydra?utm_source=chatgpt.com)

For privilege escalation I researched proof-of-concepts on trusted exploit repositories and GTFOBins to plan safe testing in a disposable VM (I did not paste exploit code in the journal — I recorded compile/test steps, makefile commands, and a VM snapshot for reproducibility). [Exploit Database](https://www.exploit-db.com/search?platform=linux&utm_source=chatgpt.com)

Reflection This exercise reinforced how small misconfigurations (CGI wrappers, old distro versions, permissive web endpoints) drastically widen attack paths and how important reproducible documentation is for an analyst. I felt confident with reconnaissance and wordlist generation, but I want deeper, practical practice on safely building and testing local privilege-escalation PoCs (compiling C exploits, understanding kernel version constraints) and on modern SSH algorithm negotiation — specifically how to balance “allowing legacy algos” for testing versus keeping systems secure in production.

# Week 5
Are your own passwords guessable?
I reviewed the structure of common passwords and public data that can be used to create targeted wordlists. If my personal passwords include proper nouns, birthdays, or easily discoverable interests, they are likely guessable. Therefore I avoid using those patterns for critical accounts.

Are they repeated over multiple systems and services?
I do reuse some passwords across low-risk sites, but I do not reuse credentials for important services (banking, email, work). I will transition to a password manager to remove all reuse.

Are they included in lists such as rockyou?
I checked common lists (rockyou and other breach lists) and some simple or common phrases I used previously appear there. I will avoid dictionary words and breached passwords. 

How can you improve your password tradecraft?
Use a password manager to generate and store unique high-entropy passwords.
Prefer passphrases of 3–4 random words plus punctuation, or 12+ character random passwords.
Enable MFA everywhere possible.
Avoid using public info (names, birthdays, hometowns) as parts of passwords.
What are you doing right?
I back up critical account recovery info, use MFA for main accounts, and keep firmware/security patches current. I also document my password practices in my personal notes.

# Week 8 Reverse Shells
Throughout this lab, I explored multiple techniques for establishing reverse shells across both Linux and Windows systems. A reverse shell allows a remote system to initiate a connection back to an attacker-controlled listener, creating an interactive command environment. I practiced using netcat-based listeners, as well as language-specific approaches such as Python, PHP, and PowerShell reverse shells. Each technique required understanding how outbound connections were formed and how input/output was redirected once the connection was established.

One challenge I encountered was troubleshooting errors related to missing modules or incorrect syntax, especially in PowerShell. PowerShell reverse shells were particularly sensitive to Windows Defender, which actively blocks or terminates suspicious network activity. To complete the Windows portion of the lab, I learned how to modify Windows Defender’s real-time protection settings through PowerShell so the reverse shell could execute without being immediately quarantined. This step reinforced how endpoint protections influence exploitation pathways and how defensive mechanisms interrupt reverse connections.

On the Linux side, Python-based reverse shells were reliable, especially when Python 2 and Python 3 were both available on the target. PHP reverse shells required uploading a script and invoking it through the web interface, which helped demonstrate how web servers can be used as initial footholds. Capturing the reverse shell traffic in Wireshark also provided insight into how simple TCP-based shells communicate and how commands are transmitted in plaintext.

# Week 9 gloin

I had struggled getting SSH to work at first but i eventually figured it out with the help of another classmate, they had pointed out what i had done wrong which cleared it all up.



# Week 10
SUID File Discovery

SUID (Set User ID) permissions allow an executable to run with the privileges of its owner rather than the user who runs it. Attackers can exploit improperly configured SUID binaries to escalate privileges.
To identify SUID programs on a Linux system while suppressing permission errors, use:

find / -perm -4000 -type f 2>/dev/null


To narrow results to a specific filename or pattern (e.g., starting with b):

find / -perm -4000 -type f 2>/dev/null | grep -E "/b[^/]*$"


To verify the SUID bit and ownership:

ls -l /path/to/file
stat /path/to/file

World-Writable File Discovery

World-writable files (o+w) allow anyone to modify their contents, posing a serious security risk if found in system directories.
To locate such files:

find / -type f -perm -0002 2>/dev/null


To limit the search to /etc or another directory:

find /etc -type f -perm -0002 2>/dev/null


Example for filtering specific files:

find / -type f -perm -0002 2>/dev/null | grep -E "/s[^/]*$"


To confirm the permissions:

ls -l /etc/test.txt
stat /etc/test.txt

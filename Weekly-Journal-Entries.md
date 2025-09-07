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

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
# Simple TCP port scanner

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
📌 Key Takeaways
/dev/tcp in Bash is a built-in redirection trick for TCP connections.
A Bash port scanner can quickly test open/closed ports, though tools like Nmap are more powerful.
Ping sweeps help map which hosts are alive in a subnet.
Wireshark filters (ip.addr + tcp.port) make it easier to isolate handshake traffic.
Privileged vs. unprivileged Nmap scans produce different packet traces — useful for understanding how scanning techniques work.

# 
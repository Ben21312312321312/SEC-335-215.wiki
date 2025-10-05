1) Where are the hashes & how to grab them

On a typical Linux system the hashed passwords live in /etc/shadow. The combined user account information is in /etc/passwd. To prepare a file you can work with:

# (as root) copy files into a working directory with restrictive perms
sudo mkdir -p /tmp/pwcrack && sudo chmod 0700 /tmp/pwcrack
sudo cp /etc/passwd /tmp/pwcrack/passwd.orig
sudo cp /etc/shadow  /tmp/pwcrack/shadow.orig
sudo chown $(whoami) /tmp/pwcrack/*    # move ownership to your non-root user if you will run cracking locally


Do not publish these files. Keep them in a protected workspace.

Reference on /etc/shadow and its purpose. 
[linuxize.com](https://linuxize.com/post/etc-shadow-file/?utm_source=chatgpt.com)

2) /etc/shadow file format (quick)

Each line is colon separated. Typical fields (first few) are:

username:password:lastchange:min:max:warn:inactive:expire:reserved


username — login name.

password — hashed password field (or special markers like !, *, or empty).

Typical hashed form for modern crypto: $id$salt$hashedvalue (example: $6$mysalt$...) where $6$ indicates the algorithm used.

lastchange — days since epoch when password last changed, etc.

Good explainer and examples of $1, $5, $6 and other prefixes. 
Baeldung on Kotlin
+1

3) What $6$ (and other $n$) means

$1$ → MD5 (md5crypt)

$2a$ / $2y$ → bcrypt (blowfish)

$5$ → sha256crypt

$6$ → sha512crypt (SHA-512 based crypt)

Mapping documentation and authoritative references (hash id → algorithm). 
Information Security Stack Exchange
+1

4) Extract only shadow entries that actually contain a real hash

Some /etc/shadow entries contain ! or * (locked accounts) or are empty. To filter only those lines whose password field begins with the usual crypt prefix like $<number>$ (e.g. $6$), use:

# show full shadow lines that have a $n$ style hash in field 2
awk -F: '$2 ~ /^\$[0-9]+\$/' /tmp/pwcrack/shadow.orig > /tmp/pwcrack/shadow-hash-only.txt

# or, show username + hash in one line (useful for later processing)
awk -F: '$2 ~ /^\$[0-9]+\$/ { print $1 ":" $2 }' /tmp/pwcrack/shadow.orig > /tmp/pwcrack/user-hash-list.txt


Alternative to exclude locked/disabled entries explicitly:

# exclude entries where password field starts with ! or * or is empty
awk -F: '$2 !~ /^(!|\*|)$/ { print $1 ":" $2 }' /tmp/pwcrack/shadow.orig > /tmp/pwcrack/user-hash-list-2.txt


(These produce a file containing only usable hash tokens.) Community Q&A / examples for extracting $6$ entries. 
[Stack Overflow](https://stackoverflow.com/questions/56499342/extract-sha-512-hash-from-etc-shadow?utm_source=chatgpt.com)

5) Unshadow (prepare a John-friendly file)

john includes unshadow to merge /etc/passwd and /etc/shadow into the classic “passwd” format John expects:

unshadow /tmp/pwcrack/passwd.orig /tmp/pwcrack/shadow.orig > /tmp/pwcrack/unshadowed.txt
# set safe permissions
chmod 600 /tmp/pwcrack/unshadowed.txt


This unshadowed.txt is what you feed into John. Openwall’s John docs and examples show using unshadow first. 
[openwall.com](https://www.openwall.com/john/doc/EXAMPLES.shtml?utm_source=chatgpt.com)

6) Cracking with John the Ripper (quick workflow)

Wordlist (dictionary) attack:

john --wordlist=/usr/share/wordlists/rockyou.txt /tmp/pwcrack/unshadowed.txt


Show cracked passwords (after run):

john --show /tmp/pwcrack/unshadowed.txt


If you want to run incremental (brute) or rules-based attacks:

# incremental (slow but thorough)
john --incremental /tmp/pwcrack/unshadowed.txt

# rules + wordlist
john --wordlist=/usr/share/wordlists/rockyou.txt --rules /tmp/pwcrack/unshadowed.txt


John understands the combined unshadow format and will auto-detect many hash types. See John examples and best practices. 
openwall.com
+1

7) Cracking with Hashcat (quick workflow)

Hashcat works with hash-only files (no /etc/passwd columns). For sha512crypt ($6$), Hashcat hash mode is 1800.

Prepare a hash file for Hashcat
Extract the $6$... field (the second colon field) into a file — one hash per line:

# extract password field only; remove empty/locked entries first
awk -F: '$2 ~ /^\$[0-9]+\$/{ print $2 }' /tmp/pwcrack/shadow.orig > /tmp/pwcrack/hashes-hashcat.txt


Run Hashcat (dictionary attack example):

# sha512crypt mode 1800, straight dictionary attack (mode -a 0)
hashcat -m 1800 -a 0 /tmp/pwcrack/hashes-hashcat.txt /usr/share/wordlists/rockyou.txt --potfile-path=/tmp/pwcrack/hashcat.pot


Check cracked results:

hashcat -m 1800 --show /tmp/pwcrack/hashes-hashcat.txt


Hash mode quick mapping examples:

-m 500 → MD5crypt ($1$)

-m 3200 → bcrypt ($2$/$2y$)

-m 7400 → sha256crypt ($5$)

-m 1800 → sha512crypt ($6$)

Hashcat mode mapping reference (cheatsheet/wiki). 
Black Hills Information Security
+1

8) How the $id$ in shadow maps to tool flags

The $id$ prefix inside the hashed password indicates the specific crypt algorithm and therefore determines which hash mode flag you must pass to Hashcat (or which format John must parse). For example, $6$ indicates the sha512crypt scheme; Hashcat uses -m 1800 for that scheme. 
Black Hills Information Security
+1

John usually autodetects formats from the combined unshadow output, but you can explicitly specify formats if needed.

9) Extra tips & gotchas

Hashcat expects pure hash lines (no username/colons). John expects unshadow-style input. Make sure to prepare the files accordingly.

Locked accounts show ! or * in the password field—skip these (they are not crackable hashes). See example awk filters above. 
[Baeldung on Kotlin](https://www.baeldung.com/linux/etc-shadow-star-exclamation-mark?utm_source=chatgpt.com)

Some implementations include rounds or very large salts. If Hashcat throws token errors for a specific hash line, compare the token format length to expected patterns (hash length + salt) and consult Hashcat docs/threads. 
[Hashcat](https://hashcat.net/forum/thread-11301.html?utm_source=chatgpt.com)

10) Minimal example (end-to-end)
# (preconditions) you have /etc/passwd and /etc/shadow copied to /tmp/pwcrack
cd /tmp/pwcrack

# 1) generate unshadow for John
unshadow passwd.orig shadow.orig > unshadowed.txt

# 2) run John with rockyou
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt

# 3) extract hashes for Hashcat (if you want to try GPU cracking)
awk -F: '$2 ~ /^\$[0-9]+\$/{ print $2 }' shadow.orig > hashes-hashcat.txt

# 4) run Hashcat (sha512crypt example)
hashcat -m 1800 -a 0 hashes-hashcat.txt /usr/share/wordlists/rockyou.txt
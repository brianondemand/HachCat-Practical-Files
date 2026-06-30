====================================
HASHCAT COMMON HASH MODES CHEAT SHEET
====================================

MD5
Mode: 0
hashcat -m 0 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

SHA1
Mode: 100
hashcat -m 100 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

SHA224
Mode: 1300
hashcat -m 1300 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

SHA256
Mode: 1400
hashcat -m 1400 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

SHA384
Mode: 10800
hashcat -m 10800 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

SHA512
Mode: 1700
hashcat -m 1700 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Linux SHA-256 ($5$)
Mode: 7400
hashcat -m 7400 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Linux SHA-512 ($6$)
Mode: 1800
hashcat -m 1800 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Linux yescrypt
Mode: 30600
hashcat -m 30600 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

NTLM
Mode: 1000
hashcat -m 1000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

NetNTLMv1
Mode: 5500
hashcat -m 5500 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

NetNTLMv2
Mode: 5600
hashcat -m 5600 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

LM
Mode: 3000
hashcat -m 3000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

bcrypt
Mode: 3200
hashcat -m 3200 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Apache MD5 ($apr1$)
Mode: 1600
hashcat -m 1600 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

MySQL 4.1 / 5.x
Mode: 300
hashcat -m 300 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

MySQL323
Mode: 200
hashcat -m 200 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

MSSQL 2005
Mode: 131
hashcat -m 131 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

MSSQL 2012 / 2014
Mode: 1731
hashcat -m 1731 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Oracle 11g
Mode: 112
hashcat -m 112 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Oracle 12c
Mode: 12300
hashcat -m 12300 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

WPA/WPA2
Mode: 22000
hashcat -m 22000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

7-Zip
Mode: 11600
hashcat -m 11600 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

ZIP
Mode: 13600
hashcat -m 13600 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

RAR3
Mode: 12500
hashcat -m 12500 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

RAR5
Mode: 13000
hashcat -m 13000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

PDF 1.4 - 1.6
Mode: 10500
hashcat -m 10500 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

PDF 1.7 Level 3
Mode: 10700
hashcat -m 10700 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

KeePass
Mode: 13400
hashcat -m 13400 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Android FDE
Mode: 8800
hashcat -m 8800 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

Android Backup
Mode: 18900
hashcat -m 18900 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

====================================
USEFUL COMMANDS
====================================

Identify Hash:
hashid hash.txt

Show Cracked Passwords:
hashcat -m <mode> hashes.txt --show

Restore Previous Session:
hashcat --restore

Status:
hashcat --status

Benchmark:
hashcat -b

Dictionary + Rules:
hashcat -m <mode> -a 0 hashes.txt /usr/share/wordlists/rockyou.txt /usr/share/hashcat/rules/best64.rule

Brute Force:
hashcat -m <mode> -a 3 hashes.txt ?a?a?a?a?a?a

Mask Attack (8 digits):
hashcat -m <mode> -a 3 hashes.txt ?d?d?d?d?d?d?d?d
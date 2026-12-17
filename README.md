# Enumeration
I completed 10 challenges from Section A, Section B and Section C. Each challenge has the command, the steps, my screenshot, my result and a short explanation.

| Field | Detail |
|---|---|
| Name | Alia Mardhiah binti Osmera|
| Class | B01-L01 |
| Course | IKB21403 Vulnerability Analysis |
| Topic | Chapter 5 Enumeration |

---

## Table of Contents

1. Lab Setup
2. Challenges Completed
3. Section A Basic Enumeration
4. Section B Intermediate Enumeration
5. Section C Advanced Enumeration
6. Summary of Findings
7. Conclusion
8. Ethical Statement

---

## 1. Lab Setup

### Machines

| Role | System | Tools used |
|---|---|---|
| Attacker | Windows 10 virtual machine | Command Prompt, Zenmap, Nmap, Ncat, Wireshark, FTP client |
| Victim | Metasploitable 2 virtual machine | Default services, no changes made |

### Network

Both machines run on the same host-only or NAT network inside VirtualBox or VMware. The target machine is never connected to the real internet.

| Item | Value |
|---|---|
| Attacker IP | Add your attacker IP here |
| Victim IP, shown as TARGET_IP below | Add your Metasploitable IP here |

### Steps to prepare

1. Start Metasploitable 2 and log in with the username msfadmin and the password msfadmin.
2. Run `ifconfig` on the victim and write down the IP address.
3. Start the Windows machine and open Command Prompt as administrator.
4. Open Zenmap and run `nmap -sn 192.168.x.0/24`, using your own network range, to confirm the victim is online.

<img src="screenshots/00_setup.png" width="700">

---

## 2. Challenges Completed

| No | Challenge | Section |
|---|---|---|
| 1 | NetBIOS Enumeration | A |
| 2 | Fast Nmap Scan | A |
| 5 | TTL OS Fingerprinting | A |
| 9 | FTP Banner | A |
| 10 | Anonymous FTP Login | A |
| 11 | SMB NSE Enumeration | B |
| 16 | Version Detection | B |
| 17 | OS Detection | B |
| 24 | Wireshark OS Detection | C |
| 29 | SMTP Enumeration via Nmap | C |

---

# 3. Section A: Basic Enumeration

## Challenge 1: NetBIOS Enumeration

**Objective**
Find the NetBIOS names and services that the target shares on the network.

**Command**

```
nbtstat -a TARGET_IP
```

**Steps**
1. Open Command Prompt on the Windows machine.
2. Run the command with the victim IP.
3. Read the NetBIOS name table.

**Expected result**
The table should show the hostname, the workgroup name and service codes such as 00, 03 and 20.

**Screenshot**

<img src="screenshots/c01_nbtstat.png" width="700">

**My result**
Write the hostname, workgroup and codes that you saw.

**Explanation**
The code 00 shows the hostname or the workgroup. The code 20 means the file server service is active, so SMB sharing is turned on. An attacker can use this to learn the machine name and to find file sharing services.

**How to reduce the risk**
Turn off NetBIOS over TCP/IP when it is not needed and block ports 137 to 139 at the firewall.

---

## Challenge 2: Fast Nmap Scan

**Objective**
Find the most common open ports on the target quickly.

**Command**

```
nmap -F TARGET_IP
```

**Steps**
1. Open Zenmap.
2. Type the victim IP in the Target box.
3. Type the command in the Command box and press Scan.
4. Copy the open ports into the table below.

**Expected result**
Many open ports, such as 21, 22, 23, 25, 53, 80, 139, 445 and 3306.

**Screenshot**

<img src="screenshots/c02_nmap_fast.png" width="700">

**My result**

| Port | State | Service |
|---|---|---|
| Add port | open | Add service |

**Explanation**
The fast scan only checks the 100 most common ports, so it is quick but not complete. Every open port is a possible way in, so a long list means a large attack surface.

**How to reduce the risk**
Close services that are not needed and use a firewall to allow only the ports that the system really requires.

---

## Challenge 5: TTL OS Fingerprinting

**Objective**
Guess the operating system of the target from the TTL value in a ping reply.

**Command**

```
ping TARGET_IP
```

**Steps**
1. Run the ping command from Command Prompt.
2. Read the TTL value in each reply.
3. Compare it with the TTL table from the lab sheet.

| TTL | Likely system |
|---|---|
| 64 | Linux or Unix |
| 128 | Windows |
| 255 | Cisco or BSD |

**Expected result**
A TTL of 64, which points to Linux.

**Screenshot**

<img src="screenshots/c05_ping_ttl.png" width="700">

**My result**
Write the TTL value you saw and your OS guess.

**Explanation**
Each operating system starts packets with a different TTL. The value goes down by one at every router, so a small drop from 64 still points to Linux. This method is only a guess because the TTL can be changed.

**How to reduce the risk**
Block or limit ICMP replies and change the default TTL on sensitive systems.

---

## Challenge 9: FTP Banner

**Objective**
Read the FTP banner and note the software version.

**Command**

```
ncat TARGET_IP 21
```

**Steps**
1. Run the command in Command Prompt.
2. Read the first line that the server sends.
3. Write down the software name and the version number.
4. Press Ctrl and C to leave.

**Expected result**
A banner that shows vsFTPd 2.3.4.

**Screenshot**

<img src="screenshots/c09_ftp_banner.png" width="700">

**My result**
Write the full banner line and the version.

**Explanation**
Banners tell attackers the exact software version. They can then search public vulnerability lists for that version. Version 2.3.4 of vsFTPd is well known for a backdoor problem, so this finding is serious.

**How to reduce the risk**
Update the FTP software and hide or change the banner text.

---

## Challenge 10: Anonymous FTP Login

**Objective**
Check if the FTP server allows login without a real account.

**Command**

```
ftp TARGET_IP
```

**Steps**
1. Run the command.
2. Enter anonymous as the username.
3. Enter any text as the password.
4. If the login works, type `dir` to list the folders.
5. Type `bye` to leave.

**Expected result**
The login succeeds and the server shows a readable folder, which may be empty.

**Screenshot**

<img src="screenshots/c10_ftp_anonymous.png" width="700">

**My result**
Write if the login worked and what folders you saw.

**Explanation**
Anonymous login lets anyone read files without an account. Even an empty folder is a finding, because it shows that the server accepts unknown users.

**How to reduce the risk**
Turn off anonymous login in the FTP settings and use real accounts with strong passwords.

---

# 4. Section B: Intermediate Enumeration

## Challenge 11: SMB NSE Enumeration

**Objective**
Use Nmap scripts to learn the OS details and the user list from the SMB service.

**Commands**

```
nmap --script smb-os-discovery -p445 TARGET_IP
nmap --script smb-enum-users -p445 TARGET_IP
```

**Steps**
1. Run the first command and note the OS, Samba version, computer name and workgroup.
2. Run the second command and note any usernames.

**Expected result**
Samba and Linux details, the workgroup name and possibly a list of users.

**Screenshot**

<img src="screenshots/c11_smb_nse.png" width="700">

**My result**
Write the OS details and the usernames you found. If no users appear, write that result honestly.

**Explanation**
Valid usernames are the first thing an attacker needs for password guessing. The OS and Samba version also help the attacker pick a matching exploit.

**How to reduce the risk**
Block null sessions, restrict port 445 to trusted machines and keep Samba updated.

---

## Challenge 16: Version Detection

**Objective**
Find the software versions of all open services.

**Command**

```
nmap -sV TARGET_IP
```

**Steps**
1. Run the command in Zenmap or Command Prompt. It can take a few minutes.
2. Copy the results into the table below.

**Expected result**
Versions for services such as FTP, SSH, Telnet, SMTP, HTTP, Samba, MySQL and PostgreSQL.

**Screenshot**

<img src="screenshots/c16_version_detection.png" width="700">

**My result**

| Port | Service | Version |
|---|---|---|
| Add port | Add service | Add version |

**Explanation**
Old versions are easy to match with public vulnerability databases. This table becomes the main list of targets for the next lab stage.

**How to reduce the risk**
Patch and update all services and remove software that is no longer needed.

---

## Challenge 17: OS Detection

**Objective**
Let Nmap guess the operating system of the target.

**Command**

```
nmap -O TARGET_IP
```

**Steps**
1. Run the command with administrator rights.
2. Note the OS guess and the accuracy percentage.
3. Compare the result with the TTL from Challenge 5.

**Expected result**
A Linux 2.6.x guess.

**Screenshot**

<img src="screenshots/c17_os_detection.png" width="700">

**My result**
Write the OS guess and the accuracy.

**Explanation**
Nmap compares how the target answers special packets with a database of known systems. The result agrees with the TTL method, which makes the finding stronger.

**How to reduce the risk**
Use a firewall to hide how the system answers probes and keep the OS updated.

---

# 5. Section C: Advanced Enumeration

## Challenge 24: Wireshark OS Detection

**Objective**
Use packet details to fingerprint the target operating system.

**Command used to create traffic**

```
nmap -sS TARGET_IP
```

**Wireshark filter**

```
tcp.flags.syn==1 && tcp.flags.ack==1
```

**Steps**
1. Open Wireshark and start capturing on the lab network adapter.
2. Run the Nmap command in Command Prompt.
3. Stop the capture when the scan ends.
4. Type the filter in the filter bar and press Enter.
5. Click one packet that comes from the target.
6. Open the IP section to read the TTL and the TCP section to read the window size.

**Expected result**
A TTL of 64 and a window size near 5840, which suggest an older Linux kernel.

**Screenshot**

<img src="screenshots/c24_wireshark.png" width="700">

**My result**
Write the TTL, the window size and your OS guess.

**Explanation**
Each operating system builds packets in its own way. The TTL and the window size together make a fingerprint. This is a passive way to confirm the earlier Nmap results.

**How to reduce the risk**
Use a firewall or a proxy that rewrites packet values so the system is harder to identify.

---

## Challenge 29: SMTP Enumeration via Nmap

**Objective**
Check if the mail server leaks usernames or allows open relay.

**Commands**

```
nmap -p25 --script=smtp-enum-users TARGET_IP
nmap -p25 --script=smtp-open-relay TARGET_IP
```

**Steps**
1. Run the first command and note any usernames.
2. Run the second command and note the relay result.

**Expected result**
A list of valid users if the server is weak, and a clear open relay result.

**Screenshot**

<img src="screenshots/c29_smtp_nmap.png" width="700">

**My result**
Write the usernames and the relay result. If a script finds nothing, write that and explain what a vulnerable server would show.

**Explanation**
A weak mail server confirms which accounts exist. An open relay lets attackers send spam or phishing mail through the server.

**How to reduce the risk**
Turn off the VRFY and EXPN commands and allow relay only for trusted users.

---

# 6. Summary of Findings

| No | Challenge | Main finding |
|---|---|---|
| 1 | NetBIOS Enumeration | Add finding |
| 2 | Fast Nmap Scan | Add finding |
| 5 | TTL OS Fingerprinting | Add finding |
| 9 | FTP Banner | Add finding |
| 10 | Anonymous FTP Login | Add finding |
| 11 | SMB NSE Enumeration | Add finding |
| 16 | Version Detection | Add finding |
| 17 | OS Detection | Add finding |
| 24 | Wireshark OS Detection | Add finding |
| 29 | SMTP Enumeration via Nmap | Add finding |

---

## 7. Conclusion

Write three to five sentences in your own words. Mention what the enumeration showed about the target, which finding was the most serious, and what you learned about how attackers build attack paths from simple information.

---

## 8. Ethical Statement

All scans in this report were done on my own virtual lab machines. No real systems or networks were tested.

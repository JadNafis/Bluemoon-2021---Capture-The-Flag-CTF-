# BlueMoon: 2021 - Capture The Flag (CTF) 

A comprehensive technical write-up detailing the enumeration, vulnerability discovery, and privilege escalation process for the **BlueMoon: 2021** boot2root machine.

---

## Lab Environment & Objectives
* **Target Machine:** BlueMoon (Debian 10)
* **Target IP:** `192.168.56.102`
* **Attacker OS:** Kali Linux
* **Objective:** Enumerate active services, discover hidden web directories, obtain initial execution access, and escalate privileges to root to capture the flag.

---


## Penetration Testing Methodology

This assessment followed a structured six-phase boot2root penetration testing methodology:

1. **Host Discovery (Reconnaissance):** Identify live hosts on the `192.168.56.0/24` subnet and confirm the target IP (`192.168.56.102`).
2. **Port & Service Scanning:** Enumerate open TCP ports, running services, and version banners using Nmap (`-sC -sV`).
3. **Service & Web Enumeration:** Brute-force hidden web paths with Gobuster, inspect HTML source code and web pages for clues, and retrieve exposed credential files (`information.txt` and `p_lists.txt`) from FTP.
4. **Exploitation & Initial Access:** Perform a targeted SSH credential attack using Hydra against user `robin` and establish an interactive SSH shell.
5. **Privilege Escalation:** Enumerate local `sudo` permissions (`sudo -l`) to pivot from `robin` to `jerry` via `feedback.sh`, then abuse `jerry`'s `docker` group membership with an Alpine container and `chroot` to escalate to `root`.
6. **Post-Exploitation & Proof of Compromise:** Verify `uid=0(root)` privileges (`id`) and capture `/root/root.txt`.

---

## Reconnaissance / Host Discovery

## 1. Finding Target IP

- **Command/Action:** Scanned the local host-only subnet (`192.168.56.0/24`) from Kali Linux to identify active hosts and locate the BlueMoon target machine on the network.

<img width="650" height="191" alt="Screenshot 2026-11-04 121729" src="https://github.com/user-attachments/assets/517f6409-24c6-4105-b7ac-f38d607488e8" />

- **Findings:** Confirmed the active target IP address as **`192.168.56.102`** 
- **Significance:** Locking in `192.168.56.102` ensures all subsequent Nmap, Gobuster, FTP, and SSH actions target the correct machine.

---

## Port & Service Scanning

## 2. Nmap Scan

- **Command/Action:** Ran Nmap with `-sC` (default NSE scripts) and `-sV` (service and version detection) against `192.168.56.102` to discover open TCP ports and service banners.

```
nmap -sC -sV 192.168.56.102
```

<img width="770" height="356" alt="Screenshot 2026-11-04 122012" src="https://github.com/user-attachments/assets/d8864cff-c93b-453f-add8-2824feb9aa82" />

- **Findings:** Identified open ports and running services on 192.168.56.102.
- **Significance:** Mapping active services highlights HTTP (80) for web/directory enumeration, FTP (21) for exposed files, and SSH (22) for remote shell access once credentials are found.

---

## Service & Web Enumeration

## 3. Enumeration

- **Command/Action:** Ran Gobuster in dir mode against http://192.168.56.102 using /usr/share/wordlists/dirb/common.txt to uncover hidden web directories and files.

```
gobuster dir -u http://192.168.56.102 -w /usr/share/wordlists/dirb/common.txt
```
<img width="695" height="417" alt="Screenshot 2026-11-04 122356" src="https://github.com/user-attachments/assets/40c207c2-2500-4b54-bc20-460bf1c97657" />

- **Findings:** Discovered accessible directories/paths on http://192.168.56.102
- **Significance:** These discovered paths reveal entry points and additional pages on the web application that are not immediately obvious from the default root page.

---

## 4. Game Begins

- **Command/Action:** Navigated to http://192.168.56.102 in Firefox to inspect the initial web interface and challenge prompt http://192.168.56.102

Upon visiting the page in Firefox, a message indicating the start of the challenge was displayed.

<img width="913" height="782" alt="Screenshot 2026-11-04 122544" src="https://github.com/user-attachments/assets/dffa1266-5ffe-45c3-b7a9-e8b8924f3a6b" />

- **Findings:** The landing page displayed the challenge start message (Are You Ready to Play with Me......!).
- **Significance:** Confirms the web application is live and serves as a starting point for inspecting source code and navigating to challenge pages.

---

## 5. Source Code Inspection

- **Command/Action:** Viewed the page source code in the browser (Ctrl+U / Developer Tools) to check for HTML comments, hidden clues, scripts, or references to other resources.

<img width="877" height="405" alt="Screenshot 2026-11-04 122814" src="https://github.com/user-attachments/assets/9637e25a-678f-4124-97ff-bd6f7a5229f7" />


- **Findings:** This revealed useful hints that guided further exploitation.
- **Significance:** Significance: Exposes author hints embedded in the HTML source that guide further enumeration instead of guessing paths randomly.

---

## 6. Bluemoon Page

- **Command/Action:** Accessed the Bluemoon page in the web application and examined its text, clues, and links.

<img width="910" height="862" alt="Screenshot 2026-11-04 124153" src="https://github.com/user-attachments/assets/81cae811-bc2c-4d99-b7b1-d07ec2e87be0" />

- **Findings:** This page provided additional context for the challenge.
- **Significance:** Significance: Connects the web clues directly to FTP enumeration and credential discovery on the target host.

---

## 7. FTP Enumeration

- **Command/Action:** Connected to the FTP service on 192.168.56.102

Inside the FTP server, two files were discovered:
- `information.txt`
- `p_lists.txt`

These files were retrieved and examined using the `cat` command.

<img width="682" height="292" alt="Screenshot 2026-11-04 160447" src="https://github.com/user-attachments/assets/2ac89cd6-2b34-4d75-8ab8-f35b510921d3" />

From these files:
- `information.txt` revealed the username
- `p_lists.txt` contained a list of possible passwords

- **Findings:** Accessed the FTP server and found two files: information.txt and p_lists.txt.
- **Significance:** Retrieving these files from FTP supplies account/user clues (information.txt) and candidate passwords (p_lists.txt) needed for authentication testing.

---

## 8. Username Discovery

- **Command/Action:** Inspected the contents of information.txt using cat to identify a valid account username.


<img width="857" height="135" alt="Screenshot 2026-11-04 160959" src="https://github.com/user-attachments/assets/02cf88c0-bc1b-4dba-b62e-ec8450f695ab" />


- **Findings:** Identified the username robin
- **Significance:** Having a confirmed username (robin) allows focused password testing against a real user account.

---

## 9. Credential Discovery

- **Command/Action:** Examined p_lists.txt using cat to review the candidate passwords available for brute-force testing.

During enumeration, a password list was discovered that contained possible credentials.

This information was used to attempt authentication on the system.

<img width="805" height="560" alt="Screenshot 2026-11-04 161125" src="https://github.com/user-attachments/assets/44d6aa71-0b0d-4cb0-b9e0-125bdfa88fda" />

- **Findings:** Confirmed p_lists.txt contains candidate passwords
- **Significance:** Provides a targeted password list to pair with username robin against the open SSH service on port 22


---

## Exploitation / Initial Access

## 10. Test the Password using Hydra
 
- **Command/Action:** Ran Hydra against SSH (ssh://192.168.56.102, port 22) with username robin, password list p_lists.txt, and 4 parallel threads (-t 4)

```
hydra -l robin -P p_lists.txt -t 4 ssh://192.168.56.102
```
<img width="867" height="352" alt="Screenshot 2026-11-04 161555" src="https://github.com/user-attachments/assets/dd23642e-6659-4038-adbd-1b3a194c3b01" />

- **Findings:** Targeted SSH (port 22) because SSH was open on the target and we had a valid username (robin) plus a candidate wordlist (p_lists.txt), successfully finding the valid password
- **Significance:** Recovers working SSH credentials for robin, enabling remote shell access to the machine.

---


## 11. Log in as Robin

- **Command/Action:** Connected over SSH to 192.168.56.102 as robin using the discovered password and verified the shell identity with whoami and id.

Using the discovered credentials, access to the system was obtained as the user **robin**.

<img width="647" height="267" alt="image" src="https://github.com/user-attachments/assets/3094dce1-8456-450a-a0fe-56d8d13bb473" />

- **Findings:** Confirmed interactive shell access as user robin.
- **Significance:** Establishes an initial foothold on BlueMoon so local privilege escalation checks (sudo -l, file/group inspection) can be performed.


---

## Privilege Escalation

## 12. Privilege Escalation to Jerry

- **Command/Action:** Checked sudo permissions (sudo -l) and executed /home/robin/project/feedback.sh as user jerry (sudo -u jerry /home/robin/project/feedback.sh).

Further analysis revealed a script (`feedback.sh`) that could be executed with elevated permissions.

```
sudo -u jerry /home/robin/project/feedback.sh
```

This allowed command execution as the user **jerry**.

<img width="837" height="250" alt="image" src="https://github.com/user-attachments/assets/10723419-84dd-406c-a1b2-00a0732a1b52" />

- **Findings:** Verified robin could run /home/robin/project/feedback.sh as jerry and obtained command/shell execution as jerry
- **Significance:**  Pivoting to jerry allows checking jerry's privileges and group memberships, revealing access to the docker group.


---

## 13. Docker Privilege Escalation

- **Command/Action:** Checked jerry's groups (id / groups), confirmed membership in the docker group, and ran an Alpine container mounting the host root filesystem (/) at /mnt with chroot /mnt sh.

The user **jerry** was found to belong to the **docker group**, which allows interaction with Docker containers.

```
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

This command mounts the host filesystem into the container.

<img width="903" height="152" alt="image" src="https://github.com/user-attachments/assets/e71da216-df25-4a4f-9717-2c03c94210b5" />

- **Findings:** Confirmed jerry belongs to the docker group and entered a chroot shell on /mnt with root access to the host filesystem.
- **Significance:** Mounting / inside a container under docker group access bypasses normal user restrictions and grants full host-level root control.


---

## Post-Exploitation / Proof of Compromise

## 14. Root Flag

- **Command/Action:** Verified root identity using id and read /root/root.txt inside the escalated shell.

Finally, the root flag was retrieved:

```
cat root.txt
```

<img width="907" height="872" alt="Screenshot 2026-11-04 152942" src="https://github.com/user-attachments/assets/d5c3474e-c587-4a85-84f4-59d782a2314b" />

- **Findings:** Confirmed uid=0(root) and retrieved the root flag.
- **Significance:** Proves full root compromise and completes the BlueMoon: 2021 boot2root challenge.


This confirms **full root access** to the machine.

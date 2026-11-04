# BlueMoon: 2021 - Capture The Flag (CTF) 

A comprehensive technical write-up detailing the enumeration, vulnerability discovery, and privilege escalation process for the **BlueMoon: 2021** boot2root machine.

---

## Lab Environment & Objectives
* **Target Machine:** BlueMoon (Debian 10)
* **Target IP:** `192.168.56.102`
* **Attacker OS:** Kali Linux
* **Objective:** Enumerate active services, discover hidden web directories, obtain initial execution access, and escalate privileges to root to capture the flag.

---

## 1. Finding Target IP

The first step was to identify the target machine on the network.

<img width="650" height="191" alt="Screenshot 2026-11-04 121729" src="https://github.com/user-attachments/assets/517f6409-24c6-4105-b7ac-f38d607488e8" />


This revealed the IP address of the Bluemoon machine.

---

## 2. Nmap Scan

A network scan was performed using Nmap to identify open ports and services.

```
nmap -sC -sV 192.168.56.101
```

<img width="770" height="356" alt="Screenshot 2026-11-04 122012" src="https://github.com/user-attachments/assets/d8864cff-c93b-453f-add8-2824feb9aa82" />

This provided useful information about available services for further enumeration.

---

## 3. Enumeration

Initial enumeration of the web server was performed using Gobuster to discover hidden directories.

```
gobuster dir -u http://192.168.56.101 -w /usr/share/wordlists/dirb/common.txt
```
<img width="695" height="417" alt="Screenshot 2026-11-04 122356" src="https://github.com/user-attachments/assets/40c207c2-2500-4b54-bc20-460bf1c97657" />

This revealed several directories that could contain useful information for further exploitation.

---

## 4. Game Begins

The target web application was accessed using a browser:

http://192.168.56.102

Upon visiting the page in Firefox, a message indicating the start of the challenge was displayed.

<img width="913" height="782" alt="Screenshot 2026-11-04 122544" src="https://github.com/user-attachments/assets/dffa1266-5ffe-45c3-b7a9-e8b8924f3a6b" />

This confirmed that the web application is the primary entry point and further analysis was required.

---

## 5. Source Code Inspection

The page source code was inspected to uncover hidden information.

<img width="877" height="405" alt="Screenshot 2026-11-04 122814" src="https://github.com/user-attachments/assets/9637e25a-678f-4124-97ff-bd6f7a5229f7" />


This revealed useful hints that guided further exploitation.

---

## 6. Bluemoon Page

Further navigation led to the Bluemoon page.

<img width="910" height="862" alt="Screenshot 2026-11-04 124153" src="https://github.com/user-attachments/assets/81cae811-bc2c-4d99-b7b1-d07ec2e87be0" />

This page provided additional context for the challenge.

---

## 7. FTP Enumeration

During further enumeration, the FTP service was accessed to look for useful files.

Inside the FTP server, two files were discovered:
- `information.txt`
- `p_lists.txt`

These files were retrieved and examined using the `cat` command.

<img width="682" height="292" alt="Screenshot 2026-11-04 160447" src="https://github.com/user-attachments/assets/2ac89cd6-2b34-4d75-8ab8-f35b510921d3" />

From these files:
- `information.txt` revealed the username
- `p_lists.txt` contained a list of possible passwords

This information was used for authentication attempts in the next steps.

---

## 8. Username Discovery

From the FTP files, a valid username was identified: **robin**.

<img width="857" height="135" alt="Screenshot 2026-11-04 160959" src="https://github.com/user-attachments/assets/02cf88c0-bc1b-4dba-b62e-ec8450f695ab" />


This username was later used together with the password list for login attempts.

---

## 9. Credential Discovery

During enumeration, a password list was discovered that contained possible credentials.

This information was used to attempt authentication on the system.

<img width="805" height="560" alt="Screenshot 2026-11-04 161125" src="https://github.com/user-attachments/assets/44d6aa71-0b0d-4cb0-b9e0-125bdfa88fda" />


---
## 10. Test the Password using Hydra
 
Using the username discovered in 'information.txt' and the potential password list extracted from 'p_lists.txt', we performed targeted authentication against the HTTP login endpoint.

```
hydra -l robin -P p_lists.txt -t 4 ssh://192.168.56.102
```
<img width="867" height="352" alt="Screenshot 2026-11-04 161555" src="https://github.com/user-attachments/assets/dd23642e-6659-4038-adbd-1b3a194c3b01" />


## 11. Login as Robin

Using the discovered credentials, access to the system was obtained as the user **robin**.

<img width="647" height="267" alt="image" src="https://github.com/user-attachments/assets/3094dce1-8456-450a-a0fe-56d8d13bb473" />


---

## 12. Privilege Escalation to Jerry

Further analysis revealed a script (`feedback.sh`) that could be executed with elevated permissions.

```
sudo -u jerry /home/robin/project/feedback.sh
```

This allowed command execution as the user **jerry**.

<img width="837" height="250" alt="image" src="https://github.com/user-attachments/assets/10723419-84dd-406c-a1b2-00a0732a1b52" />


---

## 13. Docker Privilege Escalation

The user **jerry** was found to belong to the **docker group**, which allows interaction with Docker containers.

```
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

This command mounts the host filesystem into the container.

<img width="903" height="152" alt="image" src="https://github.com/user-attachments/assets/e71da216-df25-4a4f-9717-2c03c94210b5" />


---


## 14. Root Flag

Finally, the root flag was retrieved:

```
cat root.txt
```

<img width="907" height="872" alt="Screenshot 2026-11-04 152942" src="https://github.com/user-attachments/assets/d5c3474e-c587-4a85-84f4-59d782a2314b" />



This confirms **full root access** to the machine.

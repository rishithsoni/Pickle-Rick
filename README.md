# 🥒 Pickle Rick - TryHackMe Walkthrough

## 🚩 Mission 

Rick has turned himself into a pickle! I exploited his web server to find three secret ingredients for his transformation potion.

> [!IMPORTANT]
> **Disclaimer:** The IP address used in this walkthrough (`10.48.174.173`) is a temporary internal IP assigned by TryHackMe. It is not a public-facing IP and is for educational purposes only.
---

## 🔍 Phase 1: Reconnaissance
### Nmap Scan
I started by scanning the target to find open services.

<img width="791" height="338" alt="Screenshot 2026-01-09 162944" src="https://github.com/user-attachments/assets/1583aa06-fc04-4318-a5a6-e3dbf520d877" />

Command: `nmap -sC -sV <target.ip>`
- Port 80: Apache Web Server (The entry point)
- Port 22: SSH (Remote access)

Web Enumeration
- Source Code: I found a hidden username `R1ckRul3s` in a comment at the bottom of the HTML.
- Robots.txt: Checking `http://10.48.174.173/robots.txt` revealed a string: `WubbaLubbaDubDub`.

---


Now go to http://<target.ip>

<img width="1917" height="927" alt="Screenshot 2026-01-09 155751" src="https://github.com/user-attachments/assets/93266a23-4d36-4436-894e-dc6ac772403f" />


and then right click and click view page source 
<img width="1916" height="926" alt="Screenshot 2026-01-09 155920" src="https://github.com/user-attachments/assets/90a0c0ec-59c2-44ef-938e-59ac9ccea204" />

**FINALLY** You found username : **********

<img width="1912" height="897" alt="Screenshot 2026-01-09 155956" src="https://github.com/user-attachments/assets/71b876c9-04aa-4288-afec-f6453350b6d1" />

Now to get password go to:

<img width="1847" height="393" alt="Screenshot 2026-01-09 160140" src="https://github.com/user-attachments/assets/dd95fbad-a8ae-4aac-84db-65915c475159" />


🚪 Phase 2: Exploitation


I logged in at `/login.php` using the discovered credentials. This gave me access to a **Command Panel**.

<img width="1882" height="391" alt="Screenshot 2026-01-09 160230" src="https://github.com/user-attachments/assets/ddcf5b70-8054-4518-8437-0daf5e134cb6" />

 use ls -la

<img width="1742" height="467" alt="Screenshot 2026-01-09 160332" src="https://github.com/user-attachments/assets/3aa71695-9c7f-496a-9387-546c7364c773" />

you get a .txt file: s***************.txt

<img width="1681" height="548" alt="Screenshot 2026-01-09 160433" src="https://github.com/user-attachments/assets/0e5bd1d9-33a7-4ad9-930f-111475c8efe7" />

 
### Bypassing Restrictions
The `cat` command was disabled. To read the first ingredient, I used:
`less Sup3rS3cretPickl3Ingred.txt`

**Ingredient #1:** ***********


---

## 👑 Phase 3: Privilege Escalation
I checked my permissions with `sudo -l` and found I had full NOPASSWD access.

1. **Second Ingredient:** Located in `/home/rick/second ingredients`.
2. **Final Ingredient:** Found in the root directory using `sudo ls /root`.

**Ingredient #2:** **********
**Ingredient #3:** **********

---
🚀 **Room 100% Completed!**

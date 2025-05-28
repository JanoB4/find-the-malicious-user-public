# Find the Malicious User

Download the following [Ubuntu Server virtual machine](https://storage.googleapis.com/breathecode/virtualbox/Ubuntu-Server-Find-Malicious-User.ova) and run it in VirtualBox on your computer.

You have just joined the cybersecurity team at 4Geeks Academy. The team is currently setting up a web server with Ubuntu for the E-Learning platform. This team consists of:

1. Alejandro
2. Daniela
3. Vanessa
4. Chema
5. Analista (You)

Your username and password are:

```bash
username: analista
password: analista
```

This lab simulates a realistic scenario where you must audit the security of a shared Linux environment. The goal is not to exploit vulnerabilities or analyze system logs. All analysis is based on **exploring the file system and interpreting evidence accessible as a regular user**.

## Your Mission

1. **Explore directories and files accessible from your account.** Use basic commands like `ls`, `cat`, `cd`, `less`, and `unzip`.

2. **Read content that reveals malicious intent or misuse of privileges.** Some users have left clues that can be read by others.

3. **Detect misconfigured permissions.** For example: personal files visible to everyone, or users storing sensitive information without proper encryption.

4. **Propose and apply corrective solutions.** Once you identify the malicious user, use `sudo` to:
    - Revoke privileges  
    - Delete confidential files  
    - Restore system security

> ⚠️ The goal is **not to hack the system**, but to detect misuse of permissions within a poorly configured shared environment.

## 💡 HELP

- The Ubuntu machine we have designed does not have a graphical interface, as the goal is for you to practice both your command-line skills and your ability to detect insecure configurations.
- All necessary clues are found **within the file system**, especially in users' home directories.
- Some files are protected by passwords and `.zip` encryption. Pay attention to usernames and surnames that might help you gain access.
- The main directory structure where you will be actively investigating is as follows:

```bash
|- home
     |-alejandro
     |-analista
     |-chema
     |-daniela
     |-vanessa
     |-vboxuser
```
- Your starting point for investigation will be `./home`.

> When you log in, you will be located in the `/home/analista` directory.

## ⚠️ Pedagogical Warning

We remind you again that the objective of this lab is to develop critical thinking and good auditing practices in shared environments. It is not necessary to escalate to root, access logs, or modify system files beyond what is strictly necessary.

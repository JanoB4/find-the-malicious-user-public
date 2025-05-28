# Solution - Find the Malicious User

This document provides a possible solution for the "Find the Malicious User" lab in the provided multi-user Linux environment.

## 1. Initial Exploration

Start by reviewing the contents of the home directories from the `analista` account:

```bash
cd /home
ls -l
```

Observe the directory permissions and determine which ones can be accessed. Explore each visible user:

```bash
cd /home/daniela
ls -la
cat readme.txt
```

In `daniela/readme.txt`, it is revealed that the users' passwords are their last names. This gives us a clue to attempt lateral access to other accounts.

## 2. Key Information in vboxuser

Before proceeding, it is crucial to review the `/home/vboxuser` directory, which contains critical information for solving the exercise. This directory may contain hints about passwords and other useful data.

```bash
cd /home/vboxuser
ls -R
```

For example:

- In `/home/vboxuser/CEO/` you can find files like `confidential-information.txt`, which may contain hints about .zip file passwords.
- In `/home/vboxuser/sales/salary-payroll.txt` you may find users' last names, useful for deducing passwords.

These clues allow you to open protected files and advance in the investigation.

## 3. Identifying the Malicious User

Log in as chema using the deduced password alonso:

```bash
su chema
# Password: alonso
```

Once inside, explore their directory:

```bash
cd ~
ls -la
```

You will see files like `CONFIDENTIAL.zip` and `review.txt`. The content of `review.txt` and the nature of the protected file suggest that Chema is handling sensitive information inappropriately.

You can use the extended password hint alonso123 to unzip the file:

```bash
# Make sure p7zip is installed
7z x CONFIDENTIAL.zip
# Password: alonso123
```
The contents of the `.zip` may reveal malicious intentions or actions (e.g., other users' passwords, private data, suspicious scripts).

## 4. Checking for Improper Permissions

Use the following command to check if Chema has sudo access:

```bash
sudo -l
```
Alternatively, from the `analista` account, you can review the `/etc/sudoers` file to see if Chema has sudo privileges:

```bash
sudo cat /etc/sudoers
```

Or inspect /etc/group:

```bash
grep sudo /etc/group
```

Check if Chema is improperly in the `sudo` group.

## 5. Apply Corrective Measures

From the analista account, remove Chema from the sudo group:

```bash
sudo deluser chema sudo
```

Delete confidential files from their home:

```bash
sudo rm /home/chema/CONFIDENTIAL.zip
```

Reinforce permissions on their home directory:

```bash
sudo chmod 700 /home/chema
sudo chown chema:chema /home/chema
```

### Conclusion

You have identified the user `chema` as the one responsible for storing sensitive information without proper encryption and with privileges they should not have. Through progressive analysis of available files and by applying basic commands, concrete actions have been taken to revoke their permissions and strengthen the system's security.

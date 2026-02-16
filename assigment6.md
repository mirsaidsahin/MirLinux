# Assignment 6: Linux Package Management with APT

## Part 1: Understanding APT & System Updates

### 1. Check System’s APT Version
Command:

apt --version
### 2. Update Package List
Command:

Bash
sudo apt update
![](part11.png)
Why is this step important?

It refreshes the local cache of available packages and versions (metadata only). It ensures the system knows about the latest available software but does not install anything yet.
![](part12.png)

### 3. Upgrade Installed Packages
Command:

Bash
sudo apt upgrade -y
Question: What is the difference between update and upgrade?
Answer:

update: Refreshes the local cache of available packages and versions. It does not change any installed software.

upgrade: Actually downloads and installs newer versions of the packages currently installed on the system, based on the list refreshed by the update command.

### 4. View Pending Updates
Command:

Bash
apt list --upgradable
## Part 2: Installing & Managing Packages
### 1. Search for a Package
Command:

Bash
apt search image editor
Selected Package: GIMP
![](part21.png)

### 2. View Package Details
Command:

Bash
apt show gimp
### 3. Install the Package
Command:

Bash
sudo apt install gimp -y
![](part22.png)

### 4. Check Installed Package Version
Command:

Bash
apt list --installed | grep gimp
## Part 3: Removing & Cleaning Packages
### 1. Uninstall the Package
Command:

Bash
sudo apt remove gimp -y
Question: Is the package fully removed?
Answer:

No. The binaries are removed, but the configuration files are often left behind in /etc/.

### 2. Remove Configuration Files (Purge)
Command:

Bash
sudo apt purge gimp -y
Question: What is the difference between remove and purge?
Answer:

remove: Uninstalls the package binaries but keeps the configuration files.

purge: Uninstalls the package binaries and deletes all associated configuration files for a clean removal.
![](part3.png)

### 3. Clear Unnecessary Dependencies
Command:

Bash
sudo apt autoremove -y
Question: Why is this step important?
Answer:

When a package is installed, it installs dependencies. When the main package is removed, these dependencies become "orphaned". This step removes them to free up disk space.

### 4. Clean Downloaded Package Files
Command:

Bash
sudo apt clean
Question: What does this command do?
Answer:

It clears the local repository of retrieved package files (.deb files) from /var/cache/apt/archives/. This frees up disk space.

## Part 4: Managing Repositories & Troubleshooting
### 1. List All APT Repositories
Command:

Bash
cat /etc/apt/sources.list
Question: What do you notice in this file?
Answer:

The file contains a list of URLs. Each line starts with deb or deb-src, followed by the URL, the distribution codename (e.g., jammy), and the repository components (e.g., main, restricted).

### 2. Add a New Repository (Universe)
Command:

Bash
sudo add-apt-repository universe
sudo apt update
Question: What types of packages are found in the universe repository?
Answer:

It contains community-maintained open-source software, which is not officially supported by the distribution developers (Canonical).

### 3. Simulate Installation Failure & Troubleshoot
Command:

Bash
sudo apt install fakepackage
Error Message:

E: Unable to locate package fakepackage

(Buraya Hata Ekran Görüntüsü Gelecek)

Question: How would you troubleshoot this issue?
Answer:

Check Spelling: Verify the package name is correct.

Search: Run apt search <term> to find the correct name.

Update Cache: Run sudo apt update to ensure the list is current.

Check Repositories: Ensure the required repository is enabled in /etc/apt/sources.list.
'''
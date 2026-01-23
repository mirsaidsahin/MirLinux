# Linux User and Permission Management Task

In this assignment, I created users with different properties and configured directory permissions with advanced group settings to ensure secure and collaborative file access.

## 1. Creating User Tupu
I used the `adduser` script to create the user `tupu`. This script is interactive, automatically creates the home directory, and prompts for password setup, making it user-friendly.

    sudo adduser tupu

![Screenshot of Tupu creation](addtupu.png)

## 2. Creating User Lupu
For `lupu`, I used the `useradd` command. Since this command is low-level, I manually specified flags to define the home directory (`-m -d`), shell (`-s`), and group (`-g`).

    sudo useradd -m -d /home/lupu -s /bin/bash -g lupu lupu

![Screenshot of Lupu creation](addlupu.png)

## 3. Creating System User Hupu
I created `hupu` as a system user. I set the shell to `/bin/false` to prevent this user from logging into the system interactively.

    sudo useradd --system --shell /bin/false hupu

![Screenshot of Hupu creation](addhupu.png)

## 4. Granting Sudo Access
I added both `tupu` and `lupu` to the `sudo` group using the `usermod` command. This grants them administrative privileges.

    sudo usermod -aG sudo tupu
    sudo usermod -aG sudo lupu

![Screenshot of sudo group verification](all.png)

## 5. Project Directory and Permissions
This step involved creating a shared directory `/opt/projekti` with specific group permissions.

**Steps taken:**
1. Created a new group: `sudo groupadd projekti`
2. Added users to the group: `sudo usermod -aG projekti tupu` (and lupu).
3. Created directory: `sudo mkdir /opt/projekti`
4. Changed group ownership: `sudo chown :projekti /opt/projekti`
5. Applied permissions: `sudo chmod 2770 /opt/projekti`

**Explanation of `chmod 2770`:**
* **2 (SetGID):** This is the most important bit. It ensures that any new file created inside this directory automatically inherits the `projekti` group ownership, rather than the creator's primary group. This maintains shared access.
* **7 (Owner):** Read, Write, Execute permissions for root.
* **7 (Group):** Read, Write, Execute permissions for the `projekti` group (Tupu & Lupu).
* **0 (Others):** No access for anyone else.

![Screenshot of directory permissions](all.png)



NOTE:I USED AI TO ENCHANCE THE MARKDOWN FILE SUCH AS TYPOS AND HEADLINES
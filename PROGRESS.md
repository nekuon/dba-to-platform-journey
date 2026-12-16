# PROGRESS LOG

## Phase 0: Foundations
**Current week/day:** Week 1, Day 2
**Hours studied this week:** 4 / 25

## Day 1 (2026-10-08)
- **What I learned:** Understanding the difference between the terminal, the shell and the kernel. Understanding how to run simple commands like pwd, ls, ls -al, and others
- **Commands I used:** pwd, ls, ls -l, ls -lh, ls -a, cd, cd .., cd ~, cd -, mkdir, mkdir -p, touch, man, whoami, free -h, df -h, nproc
- **What broke / confused me:** leaving off - after a command for example:ls l; instead of ls -l; forgetting the space in cd.., cd ..;cd../../../ instead of cd ../../../
- **How I fixed it:** "slowed down" to accomplish task writing ls -lh instead of ommiting -, ensuring there is space in cd ../../../ instead of cd../../../
- **Quiz score:** 7 / 8
- **Challenge completed?** yes
- **Snapshot taken?** yes (clean-start)
- **System:** Red Hat Enterprise Linux 9.4 in VirtualBox, 2 CPUs, 5.4 GiB RAM

## Day 2 (2026-10-19)
- **Hours studied today:** 6.5 hrs
- **What I learned:** I learnt moving folders and renaming them. With echo "line 1" > notes.txt, the > replaces everything in the file, but with echo "line 2" >> notes.txt, the >> adds to the end and keeps what was already there.
- **Commands I used:** `mv`, `cp -r`, `rm -i`, `rm -ri`, `rmdir`, `cat`, `head`, `tail`, `less`, `echo`, `rpm -q`, `dnf repolist`
- **What broke / confused me:** Created day2 in the wrong folder and moved it back with 'mv day2 ..'. Also dnf shows no repositories available through subscriptions.
- **How I fixed it:** I moved day2 up into week1 with mv day2 .. and used pwd to check where I was. I learned that rmdir only removes empty folders, so to remove a folder with contents I use rm -ri, which asks before deleting. For the clock issue I started troubleshooting with command 'date', then timedatectl. I entered 'sudo systemctl restart chronyd' then then 'sudo chronyc makestep', which failed with command not found because of a typo. I reran 'date'and 'timedatectl' and noticed clock was synchronized. dnf still lists only the install-disc repository, even after the clock fix, refresh, and trying to enable the repositories.
- **Quiz scores:** 3/7, then 3.5/7, then 6.25/7 after doing it hands-on
- **Biggest lesson:** Avoid typo errors. Spent too much time correcting them. Learnt to pace myself doing exercises.


## Day 3 (2026-10-20)
**Week of Oct 19:** 11 / 25 so far (Day 2: 6.5 hrs, Day 3: 4.5 hrs)
- **Hours studied today:** 4.5 hrs
- **What I learned:** On a folder, x means permission to enter it with cd. After chown, labuser became the owner of note.txt and I became one of the "others," who only have read permission, so I couldn't write to it. 644 means -rw-r--r--, 755 means -rwxr-xr-x, and 640 means -rw-r-----.
- **Commands I used:** `id`, `groups`, `chmod`, `chown`, `useradd`, `passwd`, `usermod`, `groupadd`, `userdel`, `groupdel`, `sudo`
- **What broke / confused me:** I made typos: tourch instead of touch, chmond instead of chmod, and lauser instead of labuser. I also ran chmod 640 plan.txt from the day3 folder when the file was in team-docs/.
- **How I fixed it:** For the typos, the message said "command not found" (or "user does not exist"), which meant the name was wrong, so I retyped it. For plan.txt, the message said "No such file or directory," which meant the path was wrong, so I used team-docs/plan.txt.
- **Quiz scores:** 6 / 7. I first answered only two questions (1.25 points), then finished the quiz and improved two answers after feedback.
- **Biggest lesson:** Use Tab to complete names and re-read each command before pressing Enter.


## Day 4 (2026-10-21)
- **Hours studied today:** 4 hrs
- **What I learned:** I learnt in this section pipe grep and nano. nano is a text edit software. pipe is used to input the output of a command. And grep is used to search for a specific text pattern inside a file or stream output
- **Commands I used:** `>`, `>>`, `2>`, `|`, `wc`, `sort`, `grep`, `find`, `nano`
- **What broke / confused me:** I forgot to attach the word "echo" eg echo hi >> same.txt .
- **How I fixed it:**  I had to correct myself in including the word echo
- **Quiz scores:** I had to take the quiz multiple times. I eventually scored 6.5/7. I should know by now how to be more specific answering questions
- **Biggest lesson:** I have to improve on my typos. The tab button will be of needed help.

Week 1 complete (Day 5 done)
- **Hours studied today:** 3 hrs
- **What I learned:** I learnt utilizing commands like grep, mkdir -p, mkdir -p project/{docs,scripts,logs,backup} to create project subfolders docs,scripts,logs and backup
- **Commands I used:** `mkdir -p`, `touch`, `echo`, `>>`, `grep`, `chmod`, `cp -r`, `find`, `wc -l`, `|`, `rm -ri`, `nano`
- **What broke / confused me:** typo, still errors like la instead of 'ls'
- **How I fixed it:** I adapted utilizing the tap in completing my typos.
- **Test scores:** first try 8.25 / 12, retake 10.25 / 12
- **Biggest lesson:** Change habits, using tab to complete text
## Week 1 summary (Days 1 to 5)

| Day | Topic | Hours | Score |
|---|---|---|---|
| 1 | Terminal, files and folders | 4 | 7 / 8 |
| 2 | Copy, move, delete, read files | 6.5 | 6.25 / 7 |
| 3 | Users and permissions | 4.5 | 6 / 7 |
| 4 | Redirection, pipes, grep, find, nano | 4 | 6.5 / 7 |
| 5 | Week 1 lab and test | | 10.25 / 12 |

- **Total hours for Week 1:** 22 hrs
- **Things I can now do:** bacis Linux comand
- **Things I still need to practice:** I need to accuse the tap for complete inputs
- **Open problem:** dnf shows only the install-disc repository. Next step: register the VM under my own Red Hat Developer account.


## Week 2, Day 1: Processes (Thu 5 Nov 2026)

Hours spent: 3 hrs

What I did: I learn the difference between a program and a process. For process i used 'sleep', 'ps aux'.'top', 'free -h'. I created a txt file (answers.txt) and printed content

What worked: I was able to run sleep program after a desired time like 'sleep 600' and also run it in background 'sleep 600 &'. I was able to print the PID. I was able to kill the process

What was hard or went wrong: For getting the '&' after 'sleep' which froze the terminal(i should have used ctrl+C. Miss spelling file name (eventually renamed). Typing nano twice.I learnt only a user can delete its own command if i must use another user it must be a super user

Commands I now know: 'sleep 900 &', 'ps aux | grep chonyd', 'pgrep -u postgres postgres', 'kill PID' 'fg/bg', 'kill -9', 'pkill mysleep','jobs','uptime', Ctrl+C and Ctrl+Z.

Next: Week 2, Day 2 (services)


## Week 2, Day 2: Services (November 12, 2026)

Hours spent: 4.5 hrs

What I did: I worked with systemd (PID 1), the service manager that controls all system services. I explored how to check, stop, start, and restart services like chronyd, and checked PostgreSQL (postgresql-16) and its 7 processes (1 parent and 6 workers). I discovered how to check if a service is enabled or disabled, and why sudo is required to manage services (because systemd runs as root, making service control an administrator job). I also wrote a custom unit file (mysleep.service) and learned to run sudo systemctl daemon-reload after every edit.

What worked: Writing and running my custom mysleep.service unit file, testing Restart=always after kill -9, and scripting my challenge commands cleanly.

What was hard or went wrong: Typo and case-sensitivity errors in the unit file (ExecStart and WantedBy), forgetting to run daemon-reload after editing a unit file, swapping stop and start order, running plain nano without sudo so it could not save in /etc/systemd/system/, and typing postgres instead of postgresql-16.

Commands I now know:
- `ps -p 1` = show PID 1 (systemd)
- `systemctl status chronyd` = show full status, Loaded state, Active state, and Main PID
- `systemctl is-active chronyd` = print active or inactive
- `systemctl is-enabled chronyd` = print enabled or disabled
- `sudo systemctl start chronyd` = start a stopped service now
- `sudo systemctl stop chronyd` = stop a running service now
- `sudo systemctl restart chronyd` = stop and immediately start a service with a new PID
- `sudo systemctl enable chronyd` = set a service to start automatically at boot
- `sudo systemctl disable mysleep` = stop a service from starting automatically at boot
- `sudo systemctl daemon-reload` = reload systemd after creating or editing a unit file
- `which sleep` = find the exact full path of the sleep binary (/usr/bin/sleep)
- `pgrep chronyd` = print the running PID(s) of chronyd

Next: Week 2, Day 3 (logs)

## Week 2, Day 3: Logs (14 November 2026)

Hours spent: 4 hrs

What I did: I learnt how to lookup an collect logs both binary/memory and write plane-text format to dick for long term storage. Leant how to read them and interprit them.

What worked:
Calling systemd using 'sudo journalctl -n 20 --no-pager also verifying services logs such as 'sudo journalctl -u postgresql-16 --no-pager

What was hard or went wrong:
Typo errors. examples sudo jornalctl etc/systemd/..... forgetting the '/'

Commands I now know:
'ls /var/log''sudo tail -5 /var/log/messages''sudo journalctl -n 20 --no-pager''sudo journalctl -u chrony -n 15 --no-pager''sudo journalctl --since "10 minutes ago" --no-pager''sudo journalctl -p err -n 20 --no-pager''sudo journalctl -b -n 5 --no-pager''sudo journalctl --list-boot''... | grep chrony'... | wc -l''logger "TEXT"''clear'

Next: Week 2, Day 4 (packages)

## Week 2, Day 4: Packages (November 16, 2026)

**Hours spent:** 6 hr

### What I did
* Learned how to query the system using both `rpm` and `dnf` to inspect installed packages, configuration files, and transaction history.
* Diagnosed a broken local repository (`mnt_rhel-iso_`) by checking repo files, mount points, and block devices.

### What worked
* Successfully queried the RPM database for package counts, file ownership, package metadata, and recently installed software.
* Traced why `dnf` failed to download metadata by verifying that `/mnt/rhel-iso` was empty and `sr0` held the VirtualBox Guest Additions ISO instead.

### What was hard or went wrong
* Working with `dnf` repository queries and troubleshooting why `dnf repolist` succeeded while metadata checks failed due to an unmounted local ISO repo.

### Commands I now know
* `rpm -qa | wc -l` — Count all installed packages
* `rpm -qa | head -5` — View the first 5 installed packages
* `rpm -qa | grep -i WORD` — Search installed packages case-insensitively
* `rpm -q NAME` — Check if a specific package is installed
* `rpm -qi NAME` — Show detailed info for a package
* `rpm -ql NAME | head -15` — List the first 15 files owned by a package
* `rpm -qc NAME` — List configuration files for a package
* `rpm -qf /PATH` — Identify which package owns a specific file
* `rpm -qa --last | head -10` — Show the 10 most recently installed packages
* `rpm -V NAME` — Verify a package's files against the RPM database
* `sudo dnf --disablerepo="*" history` — View `dnf` transaction history without checking remote repos
* `sudo dnf repolist` — List enabled repositories
* `ls /etc/yum.repos.d/` — View repository configuration files
* `lsblk` — Check block devices and optical drive mounts
* `mount | grep rhel` — Check active RHEL filesystem mounts

**Next:** Week 2, Day 5 (Web server project)

## Week 2 complete (Day 5 done)

Hours studied today: 6 hrs
What I learned: How to deploy, inspect, and troubleshoot an Apache HTTP (`httpd`) web server by combining Week 2 skills—verifying package ownership (`rpm`), managing service state (`systemctl`), inspecting access logs (`/var/log/httpd/access_log`) and service journals (`journalctl -u httpd`), and checking firewall rules (`firewall-cmd`).
Commands I used: `systemctl status httpd`, `systemctl is-active httpd`, `sudo systemctl start httpd`, `rpm -q httpd`, `rpm -qf /usr/sbin/httpd`, `rpm -qf /usr/lib/systemd/system/httpd.service`, `sudo tail -n 5 /var/log/httpd/access_log`, `sudo journalctl -u httpd --since "10 minutes ago" --no-pager`, `sudo firewall-cmd --list-services`, `sed -n '1p' challenge.txt`
What broke / confused me:
1. Expected `sudo systemctl start httpd` to assign a new Main PID when `httpd` was already running from two days earlier.
2. Used `source challenge.txt`, which executed all 6 lines at once instead of one by one (`rpm` without `-q`, `journalctl` without `-u httpd`, and `firwall-cmd` misspelled).
How I fixed it:
1. Learned that `systemctl start` is idempotent—it does nothing if a service is already `active (running)` (only `restart` or `stop` + `start` creates a new PID).
2. Used `sed -n '1p' challenge.txt` (with `-n` for quiet mode) to inspect one line at a time, fixed the missing `-q`, `-u httpd`, and spelling of `firewall-cmd`, and re-verified each command.
Test scores: Day 5 Challenge: 11/12 (updated)
Biggest lesson: Double-check every flag and spelling before running commands, and remember that `systemctl start` leaves an already-running service untouched.

Week 2 summary (Days 1 to 5)

| Day | Topic | Hours | Score |
|---  |-------|-------|-------|
| 1 | Processes | 3 | 8.25/12 on retake 10.25/12 |
| 2 | Services | 4.5 | 5.25/7 |
| 3 | Logs | 4.5 | 4.1/7 |
| 4 | Packages | 6 | 5/6 |
| 5 | Web server project | 11/12| update after completion |
Total hours for Week 2: 24 hours
Things I can now do:
- Inspect running processes and PIDs (`ps`, `pgrep`, `top`, `kill`)
- Start, stop, restart, enable, and check the status of `systemd` services
- Read service logs with `journalctl` and inspect files under `/var/log/`
- Query installed packages, file ownership, and package metadata with `rpm` and `dnf`
- Verify a working web server stack (`httpd` + logs + `firewalld`) and open multiple SSH sessions for side-by-side note-taking
Things I still need to practice:
- Writing exact command flags (`-q`, `-u`, `-n`) and spelling tool names (`firewall-cmd`) from memory without syntax slips
- Stepping through multi-line command files one line at a time (`sed -n 'Np'`) instead of running the whole file with `source`
Next up: Week 3

## Week 3, Day 1: Networking basics (Nov 22 2026)

Hours spent:3 hrs

What I did:
I learnt how to find interface and address of networks, the route, list devices and status, how to ping (specific times) an address and examing everything listening on an adddres. Found out the template asked for: 127.0.0.1 means only this machine can connect, and * means any address can

What worked:
The general command worked like sudo ss -tulpn. Found out that PostgreSQL listens only locally

What was hard or went wrong:
Forgetting to include the - in command ip -br addr also skipping the number in the ping

Commands I now know:
hostname        the machine's name
hostnamectl     more detail: name, whether it is a VM, the OS
ip -br addr     the interfaces and their addresses, on one line each (-br = brief)
ip addr show enp0s3     the full detail for one interface. The name comes from the line before.
ip route        the routes. The line starting default names the gateway after via.
nmcli device status     NetworkManager's list of devices and their status
ping -c 3 ADDRESS       send 3 test packets, then stop (-c 3 = count). Without -c, it runs until Ctrl+C.
sudo ss -tulpn  everything listening: -t TCP, -u UDP, -l listening, -p the program, -n numbers, not names
sudo ss -tulpn | grep httpd     only the lines about httpd
curl -s http://localhost:8080   ask the server on port 8080 (:8080 after the name = that port)

Next: Week 3, Day 2 (names, ports and the firewall)

## Week 3, Day 2: Names, ports and the firewall (Nov 24 2026)

Hours spent: 6 hrs

What I did:

I cleaned my repo. Github was cleaned and committed to branch. Also i learnt how to reach and listen on a port. Checked my VM's active DNS servers in /etc/resolv.conf and via nmcli, and tested name resolution with getent and ping. Looked up standard service-to-port mappings

What worked:

getent hosts redhat.com resolved redhat.com to 52.200.142.250 and 34.235.198.240, proving DNS resolution works even when ICMP ping is blocked by Red Hat's servers. Using git log --stat clearly showed commits with many minus signs, leading straight to the 10 snapshots holding lost entries. Using git show HASH:PROGRESS.md recovered every missing day from Week 1 and Week 2 without changing or breaking my live files. Slicing entries with sed and appending with >> rebuilt a complete, chronological PROGRESS.md with 173 lines restored.

What was hard or went wrong:

I noted that omitting -a on sudo tee -a /etc/hosts would wipe out the entire hosts file; I learned to always back up system files first (cp /etc/hosts /etc/hosts.bak) and double-check append flags. Running git log inside a regular folder failed because the repository hadn't been cloned yet, I learned I must work inside the cloned repo folder.

Commands I now know:

Command | Plain words

cat /etc/resolv.conf     which DNS server the machine uses

nmcli device show enp0s3 | grep -i dns     the DNS servers NetworkManager gives that interface

getent hosts redhat.com     look up a name the way programs do (hosts file, then DNS)

getent ahosts localhost | head -3     all addresses for a name, in the order programs try them

grep "^hosts" /etc/nsswitch.conf     the lookup order

sudo cp /etc/hosts /etc/hosts.bak     make a backup copy

echo "127.0.0.1 myweb" | sudo tee -a /etc/hosts     add a line to the hosts file as root. -a is essential. Without it, tee replaces the whole file.

getent services http     the port number for a service name

sudo firewall-cmd --get-active-zones     the zones in use, and their interfaces

sudo firewall-cmd --list-all     everything the active zone allows

sudo firewall-cmd --list-    ports only the ports opened by number

sudo firewall-cmd --add-port=8080/tcp     open TCP port 8080 now only

sudo firewall-cmd --reload     apply the permanent settings, and drop the runtime-only ones

git status     where he is, and whether anything changed

git remote -v     the address of the remote

git --no-pager log --oneline     the commits, one per line, without the pager. The option goes before log, like dnf --disablerepo.

git --no-pager log --oneline -- PROGRESS.md     only the commits that touched that file (-- separates the options from the file name)

git --no-pager log --oneline --stat -- PROGRESS.md     the same, plus how many lines each commit added and removed

git pull     download new commits from GitHub and update his copy

git show 8c1ce66:PROGRESS.md     the file as it was in commit 8c1ce66

grep -nE "^(#+ |Day [0-9]|Week [0-9])" FILE       the heading lines of an entry file, with line numbers (-E lets | mean "or"). In the terminal he types the | as a plain |... see the note below.

sed -n '10,40p' FILE     print lines 10 to 40 add to the end of a file

Next: Week 3, Day 3 (storage basics)


## Week 3, Day 3: Storage basics (Nov 28, 2026)

Hours spent: 5 hrs

What I did:
- Listed all attached block devices, partitions, LVM volumes, and filesystem types using `lsblk` and `lsblk -f`.
- Traced how physical disk `/dev/sda2` (19G) builds into the `rhel` volume group and the `rhel-root` (17G) and `rhel-swap` (2G) logical volumes using `pvs`, `vgs`, and `lvs`.
- Checked free disk space, inode usage, and mount points across filesystems with `df -h`, `df -i`, and `findmnt /`.
- Measured folder sizes inside `/var/log` and `/var/lib/pgsql` with `sudo du -sh` and sorted the top 5 largest directories under `/var`.
- Created a 200 MB test file using `fallocate -l 200M` to see how file allocation affects `du` and `df` free space, then cleaned it up.

What worked:
- Running `lsblk -f` clearly separated my 1 real hard disk (`sda`, 20G, formatted with `xfs`) from the virtual CD/DVD optical drive (`sr0`, 7.9G, `iso9660`).
- Using `sudo du -sh /var/log /var/lib/pgsql` bypassed the permission restriction on PostgreSQL's data directory and showed the real disk usage.
- Creating `bigfile` with `fallocate -l 200M` instantly reserved 200 MB on disk, which immediately showed up in both `du -sh` and `df -h /`.

What was hard or went wrong:
- Running `du -sh /var/lib/pgsql` without `sudo` failed with `Permission denied` and printed `0`; I learned that restricted directories owned by system users like `postgres` require `sudo` to measure accurately.
- I initially wasn't sure whether `sr0` counted as a second hard drive; I learned to check the `TYPE` column (`disk` vs `rom`) so I don't confuse optical drives with hard disks.

Commands I now know:
- `lsblk` = lists all disks, partitions, and LVM volumes in a tree view
- `lsblk -f` = shows block devices along with their filesystem types (`xfs`, `swap`, `iso9660`) and UUIDs
- `df -h /` = checks total, used, and free space on the root filesystem in readable units
- `df -i` = checks how many inodes (file slots) are used and free on each filesystem
- `du -sh` = measures the total actual disk space used by a specific file or folder
- `pvs` / `vgs` / `lvs` = shows the three LVM layers (Physical Volumes, Volume Groups, and Logical Volumes)
- `fallocate -l 200M` = instantly creates a file of an exact size by reserving disk blocks
- `findmnt /` = shows which device and filesystem are mounted at `/`

Next: Week 3, Day 4 (mounting)

## Week 3, Day 4: Mounting (Dec 1, 2026)

Hours spent: 5 hrs

What I did:
- Inspected existing mounts, filesystem types, and mount options (such as `ro` on `iso9660`) using `findmnt -t xfs,iso9660`.
- Created a 512 MB disk image file (`practice.img`) with `fallocate`, checked its raw `data` type with `file`, formatted it with `mkfs.xfs`, and mounted it to `/mnt/practice` via a loop device.
- Checked usable size and XFS journal overhead (`448M` usable out of `512M`) with `df -h /mnt/practice` and tested file ownership and write permissions inside the mount.
- Built a disposable copy of `/etc/fstab` (`fstab.practice`), appended a `loop,nofail` mount entry with `>>`, and validated all six columns with `findmnt --verify`.
- Practiced creating, formatting, mounting, inspecting, and cleanly unmounting a loop filesystem (`test.img` on `/mnt/test`).

What worked:
- Running `file practice.img` before and after `mkfs.xfs` clearly showed the file change from raw `data` to a formatted XFS filesystem with a UUID.
- Testing on `fstab.practice` with `findmnt --verify --tab-file fstab.practice` verified my six-column mount line without risking the live `/etc/fstab` boot file.
- Recovering a frozen `nano` session using `kill -HUP` saved my unsaved notes into `notes.txt.save` so I could restore them cleanly with `mv`.

What was hard or went wrong:
- Writing to `/mnt/practice/y.txt` as `nekuon` failed with `Permission denied` because formatting and mounting with `sudo` made `root` the owner of the mount point; I learned how to check ownership with `ls -l` and why `sudo` is needed unless ownership is changed.
- `nano` froze while `Modified` was unsaved, and I initially tried passing commas to `kill`; I learned that `kill` separates multiple PIDs with spaces and `-HUP` safely dumps unsaved edits to a `.save` file.

Commands I now know:
- `findmnt -t xfs,iso9660` = lists mounted filesystems of specific types along with their mount points and options (like `ro` for read-only)
- `file practice.img` = checks whether an image file is raw unformatted data or has a formatted filesystem superblock
- `sudo mkfs.xfs practice.img` = formats an image file or partition with the XFS filesystem
- `sudo mount -o loop practice.img /mnt/practice` = attaches an image file to an empty mount point folder using a loop device
- `sudo umount /mnt/practice` = safely detaches a mounted filesystem from its mount point
- `findmnt --verify --tab-file fstab.practice` = checks a test fstab file for syntax or mount errors before touching `/etc/fstab`
- `kill -HUP PID` = gracefully closes a frozen editor process and saves unsaved changes into a `.save` recovery file

Next: Week 3, Day 5 (project: map a database server)

## Week 3 complete (Day 5 done)

Hours studied today: 5
What I learned: How to deploy and verify an Apache (`httpd`) web server, configure firewall rules for HTTP traffic, understand loop devices and `/etc/fstab` `nofail` options, identify file vs. block device types in `ls -l`, and handle shell output redirection permissions (`sudo tee`).
Commands I used: `lsblk -f`, `umount`, `mount`, `dnf config-manager`, `dnf clean all`, `dnf install -y httpd`, `rpm -q`, `rpm -qc`, `systemctl enable --now httpd`, `ss -tulpn`, `firewall-cmd`, `curl -I`, `tee`, `ls -l`, `losetup`
What broke / confused me: Local RHEL 10 ISO repository failed with `repomd.xml` not found because `/dev/sr0` was mounted to `/mnt/cdrom` and RHEL splits repo metadata into `BaseOS` and `AppStream`; also hit `Permission denied` when using `sudo echo "x" >` due to how the shell processes redirection before `sudo`.
How I fixed it: Unmounted `/mnt/cdrom`, remounted `/dev/sr0` to `/mnt/rhel-iso`, disabled the broken root repo, added `file:///mnt/rhel-iso/BaseOS` and `file:///mnt/rhel-iso/AppStream` with `gpgcheck=0`, and used `sudo tee` instead of `>` for root-owned file writes.
Test scores: Day 5 Review Questions: 5/5 (100%)
Biggest lesson: The shell executes redirection (`>`) as your current user before `sudo` ever runs—always use `| sudo tee` when writing to root-owned directories, and always verify targets with `lsblk` before running destructive commands like `mkfs.xfs`.

## Week 3 summary (Days 1 to 5)

| Day | Topic | Hours | Score |
|---|---|---|---|
| 1 | Networking basics | 3 | 6.6/7 |
| 2 | Names, ports and the firewall | 6 | 4.4/7; 4/4 |
| 3 | Storage basics | 5 | 2.9/7; 3.75/4|
| 4 | Mounting | 5 | 5.6/7;3.4/4; 4/4|
| 5 | Server profile project | 6 | 9/12, 3.4/4; 4/4 |

Total hours for Week 3: 25 hrs
Things I can now do: Inspect network interfaces, ports, and `firewalld` rules; partition, format (`mkfs.xfs`), and mount storage/ISOs safely using `lsblk`, `mount`, loop devices, and `/etc/fstab` (`nofail`); configure local `BaseOS`/`AppStream` DNF repositories; and deploy, enable, and test an `httpd` web server.
Things I still need to practice: Writing `/etc/fstab` entries from memory, testing `mount -a` cleanly, and distinguishing block devices (`b`) vs. plain files (`-`) quickly under pressure.
Open problem: None (local ISO mount and `BaseOS`/`AppStream` DNF repositories are fully working).
Next up: Week 4

## Week 4, Day 1:
Hours spent: 2.5

What I did:
- Built the `mini-profile.sh` Bash script to accept one label argument (`$1`) and print system info.
- Made the script executable (`chmod +x`) and tested it with a label argument.

What worked:
- Running `./mini-profile.sh test` printed the label, hostname, current date, and root filesystem usage cleanly.
- Ran it with no argument and the Label line printed blank; ran it with test and the label printed correctly.

What was hard or went wrong:
- (i) Forgot the `#!/bin/bash` shebang at the top, put a space around `=` (`LABEL =$1`), used `whoami` instead of `hostname`, capitalized `Date`, and put a space in `ROOT FS`.
- (ii) Wrote `$(ROOT_FS)` with parentheses instead of `$ROOT_FS`, causing Bash to look for a command instead of reading the variable.
- (iii) Ran `cat ./mini-profile.sh test` by mistake (which printed the script file and gave a "No such file or directory" error for `test`) instead of running `./mini-profile.sh test` directly.
- (iv) Ran `./mini-profile.sh` without passing an argument after it, which made the label print blank.

Commands I now know:
- `#!/bin/bash` = tells Linux to run the file using the Bash shell
- `$1` = grabs the first argument typed after the script name
- `$(...)` = runs a command inside the parentheses and puts the result into the text
- `chmod +x` = gives a script file permission to run as a program
- `hostname` = shows the name of the machine
- `date +%F` = prints today's date in `YYYY-MM-DD` format
- `df -h / | tail -1` = gets just the data line for root disk space usage in human-readable sizes

Score:5/8; 7/8; 8/8
Next: Making the script check its own arguments with `if`.

## Week 4, Day 2:
Hours spent: 5 hrs

What I did:
- Built `svc_check.sh` to check whether a systemd service is running using `systemctl is-active --quiet "$1"`.
- Built `portcheck.sh` to check whether a specific TCP port is listening using `ss -ltn | grep -q ":$1 "`.
- Tested all script paths (no arguments, valid/listening targets, and invalid/stopped targets) and checked exit codes with `echo $?`.
- Recorded the listening and non-listening ports from my VM into `notes.txt`.

What worked:
- Running `./svc_check.sh sshd` printed `sshd is running` and returned exit code `0`
- Running `./portcheck.sh` on ports `22`, `80`, `8080`, `5432`, and `9999` accurately reported which ports were listening (`0`) and not listening (`1`), and saved the summary in `notes.txt`.

What was hard or went wrong:
- forgetting the trailing space inside `":$1 "`,made numerous errors like typed port 88 instead of  port 80, --quite should be --quiet, SEVICE_NAME in the Usage line should be SERVICE_NAME
- In writing portcheck.sh typo error wrote ss -itn instad of ss -ltn

Commands I now know:
- `if [ $# -ne 1 ]; then ... fi` = checks that exactly one argument was passed; stops with `exit 1` if not
- `systemctl is-active --quiet NAME` = silently checks if a service is running and returns exit code `0` for active or non-zero if not
- `if command; then` = runs a command directly without square brackets and tests its exit code (`0` = true)
- `ss -ltn` = lists all listening TCP sockets using numeric port numbers
- `grep -q ":$1 "` = searches quietly for an exact port number followed by a space (so `:80 ` does not match `:8080`)
- `echo $?` = prints the exit code (`0` for success, `1` for failure) of the immediately preceding command

Score: 4/6; 6/6
Next: Week 4 Day 3: next scripting topic

## Week 4, Day 3:
Hours spent: 4

What I did:
- Created the `data/` directory and populated `a.txt`, `b.txt`, and `c.txt` using `>` output redirection.
- Built and ran `loop3.sh` using a `while` loop and arithmetic expansion (`$((...))`) to count rounds.
- Created `ports.txt` using `>` and `>>` and updated `portcheck.sh` with a `while read -r port label` loop to check multiple ports from a file.
- Tested four one-line loop and pipeline commands in the terminal and saved them to `challenge.txt`.
- Had to fix ',' and './.' in challenge.sh for it to work

What worked:
- Running `bash portcheck.sh` read all four lines from `ports.txt` and accurately reported which ports were listening vs. not listening `22` listening; `80` listening, `8080` listening, `9999` not listening .
- All four one-liners in `challenge.txt` ran cleanly and produced the expected output.

What was hard or went wrong:
- In `loop3.sh`, had a typo (`rount` instead of `round`) and used `$((count + 1))` instead of `$((count - 1))` on the final line, which printed `done after 5 rounds` instead of `3`.
- Also on challenge a typo 'we -l' instead of 'wc -l"
- Add "forgot $ in three scripts" loop2.sh, portcheck.sh and service_check.sh

Commands I now know:
- `>` / `>>` = redirects output into a file (`>` overwrites the file; `>>` appends to the end)
- `for x in ...; do ...; done` = repeats commands once for each item in a list or wildcard match (`data/*.txt`)
- `while [ condition ]; do ...; done` = repeats commands as long as the test condition stays true
- `count=$((count + 1))` = arithmetic expansion that adds 1 to a counter variable so a `while` loop eventually finishes
- `while read -r col1 col2; do ...; done < file` = reads a file line by line and splits each line into variables
- `"$@"` = expands to every argument passed to a script as separate quoted strings (unlike `$#`, which gives the count)
- `wc -l` = counts the number of lines in a file

Score: 4/6 first try, 6/6 second try
Next: 


## Week 4, Day 4: Cron scheduling (Dec 15, 2026)
Hours spent: 4.5

What I did:
- Learned how cron automates recurring tasks in Linux using the five-field schedule syntax (minute hour day-of-month month day-of-week).
- Installed a crontab (mycron.txt) to run it every minute, checked crond journal logs.
- Verified that cronie was installed and crond was active, inspected existing systemd timers, created an executable Bash script (tick.sh)
- Wrote five custom cron schedules in challenge.txt

What worked:
- Built tick.sh and ran it every minute through cron, verified with tick.log and /var/log/cron.
- Wrote and checked five custom cron schedules in challenge.txt without installing them.
- Found my hourly audit job's log in /var/log/cron after the journal had nothing for it.

What was hard or went wrong:
- Typo in a filename (wc -l ticl.log).
- Tried to run challenge.txt with Bash instead of leaving it as plain cron text.
- crontab -r removed my hourly audit job; I restored it from a backup file.
- The journal had no lines for my own jobs; they were in /var/log/cron.
- The getenforce error was fixed by using /usr/sbin/getenforce

Commands I now know:
- crontab -l, crontab FILE, crontab -r, crontab -l > FILE (save a backup)
- systemctl is-active crond, rpm -q cronie, systemctl list-timers --all --no-pager
- journalctl -u crond --since "..." --no-pager
- sudo grep WORD /var/log/cron, grep, head -n, tail -n, wc -l, date, cat
Score:7/8
Next: Week 4, Day 5 (systemd timers)getenforce error was fixed by using /usr/sbin/getenforce

# B2TR

## Correction Starter

Verify the sha1sum :
Path of the Vm and

```sh
sha1sum <nameVm>.vdi
```

_(it can be long)_

Go in the VmBox `left click on the Vm` and `Crtl + o` for clone the Vm in the goinfre path.

After cloning, start the clone Vm to aviod to changing the sha1sum.

## Correction Question Command

### Project overview

> • The student being evaluated should explain to you simply:
> • How a virtual machine works.
> • Their choice of operating system.
> • The basic differences between Rocky and Debian.
> • The purpose of virtual machines.
> • If the evaluated student chose Rocky: what SELinux and DNF are.
> • If the evaluated student chose Debian: the difference between aptitude and apt, and what APPArmor is.
> During the defense, a script must display information every 10 minutes. Its operation will be checked in
> detail later. If the explanations are not clear, the evaluation stops here.

- Explain : Difference between **Rocky** and **Debian**.
- Explain : Difference between **Apt** and **Aptitude**.
- Explain : What is **APPAmor**.
- Explain : What is the **purpose** of **virutal machine**.

### Simple Setup

> • Ensure that the machine does not have a graphical environment at launch. A password will be required before attempting to connect to this machine. Finally, connect with a user with the help of the student being evaluated.
> This user must not be root. Pay attention to the password chosen, it must follow the rules imposed in the subject.
> • Check that the UFW service is started with the help of the student being evaluated.
> • Check that the SSH service is started with the help of the student being evaluated.
> • Check that the chosen operating system is Debian or Rocky with the help of the student being evaluated. If something does not work as expected or is not clearly explained, the evaluation stops here.

Check if **UFW** and **SSH** service are running:

```sh
sudo systemctl status ssh
sudo systemctl status ufw
```

Check the system (Debian or Rocky)

```sh
hostnamectl
```

### User

> The subject requires that a user with the login of the student being evaluated exists on the virtual machine. Check that it has been added and that it belongs to the "sudo" and "user 42" groups.
> Make sure the rules imposed in the subject concerning the password policy have been put in place by following the following steps.
> First, create a new user. Assign it a password of your choice, respecting the subject rules. The student being evaluated must now explain to you how they were able to set up the rules requested in the subject on their virtual machine.
> Normally there should be one or two modified files. If any problem arises, the evaluation stops here.
> • Now that you have a new user, ask the student being evaluated to create a group named "evaluating" in front of you and assign it to this user. Finally, check that this user belongs to the "evaluating" group.
> • Finally, ask the student being evaluated to explain the advantages of this password policy, as well as the advantages and disadvantages of its implementation. Of course, answering that it is because the subject asks for it does not count.
> If something does not work as expected or is not clearly explained, the evaluation stops here.

Check if the <student42> has been added `sudo` and `user42` groups.

```sh
cat /etc/group
```

Or

```sh
groups <student42>
```

The file to see for **password policy**:

```sh
vi /etc/login.defs
```

And

```sh
vi /etc/pam.d/common-password
```

To create a new user

```sh
sudo adduser <username>
```

To create a group and assign to the new user

```sh
sudo addgroup evaluating
sudo usermod -aG evaluating <unsername>
```

### Hostname and partitions

> • Check that the hostname of the machine is correctly formatted as follows: login42 (login of the student being evaluated).
> • Modify this hostname by replacing the login with yours, then restart the machine. If on restart, the hostname has not been updated, the evaluation stops here.
> • You can now restore the machine to the original hostname.
> • Ask the student being evaluated how to view the partitions for this virtual machine.
> • Compare the output with the example given in the subject. Please note: if the student being evaluated completes the bonuses, it will be necessary to refer to the bonus example.
>
> This section provides an opportunity to discuss the scores. The student being evaluated should give you a brief explanation of how LVM works and what it is all about.
> If something does not work as expected or is not clearly explained, the evaluation stops here.

Check the **hostname**:

```sh
hostnamectl
```

**Modify** the hostname:

```sh
sudo hostnamectl set-hostname <newHostname>
```

Check the **new hostname**:

```sh
cat /etc/hostname
```

View the **disk partitions**:

```sh
lsblk
```

- Explain : **LVM** (logical volume management)

### Sudo

> • Check that the "sudo" program is properly installed on the virtual machine.
> • The student being evaluated should now show assigning your new user to the "sudo" group.
> • The subject mandates strict rules for sudo. The student being evaluated must first explain the value and operation of sudo using examples of their choice. In a second step, it must show you the implementation of the rules imposed by the subject.
> • Verify that the "/ var/log/sudo/" folder exists and has at least one file. Check the contents of the files in this folder, You should see a history of the commands used with sudo. Finally, try to run a command via sudo. See if the file (s) in the "/var/log/sudo/" folder have been updated. If something does not work as expected or is not clearly explained, the evaluation stops here.

**Assign** the new user to the `sudo` group:

```sh
sudo usermod -aG sudo <student42>
```

View **sudo rules**

```sh
visudo
```

View the `/var/log/sudo` directory

```sh
su - # if you're not log in as root
cd /var/log/sudo
ls
```

View content of `sudo.log`

```sh
# path: /var/log/sudo
cat sudo.log
```

### UFW / Firewalld
> • Check that the "UFW" (or "Firewalld" for rocky) program is properly installed on the virtual machine.
> • Check that it is working properly.
> • The student being evaluated should provide a basic explanation of what UFW (or Firewalld) is and its value.
> • List the active rules in UFW (or Firewalld). A rule must exist for port 4242.
> • Add a new rule to open port 8080. Check that this one has been added by listing the active rules.
> • Finally, delete this new rule with the help of the student being evaluated. If something does not work as expected or is not clearly explained, the evaluation stops here.

Check if ufw is installed:

```sh
ufw status
```

List **UFW rules**

```sh
sudo ufw status
```

**Add** UFW port 8080

```sh
sudo ufw allow 8080
sudo ufw status
```

**Remove** UFW port 8080

```sh
ufw status numbered
ufw delete [number associated with 8080] # Normally, with the bonus it will be 3 and 6.
```

### SSH

> • Check that the SSH service is properly installed on the virtual machine.
> • Check that it is working properly.
> • The student being evaluated must be able to explain to you basically what SSH is and the value of using it.
> • Verify that the SSH service only uses port 4242 in the virtual machine.
> • The student being evaluated should help you use SSH in order to log in with the newly created user. To do this, you can use a key or a simple password. It will depend on the student being evaluated. Of course, you have to make sure that you cannot use SSH with the "root" user as stated in the subject. If something does not work as expected or is not clearly explained, the evaluation stops here.

Check if SSH is **installed**

```sh
witch ssh
```

Is 4242 the ssh port ?

```sh
vi /etc/ssh/sshd_config
```

### Script monitoring

> The student being evaluated should explain to you simply:
>
> • How their script works by showing you the code.
> 
> • What "cron" is.
>
> • How the student being evaluated set up their script so that it runs every 10 minutes from when the server starts. Once the script's correct functioning has been verified, the student being evaluated should ensure that it runs every minute. You can run whatever you want to make sure the script runs with dynamic values correctly.
> Finally, the student being evaluated should make the script stop running when the server has started up, but without modifying the script itself. To check this point, you will have to restart the server one last time. At startup, it will be necessary to check that the script still exists in the same place, that its rights have remained unchanged, and that it has not been modified. If something does not work as expected or is not clearly explained, the evaluation stops here.

- Explain : What `cron` is.

Just show your file with `cat`

```sh
cat <monitoringScript>
```

**GG WP.**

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

- Explain : Difference between **Rocky** and **Debian**.
- Explain : Difference between **Apt** and **Aptitude**.
- Explain : What is **APPAmor**.
- Explain : What is the purpose of virutal machine.

### Simple Setup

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

### Sudo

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
ufw delete [number associated with 8080] # 3 and 6
```

### SSH

Check if SSH is installed

```sh
witch ssh
```

Is 4242 the ssh port ?

```sh
vi /etc/ssh/sshd_config
```

### Script monitoring

Just show your file with `cat`

```sh
cat <monitoringScript>
```

**GG WP.**

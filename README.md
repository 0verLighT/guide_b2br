# B2TR

## Correction Starter

Verif the sha1sum :
Path of the Vm and

```sh
sha1sum <nameVm>.vdi
```

_(it's can be long)_

Go in the VmBox `One click left on the Vm` and `Crtl + o` for clone the Vm in the goinfre path.

After clone start the clone Vm for aviod to changing the sha1sum.

## Correction Question Command

### Project overview

Explain : Difference between Rocky and Debian.
Explain : Difference between Apt and Aptitude.
Explain : What is APPAmor.

### Simple Setup

Check UFW and SSH service are launch

```sh
sudo systemctl status ssh
sudo systemctl status ufw
```

Check the system (Debian || Rocky)

```sh
hostnamectl
```

### User

Check if the <student>42 had added `sudo` and `user42` groups.

```sh
cat /etc/group
```

Or

```sh
groups <student>42
```

The file to see for password policy

```sh
vi /etc/login.defs
```

And

```sh
vi /etc/pam.d/common-password
```

For create a new user

```sh
sudo adduser <username>
```

For create a group and assign to the new user

```sh
sudo addgroup evaluating
sudo usermod -aG evaluating <unsername>
```

ufw status numbered
ufw delete [number]

## Set language

    sudo update-locale LANG=en_US.UTF8

Source: http://superuser.com/questions/1108090/how-do-i-change-the-language-of-the-linux-subsystem-in-windows-10-wsl

## SSH server

Edit /etc/ssh/sshd_config:

```
Port 60022 (or anything not 22)
ListenAddress 0.0.0.0
UsePrivilegeSeparation No
AllowUsers tom
PasswordAuthentication yes
PermitRootLogin no (not needed, but recommended)
```

Run command:
    service ssh --full-restart

I also restarted the services in windows (SSH *).

# Troubleshooting

### Cannot resolve local machine name

sudo on Windows 10 Linux subsystem cannot resolve local machine name

[...] remove /etc/hosts and restart bash to generate a version that contains your hostname. For me, it created a line with my computer name and my fully qualified name 127.0.0.1   fbc-2000.domain.local fbc-2000

Source: [superuser.com](http://superuser.com/questions/1108197/sudo-on-windows-10-linux-subsystem-cannot-resolve-local-machine-name?rq=1)
## GUI

Download Xming (or any other X server) and run it. Launch Bash and type in the following lines

```bash
sudo apt-get install xorg xubuntu-desktop
echo 'export DISPLAY=:0' >> ~/.bashrc && . ~/.bashrc
sudo sed -i 's$<listen>.*</listen>$<listen>tcp:host=localhost,port=0</listen>$' /etc/dbus-1/session.conf
```

1. Close Bash and open it, then type in xfce4-session , if everything went right then the XFCE interface should show up in your X server window.
2. then install Arc OSX Theme
3. and Super Flat Remix Icon Theme
4. Wallpaper

Edit: You can make a Virtual Desktop in Windows, & put the Xming window there then press Ctrl+Win+Right/Left to switch between Windows & Linux. Like this

Edit #2: If you don't want Windows to manage the applications' wm. Close everything then open XLaunch (not xming), then select "One window without title bar", then keep pressing next until finish. After clicking finish, open Bash and type xfce4-session

Edit #3: If Xming is slow try using VcXsrv

Source: [reddit.com](https://www.reddit.com/r/Windows10/comments/4ycxaz/the_new_linux_subsystem_is_pretty_good/?depth=2)

## Set language

    sudo update-locale LANG=en_US.UTF8

Source: http://superuser.com/questions/1108090/how-do-i-change-the-language-of-the-linux-subsystem-in-windows-10-wsl

# Troubleshooting

### Cannot resolve local machine name

sudo on Windows 10 Linux subsystem cannot resolve local machine name

[...] remove /etc/hosts and restart bash to generate a version that contains your hostname. For me, it created a line with my computer name and my fully qualified name 127.0.0.1   fbc-2000.domain.local fbc-2000

Source: [superuser.com](http://superuser.com/questions/1108197/sudo-on-windows-10-linux-subsystem-cannot-resolve-local-machine-name?rq=1)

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
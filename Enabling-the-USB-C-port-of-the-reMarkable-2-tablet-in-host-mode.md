By default, the USB port of the reMarkable 2 tablet is in 'gadget' mode. The mode needs to be changed into 'host' mode **each time the tablet in rebooted**.
Don't worry, you'll won't need to do that everytime, since I provided some code to automate the change


# SSH access
For that, you need a SSH client tool such as [putty](https://www.putty.org/) or [MobaXterm](https://mobaxterm.mobatek.net/)
Please refer to [remarkablewiki.com](https://remarkablewiki.com/tech/ssh)

# Services creation
Log on you tablet and issue the commands:
`wget https://raw.githubusercontent.com/FunkyFab/pageturner/main/usbhost.service` and `wget https://raw.githubusercontent.com/FunkyFab/pageturner/main/usbhost.timer`.
The 2 files are downloaded from Github and copied on your tablet.
Move them to /etc/systemd/system.
Issue the command
`systemctl enable usbhost.timer`.
Reboot your tablet (`reboot` command) and check that the host mode is enabled by logging on your tablet and issuing the command `cat /sys/kernel/debug/ci_hdrc.0/role`. This command should display `host`.

# What are these services doing?
They are simply overriding the content of `/sys/kernel/debug/ci_hdrc.0/role`to `host`every minute.



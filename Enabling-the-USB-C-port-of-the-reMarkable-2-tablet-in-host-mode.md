By default, the USB port of the reMarkable 2 tablet is in 'gadget' mode. The mode needs to be changed into 'host' mode **each time the tablet in rebooted**.
For that, you need a SSH client tool such as [putty](https://www.putty.org/) or [MobaXterm](https://mobaxterm.mobatek.net/)
# SSH access
Please refer to [remarkablewiki.com](https://remarkablewiki.com/tech/ssh)
# Command to issue
`echo host >  /sys/kernel/debug/ci_hdrc.0/role`
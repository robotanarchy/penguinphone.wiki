#Work in progress, does not work yet!

*This is based on what sre told me via e-mail and on what I have tried out. Please extend this article, if you find out anything!*


We're trying to get ofonod working with 4.6-rc1 right now.
Ofono needs two things:
* the `phonet0` network device
* exported GPIOS in `/dev/cmt/`

### `phonet0` device
At least on debian900 with systemd/udev, the phonet device is called `upnlink0` instead of `phonet0`. It might turn out later, that this is fine, but as it doesn't work yet I've renamed the device to `phonet0` with the following udev rule:
```
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="?*", KERNEL=="upnlink*", NAME="phonet0"  
```
Add this, for example to: `/etc/udev/rules.d/99-rename-upnlink-to-phonet0.rules`. None of the usual udev reload rule commands worked for me, but the device was renamed after a reboot.

**Alternatively** try to edit the rules in `/lib/udev/rules.d/97-ofono.rules` (Debian path).

### Exported GPIOS in `/dev/cmt/`
Right before starting ofonod, execute the following:
`ln -sf /sys/bus/hsi/devices/n900-modem /dev/cmt`



### Running ofonod in debug mode
If ofonod is already started (check with `ps ax | grep ofonod`), kill it with `killall ofonod`.
Start ofonod in debug mode and in foreground:
`OFONO_ISI_DEBUG=1 OFONO_ISI_TRACE=1 ofonod -nd`


### Trying to find the modem
In the [ofono source code](https://git.kernel.org/cgit/network/ofono/ofono.git/tree/test), there are some python3 scripts, that can execute basic commands. Try out `list-modems` or `enable-modem` for example. *On my machine it does not work yet.* See also the usage descriptions from [this mail](http://permalink.gmane.org/gmane.linux.kernel/1700770).

## Troubleshooting
I guess after symlinking, systemd was stuck at booting with the message "waiting for all network devices". Pressing `CTRL+C` continues booting though.
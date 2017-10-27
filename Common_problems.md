## Blue screen (inaccessible GUI)

When starting Ubuntu, you may see a blue screen instead of the usual desktop. You may switch to a tty (terminal) by pressing `Ctrl+Alt+F2` (or another function key). From there, try to localize the problem and fix it using CLI.

See [linux - How to switch between tty and xorg session - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/167386/how-to-switch-between-tty-and-xorg-session).

## Display resolution

Ubuntu may not offer your preferred aspect ration by default. You may add it manually to the list of options.

See [display - Why can't I see 16:9 aspect ratios? - Ask Ubuntu](https://askubuntu.com/questions/712564/why-cant-i-see-169-aspect-ratios)

## Cannot install/remove anything because of click

When using apt-get you may see an error message stating that package click-0.43 could not be removed. try the following commands:

```bash
pip uninstall click
pip3 uninstall click
rm /usr/bin/click
apt-get autoremove -f click
```

See [apt - How to get removed a broken package (in this case "click")? - Ask Ubuntu](https://askubuntu.com/questions/613512/how-to-get-removed-a-broken-package-in-this-case-click).

## Cannot remove a package due to incorrect Python version

Some packages rely on Python2 and if you have the default Python set to Python3, you may get error messages about ConfigParser or something like that. Configure python alternatives

```bash
update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1
update-alternatives --install /usr/bin/python python /usr/bin/python3.5 2
update-alternatives --config python
```

See [How to change from default to alternative Python version on Debian Linux - LinuxConfig.org](https://linuxconfig.org/how-to-change-from-default-to-alternative-python-version-on-debian-linux).

## Free space

Removing **old** kernels can free up space on your machine.

See [How to Easily Remove Old Kernels in Ubuntu 16.04 | UbuntuHandbook](http://ubuntuhandbook.org/index.php/2016/05/remove-old-kernels-ubuntu-16-04/)
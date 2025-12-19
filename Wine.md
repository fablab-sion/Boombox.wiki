[Wine](https://www.winehq.org/) _(originally an acronym for "Wine Is Not an Emulator")_ is a compatibility layer capable of running Windows applications on different operating systems.

# Debian install

On Debian and its derivatives, one can use [Wine](https://wiki.debian.org/Wine) or [Bottles](https://usebottles.com/).

Install <code>Wine</code>:
```{bash}
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install -y wine wine32 wine64 libwine libwine:i386 fonts-wine
```

Configure <code>Wine</code>:
```{bash}
winecfg
```

# WinISD

Download [WinISD](https://www.linearteam.org/) and install it for <code>Wine</code>:
```{bash}
wine ~/Downloads/winisd-07x.exe
```

Run it:
```{bash}
wine winisd &
```

# XSim

Download [XSim](http://libinst.com/Xsim/) and install it for <code>Wine</code>:
```{bash}
wine ~/Downloads/XSimSetup.exe
```

Run it:
```{bash}
wine ~/.wine/drive_c/Program\ Files\ \(x86\)/XSim4/XSim.exe
```

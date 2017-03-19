### Linux 对硬件的选择
1. Linux 对于较新的硬件的支持度可能比较不足，必须要了解主机是否为 Linux 所支持的 CPU、RAM、显示卡、网络卡等等。 举例来说，最新的显示卡可能就无法被预设的 Linux 核心捉到。因为驱动程序都是由该硬件的开发商开发的，所以啊，应该要前往这个显示卡开发商的网站去反应，或者去下载给 Linux/Windows 或其它操作系统使用的驱动程序才对喔！此外，Linux 开发商在释出 Linux 之前，都会针对该版所预设可以支持的硬件做说明， 因此，您除了可 以在 Linux 的 Howto 去查询外，也可以到各个相关的 Linux distributions 网站去查询呢！

Linux 的硬件支持网站

Linux 的硬件中文 HowTo： http://www.linux.org.tw/CLDP/HOWTO/hardware.html#hardware

Mandriva 的硬件支持： http://www.linux-mandrake.com/en/hardware.php3

Red Hat 的硬件支持： http://hardware.redhat.com/hcl/?pagename=hcl

SuSE 的硬件支持： http://hardwaredb.suse.de/index.php?LANG=en_UK

Linux 对 Printer 的支援： http://www.linuxprinting.org/

Linux 对 Notebook 计算机的支持： http://www.linux-laptop.net/

显示卡对 XFree86/Xorg 的支持： http://www.linuxhardware.org/

1. 也必须要先了解到 Linux 预计想要达成的功能是什么？
* 如桌上型的使用者，应该会用到 X Window 系统，此时，显示卡的优劣与内存的大小可就占有很重大的影响。
* 如果是想要做成档案服务器，那么硬盘或者是其它的储存设备，应该就是您最想要增购的组件啰。
* 如果是大数据...
* 如果你的 Linux 是 做为终端机之用 (也就是当作你的工作机，并不对 Internet 提供其它服务)，并且也不玩 X-Window 的话，那么由于 Linux 所需要的硬件资源是很低的，只要你有 Pentun-133 以上等级的机器就可以跑得很顺畅啰！所以，若你手上有升级后要汰换的设备，千万别急着丢掉，可以尝试着组装一下，然后来玩玩 Linux 呀！
* 作为公司内部的 mail server 或者是您学校的 Web server, proxy server 时，或者是要玩 X-Window 的话， 那么你就必须要选择高档一点的计算机配备了，尤其是 RAM 的大小、显示卡的内存容量与硬盘的空间容量！

欢迎！  
这些wiki页面包括主要面向Flatpak开发人员的信息。但是，如果您想了解Flatpak的工作原理，这也是很有趣的。
如果您刚刚接触Flatpak，请浏览[flatpak官网](http://flatpak.org/),这里包括入门信息以及[开发人员手册](http://flatpak.org/developer.html)。


## 目标

Flatpak 有两个主要目标:

 * 使第三方可以创建和分发在多个发行版上工作的应用程序。
 * 在尽可能少访问主机资源的情况下（例如用户文件或网络访问）运行应用程序。

从长远来看，沙箱很重要，它可以让您不用关心应用程序的安全问题，这对于第三方应用程序的用户是很重要的。它还为用户提供了一定程度的保护，防止那些Unix历史上安全系统未处理事件对系统造成影响（主要用于保护系统安装，防范用户影响）。
沙箱主要使用了如下技术：

 * cgroups
 * namespaces
 * Wayland (因为X11本质上是不安全的)

但是，沙箱需要对应用程序和新的API进行大量更改，以便访问主机资源。 因此，在短期内，Flatpak计划将重点放在第一个目标上，Lennart Poettering 发表了一些文档（[这里](http://0pointer.net/blog/revisiting-how-we-put-together-linux-systems.html) 和 [这里](https://docs.google.com/document/d/1QTgxakyUVFMkvr-xFY2Xg9lYjcJLd6kPTl3Ij5_dL7Q/edit)描述如何达到这个目标，我们借鉴了许多这里的方法）

详见 [沙箱的实现](../wiki/Sandbox).

## 项目介绍

### 人物

Flatpak主要由Alex Larsson推动，并且得到Matthias Clasen，David King等人的帮助。

### 地址

Flatpak交流的地点：

 * 邮件列表： http://lists.freedesktop.org/mailman/listinfo/xdg-app
 * IRC: Freenode 上的 #flatpak 或者 GimpNet 上的 #gnome-os

### What

版本发布在: https://github.com/flatpak/flatpak/releases

[issues](https://github.com/flatpak/flatpak/issues).

## 技术说明

 * [沙箱的实现](../wiki/Sandbox)
 * [应用程序和运行时元数据](../wiki/Metadata)
 * [应用程序文件系统](../wiki/Filesystem)

## 主机系统需求

OSTree使用硬链接，但对底层文件系统的要求却很低。  
沙箱主要使用了内核命名空间，‘clone()’系统调用，seccomp filters，绑定挂载，cgroups和‘systemd --user’。  
为了提供对X11，Wayland，D-Bus或PulseAudio等服务的访问，这些服务必须存在于用户会话中。
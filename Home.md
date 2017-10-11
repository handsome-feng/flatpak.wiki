欢迎！
这些wiki页面包括主要面向Flatpak开发人员的信息。但是，如果您想了解Flatpak的工作原理，这也是很有趣的。
如果您刚刚接触Flatpak，请浏览[flatpak官网]（http://flatpak.org/）,这里包括入门信息以及开发指南[开发人员手册]（http://flatpak.org/developer.html）。


## 目标

Flatpak 有两个主要目标:

 * 使第三方可以创建和分发在多个发行版上工作的应用程序。
 * 在尽可能少访问主机的情况下（例如用户文件或网络访问）运行应用程序。

In the long run the sandboxing aspect is very important as it allow you to trust the applications less, which is important for users of third party applications. It also gives the user some level of protection against things that were historically not handled by the security system on Unix (which is primarily focused on protecting the system installation against the user).
从长远来看，沙箱很重要，它可以让您不用关心应用程序的安全问题，这对于第三方应用程序的用户是很重要的。它还为用户提供了一定程度的保护，防止那些Unix历史上安全系统未处理事件对系统造成影响（主要用于保护系统安装，防范用户影响）。
The sandboxing is done with a set of technologies, including:

 * cgroups
 * namespaces
 * Wayland (because X11 is inherently insecure)

However, sandboxing requires a lot of changes to applications and new APIs for sandboxed access to resources. So, in the short term the Flatpak initiative will focus on the first goal. Lennart Poettering has posted some documents ([here](http://0pointer.net/blog/revisiting-how-we-put-together-linux-systems.html) and [here](https://docs.google.com/document/d/1QTgxakyUVFMkvr-xFY2Xg9lYjcJLd6kPTl3Ij5_dL7Q/edit) that describe how this could work, and we're using many of these ideas.

For details see [sandbox implementation](../wiki/Sandbox).

## Project information

### Who

Flatpak has been mainly driven by Alex Larsson, with some help from Matthias Clasen, David King, and others.

### Where

Places where Flatpak discussion takes place:

 * Mailing list: http://lists.freedesktop.org/mailman/listinfo/xdg-app
 * IRC: #flatpak on Freenode or #gnome-os on GimpNet

### What

Releases will appear at: https://github.com/flatpak/flatpak/releases

Here is a list of [outstanding tasks](https://github.com/flatpak/flatpak/issues).

## Technical notes

 * [Sandbox implementation](../wiki/Sandbox)
 * [Application and runtime metadata](../wiki/Metadata)
 * [Application filesystem](../wiki/Filesystem)

## Host system requirements

OSTree uses hardlinks, but has otherwise very little requirements on the underlying filesystem.
The sandbox setup code is using kernel namespaces, the `clone()` syscall, seccomp filters, bind mounts, as well as cgroups and `systemd --user`.
In order to provide access to services like X11, Wayland, D-Bus or PulseAudio, these services must be present in the user session, of course.
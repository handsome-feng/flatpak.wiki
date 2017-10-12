# 调试

如下这些步骤有助于调试flatpak程序：

1、安装SDK，比如`flatpak --user install gnome-nightly org.gnome.Sdk`，这样就拥有了调试符号。你也可以根据具体情况省略`--user`选项或者替换repo地址。  
2、打开flatpak调试shell,比如使用sh: `flatpak run -d --command=sh org.gnome.Gitg`。你也可以选择不同的shell或者启动不同的程序。  
3、在shell中，运行`gdb gitg` 或者将`gitg`替换为你选择的程序。

# 调试一个失败的编译

如果你使用flatpak-builder时遇到某些模块莫名其妙的编译失败，你可以通过以下方式在编译树中得到一个shell:

```
host $ flatpak-builder --run appdir org.my.Manifest.json sh
sh-4.3$ cd /run/build/failed-modulename
```

现在你就在build目录的shell中，可以开始调试失败的原因了。

注意：只有编译失败的模块的build目录会在那里，如果你为flatpak-builder指定了`--keep-build-dirs`选项，你就可以看到其他的build目录。

# 运行/测试一个未安装的应用程序

如果你编译了一个应用程序，并且仅仅想测试它，你可以使用`flatpak build appdir bash`得到一个应用程序中的shell，然后测试它，而不需要把appdir export进一个repo，然后安装它，

注意：这将是一个典型的“构建”环境，因此该应用程序可能无法访问其请求的所有权限。如果需要这些，你必须再次手动指定它们。如果你使用flatpak-builder构建应用程序，你可以使用`flatpak-builder --run`帮助器，它将使用你在manifest中指定的finish-args自动调用`flatpak build`。

# 使用不同的runtime(运行时)测试程序

你可以使用不同的运行时来运行应用程序，比如，你可以使用如下方式使用最新的gnome运行时运行gedit：
```
flatpak run --runtime-version=master org.gnome.gedit
```
你也可以使用一个完全不同的运行时（但是是同一个版本）：
```
flatpak run --runtime=org.gnome.Sdk org.gnome.gedit
```
注意：如果你只是想使用sdk而不是上面所述的平台，更好的方式是使用`-d`。

# 降级

安装一个老版本(older build)的应用程序（或运行时）是可能的。目前，这涉及到ostree命令行工具。

Here is an example of it can be done. In the example, /var/lib/flatpak/ is the (system-wide) flatpak installation where the application is installed, recipes is the name of the remote, and app/org.gnome.Recipes/x86_64/master is the flatpak ref, which is used as the ostree branch name.

First, you pull older revisions into the ostree repository:

```
ostree --repo=/var/lib/flatpak/repo \
       pull --depth=250 --commit-metadata-only \
       recipes app/org.gnome.Recipes/x86_64/master
```
Then, you look for the commit you are interested in:

```
ostree --repo=/var/lib/flatpak/repo \
       log app/org.gnome.Recipes/x86_64/master
```

Finally, you deploy the commit:

```
flatpak update \
    --commit=ec07ad6c54e803d1428e5580426a41315e50a14376af033458e7a65bfb2b64f0 \
    org.gnome.Recipes
```

# Building 32-bit apps

Flatpak repositories can easily host builds for multiple architectures. An interesting case is hosting both
x86_64 and i386 builds in the same repository. Since it is very easy, here are the steps to do it:

Make sure you have the i386 version of the sdk installed:
```
flatpak install gnome org.gnome.Sdk/i386/3.24
```

Build your application like before, but add --arch=i386 to the flatpak-builder invokation:
```
flatpak-builder --force-clean --repo=repo --ccache \
                --arch=i386 \
                --gpg-homedir=gpg --gpg-sign=${RELEASE_GPG_KEY} \
                --from-git=git://git.gnome.org/recipes --from-git-branch=master \
                recipes flatpak/org.gnome.Recipes.json
```

Note that you only need to call flatpak build-update-repo once, after building all architectures:
```
flatpak-builder --force-clean --repo=repo --ccache \
                --gpg-homedir=gpg --gpg-sign=${RELEASE_GPG_KEY} \
                --from-git=git://git.gnome.org/recipes --from-git-branch=master \
                recipes flatpak/org.gnome.Recipes.json
flatpak-builder --force-clean --repo=repo --ccache \
                --arch=i386 \
                --gpg-homedir=gpg --gpg-sign=${RELEASE_GPG_KEY} \
                --from-git=git://git.gnome.org/recipes --from-git-branch=master \
                recipes flatpak/org.gnome.Recipes.json
flatpak build-update-repo --generate-static-deltas \
                          --gpg-homedir=gpg --gpg-sign=${RELEASE_GPG_KEY} \
                          repo
```

Note that if you use --require-changes when doing several builds for different architectures from the same git commit, you may see some scary git output in the log about 'detached HEADs' - those are safe to ignore here.
# Note for Buildroot
> [The Buildroot user manual](https://buildroot.org/downloads/manual/manual.html#_getting_started)

## quick start
**Important**: you can and should **build everything as a normal user**. 

The first step when using Buildroot is to create a configuration. Buildroot has a nice configuration tool similar to the one you can find in the [Linux kernel](http://www.kernel.org/) or in [BusyBox](http://www.busybox.net/).

```shell
make menuconfig # for the original curses-based configurator
make nconfig # for the new curses-based configurator
make xconfig # for the Qt-based configurator
make gconfig # for the GTK-based configurator
```

Once everything is configured, the configuration tool generates a `.config` file that contains the entire configuration. This file will be read by the top-level Makefile.

To start the build process, simply run:

```shell
make
```

By default, Buildroot does not support top-level parallel build, so running `make -jN` is not necessary.

The `make` command will generally perform the following steps:

*   download source files (as required);
*   configure, build and install the cross-compilation toolchain, or simply import an external toolchain;
*   configure, build and install selected target packages;
*   build a kernel image, if selected;
*   build a bootloader image, if selected;
*   create a root filesystem in selected formats.

Buildroot output is stored in a single directory, `output/`. This directory contains several subdirectories:

*   `images/` where all the images (kernel image, bootloader and root filesystem images) 
*   `build/` where all the components are built (this includes tools needed by Buildroot on the host and packages compiled for the target). This directory contains one subdirectory for each of these components.
*   `host/` contains both the tools built for the host, and the sysroot of the target toolchain. 
*   `staging/` is a symlink to the target toolchain sysroot inside `host/`, which exists for backwards compatibility.
*   `target/` which contains *almost* the complete root filesystem for the target: everything needed is present except the device files in `/dev/`. Also, it doesn’t have the correct permissions (e.g. setuid for the busybox binary). Therefore, this directory **should not be used on your target**. Instead, you should use one of the images built in the `images/` directory. If you need an extracted image of the root filesystem for booting over NFS, then use the tarball image generated in `images/` and extract it as root. Compared to `staging/`, `target/` contains only the files and libraries needed to run the selected target applications: the development files (headers, etc.) are not present, the binaries are stripped.

## community

*   [The Buildroot wiki page](http://elinux.org/Buildroot) is hosted on the [eLinux](http://elinux.org/) wiki.
*   [Buildroot bugtracker](https://gitlab.com/buildroot.org/buildroot/-/issues)

## buildroot configuration

All the configuration options in `make *config` have a help text providing details about the option.

The `make *config` commands also offer a search tool. Read the help message in the different frontend menus to know how to use it:

*   in *menuconfig*, the search tool is called by pressing `/`;
*   in *xconfig*, the search tool is called by pressing `Ctrl` + `f`.

The result of the search shows the help message of the matching items. In *menuconfig*, numbers in the left column provide a shortcut to the corresponding entry. Just type this number to directly jump to the entry, or to the containing menu in case the entry is not selectable due to a missing dependency.

### Cross-compilation toolchain

*   host compilation toolchain、host system
*   cross-compilation toolchain - a compilation toolchain that runs on your *host system* but generates code for your *target system* (and target processor).

Buildroot provides two solutions for the cross-compilation toolchain:

*   The **internal toolchain backend**, called `Buildroot toolchain` in the configuration interface.
*   The **external toolchain backend**, called `External toolchain` in the configuration interface.

The choice between these two solutions is done using the `Toolchain Type` option in the `Toolchain` menu. Once one solution has been chosen, a number of configuration options appear.

#### Internal toolchain backend

The *internal toolchain backend* is the backend where Buildroot builds by itself a cross-compilation toolchain

This backend supports several C libraries: [uClibc-ng](http://www.uclibc-ng.org/), [glibc](http://www.gnu.org/software/libc/libc.html) and [musl](http://www.musl-libc.org/).

Once you have selected this backend, a number of options appear. The most important ones allow to:

*   Change the version of the Linux kernel headers used to build the toolchain. 
    *   the version of the Linux kernel headers used to build your toolchain do not need to match *exactly* the version of the Linux kernel you intend to run on your embedded system.
    *   They only need to have a version equal or older to the version of the Linux kernel you intend to run. If you use kernel headers that are more recent than the Linux kernel you run on your embedded system, then the C library might be using interfaces that are not provided by your Linux kernel.
*   Change the version of the GCC compiler, binutils and the C library
    *   Binutils 是一个工具包，除了 `as` 和 `ld`，还包含许多用于分析和操作二进制文件的实用程序，例如：
        *   **`objdump`**：显示目标文件的信息（反汇编等）。
        *   **`nm`**：列出目标文件中的符号。
        *   **`strip`**：丢弃符号信息（常用于减小文件体积）。
        *   **`ar`**：创建、修改归档文件（如静态库）
*   Select a number of toolchain options (uClibc only)

It is worth noting that whenever one of those options is modified, then the entire toolchain and system must be rebuilt.

Advantages of this backend:

*   Well integrated with Buildroot
*   Fast, only builds what’s necessary

Drawbacks of this backend:

*   Rebuilding the toolchain is needed when doing `make clean`, which takes time. If you’re trying to reduce your build time, consider using the *External toolchain backend*.

#### External toolchain backend

The *external toolchain backend* allows to use existing pre-built cross-compilation toolchains. Buildroot knows about a number of well-known cross-compilation toolchains (from [Linaro](http://www.linaro.org/) for ARM, [Sourcery CodeBench](http://www.mentor.com/embedded-software/sourcery-tools/sourcery-codebench/editions/lite-edition/) for ARM, x86-64, PowerPC, and MIPS, and is capable of downloading them automatically, or it can be pointed to a custom toolchain, either available for download or installed locally.

you have three solutions to use an external toolchain:

*   Use a predefined external toolchain profile, and let Buildroot download, extract and install the toolchain. Buildroot already knows about a few CodeSourcery and Linaro toolchains. Just select the toolchain profile in `Toolchain` from the available ones. This is definitely the easiest solution.
*   Use a predefined external toolchain profile, but instead of having Buildroot download and extract the toolchain, you can tell Buildroot where your toolchain is already installed on your system. Just select the toolchain profile in `Toolchain` through the available ones, unselect `Download toolchain automatically`, and fill the `Toolchain path` text entry with the path to your cross-compiling toolchain.
*   Use a completely custom external toolchain. This is particularly useful for toolchains generated using crosstool-NG or with Buildroot itself. To do this, select the `Custom toolchain` solution in the `Toolchain` list. You need to fill the `Toolchain path`, `Toolchain prefix` and `External toolchain C library` options. Then, you have to tell Buildroot what your external toolchain supports. If your external toolchain uses the *glibc* library, you only have to tell whether your toolchain supports C++ or not and whether it has built-in RPC support. If your external toolchain uses the *uClibc* library, then you have to tell Buildroot if it supports RPC, wide-char, locale, program invocation, threads and C++. At the beginning of the execution, Buildroot will tell you if the selected options do not match the toolchain configuration.

We do not support toolchains or SDK generated by OpenEmbedded or Yocto, because these toolchains are not pure toolchains (i.e. just the compiler, binutils, the C and C++ libraries). Instead these toolchains come with a very large set of pre-compiled libraries and programs. Therefore, Buildroot cannot import the *sysroot* of the toolchain, as it would contain hundreds of megabytes of pre-compiled libraries that are normally built by Buildroot.

We also do not support using the distribution toolchain (i.e. the gcc/binutils/C library installed by your distribution) as the toolchain to build software for the target.

If you want to generate a custom toolchain for your project, that can be used as an external toolchain in Buildroot, our recommendation is to build it either with Buildroot itself (see [Section 6.1.3, “Build an external toolchain with Buildroot”](https://buildroot.org/downloads/manual/manual.html#build-toolchain-with-buildroot "6.1.3. Build an external toolchain with Buildroot")) or with [crosstool-NG](http://crosstool-ng.org/).

Advantages of this backend:

*   Allows to use well-known and well-tested cross-compilation toolchains.
*   Avoids the build time of the cross-compilation toolchain, which is often very significant in the overall build time of an embedded Linux system.

Drawbacks of this backend:

*   If your pre-built external toolchain has a bug, may be hard to get a fix from the toolchain vendor, unless you build your external toolchain by yourself using Buildroot or Crosstool-NG.

#### Build an external toolchain with Buildroot

The Buildroot internal toolchain option can be used to create an external toolchain. Here are a series of steps to build an internal toolchain and package it up for reuse by Buildroot itself (or other projects).

Create a new Buildroot configuration, with the following details:

*   Select the appropriate **Target options** for your target CPU architecture
*   In the **Toolchain** menu, keep the default of **Buildroot toolchain** for **Toolchain type**, and configure your toolchain as desired
*   In the **System configuration** menu, select **None** as the **Init system** and **none** as **/bin/sh**
*   In the **Target packages** menu, disable **BusyBox**
*   In the **Filesystem images** menu, disable **tar the root filesystem**

Then, we can trigger the build, and also ask Buildroot to generate a SDK. This will conveniently generate for us a tarball which contains our toolchain:

```shell
make sdk
```

This produces the SDK tarball in `$(O)/images`, with a name similar to `arm-buildroot-linux-uclibcgnueabi_sdk-buildroot.tar.gz`. Save this tarball, as it is now the toolchain that you can re-use as an external toolchain in other Buildroot projects.

In those other Buildroot projects, in the **Toolchain** menu:

*   Set **Toolchain type** to **External toolchain**
*   Set **Toolchain** to **Custom toolchain**
*   Set **Toolchain origin** to **Toolchain to be downloaded and installed**
*   Set **Toolchain URL** to `file:///path/to/your/sdk/tarball.tar.gz`

External toolchain wrapper:

When using an external toolchain, Buildroot generates a wrapper program, that transparently passes the appropriate options (according to the configuration) to the external toolchain programs. In case you need to debug this wrapper to check exactly what arguments are passed, you can set the environment variable `BR2_DEBUG_WRAPPER` to either one of:

*   `0`, empty or not set: no debug
*   `1`: trace all arguments on a single line
*   `2`: trace one argument per line

### /dev management

On a Linux system, the `/dev` directory contains special files, called *device files*, that allow userspace applications to access the hardware devices managed by the Linux kernel. Without these *device files*, your userspace applications would not be able to use the hardware devices, even if they are properly recognized by the Linux kernel.

Under `System configuration`, `/dev management`, Buildroot offers four different solutions to handle the `/dev` directory :

*   The first solution is \*\*Static using device table. \*\*there is nothing that will automatically create and remove those device files when hardware devices are added or removed from the system. Buildroot therefore creates a standard set of device files using a *device table*, the default one being stored in `system/device_table_dev.txt` in the Buildroot source code. ...
*   The second solution is **Dynamic using devtmpfs only**. When mounted in `/dev`, this virtual filesystem will automatically make *device files* appear and disappear as hardware devices are added and removed from the system. Using *devtmpfs* requires the following kernel configuration options to be enabled: `CONFIG_DEVTMPFS` and `CONFIG_DEVTMPFS_MOUNT`. When Buildroot is in charge of building the Linux kernel for your embedded device, it makes sure that those two options are enabled. However, if you build your Linux kernel outside of Buildroot, then it is your responsibility to enable those two options (if you fail to do so, your Buildroot system will not boot).
*   The third solution is **Dynamic using devtmpfs + mdev**. This method also relies on the *devtmpfs* virtual filesystem, but adds the `mdev` userspace utility on top of it.

    *   `mdev` is a program part of BusyBox that the kernel will call every time a device is added or removed.
    *   Thanks to the `/etc/mdev.conf` configuration file, `mdev` can be configured to for example, set specific permissions or ownership on a device file, call a script or application whenever a device appears or disappear, etc. 
    *   Basically, it allows *userspace* to react on device addition and removal events.
    *   `mdev` can for example be used to automatically load kernel modules when devices appear on the system.

        `mdev` is also important if you have devices that require a firmware, as it will be responsible for pushing the firmware contents to the kernel.
    *   `mdev` is a lightweight implementation (with fewer features) of `udev`. For more details about `mdev` and the syntax of its configuration file, see <http://git.busybox.net/busybox/tree/docs/mdev.txt>.
*   The fourth solution is **Dynamic using devtmpfs + eudev**. This method also relies on the *devtmpfs* virtual filesystem detailed above, but adds the `eudev` userspace daemon on top of it. `eudev` is a daemon that runs in the background, and gets called by the kernel when a device gets added or removed from the system. It is a more heavyweight solution than `mdev`, but provides higher flexibility. `eudev` is a standalone version of `udev`, the original userspace daemon used in most desktop Linux distributions, which is now part of Systemd. For more details, see <http://en.wikipedia.org/wiki/Udev>.

Note that if `systemd` is chosen as init system, /dev management will be performed by the `udev` program provided by `systemd`.

### init system

The *init* program is the first userspace program started by the kernel (it carries the PID number 1), and is responsible for starting the userspace services and programs (for example: web server, graphical applications, other network servers, etc.).

Buildroot allows to use three different types of init systems, which can be chosen from `System configuration`, `Init system`:

*   The first solution is **BusyBox**.

    *   Amongst many programs, BusyBox has an implementation of a basic `init` program, which is sufficient for most embedded systems. 
    *   Enabling the `BR2_INIT_BUSYBOX` will ensure BusyBox will build and install its `init` program. This is the default solution in Buildroot. 
    *   The BusyBox `init` program will read the `/etc/inittab` file at boot to know what to do. The syntax of this file can be found in <http://git.busybox.net/busybox/tree/examples/inittab> (note that BusyBox `inittab` syntax is special: do not use a random `inittab` documentation from the Internet to learn about BusyBox `inittab`). The default `inittab` in Buildroot is stored in `package/busybox/inittab`. 
    *   Apart from mounting a few important filesystems, the main job the default inittab does is to start the `/etc/init.d/rcS` shell script, and start a `getty` program (which provides a login prompt).
*   The second solution is **systemV**.

    *   This solution uses the old traditional *sysvinit* program, packed in Buildroot in `package/sysvinit`.
    *   This was the solution used in most desktop Linux distributions, until they switched to more recent alternatives such as Upstart or Systemd
    *   `sysvinit` also works with an `inittab` file (which has a slightly different syntax than the one from BusyBox). The default `inittab` installed with this init solution is located in `package/sysvinit/inittab`.
*   The third solution is **systemd**.

    *   `systemd` is the new generation init system for Linux. It does far more than traditional *init* programs: aggressive parallelization capabilities...
    *   `systemd` will be useful on relatively complex embedded systems, for example the ones requiring D-Bus and services communicating between each other. 
    *   It is worth noting (注意) that `systemd` brings a fairly big number of large dependencies: `dbus`, `udev` and more. For more details about `systemd`, see <http://www.freedesktop.org/wiki/Software/systemd>.

The solution recommended by Buildroot developers is to use the **BusyBox init** as it is sufficient for most embedded systems. **systemd** can be used for more complex situations.

## Configuration of other components

Before attempting to modify any of the components below, make sure you have already configured Buildroot itself, and have enabled the corresponding package.

BusyBox

*   If you already have a BusyBox configuration file, you can directly specify this file in the Buildroot configuration, using `BR2_PACKAGE_BUSYBOX_CONFIG`. Otherwise, Buildroot will start from a default BusyBox configuration file.
*   To make subsequent changes to the configuration, use `make busybox-menuconfig` to open the BusyBox configuration editor.
*   It is also possible to specify a BusyBox configuration file through an environment variable, although this is not recommended. Refer to [Section 8.6, “Environment variables”](https://buildroot.org/downloads/manual/manual.html#env-vars "8.6. Environment variables") for more details.

uClibc

*   略

Linux kernel

*   略

Barebox

*   略

U-Boot

*   略

## General Buildroot usage

### *make* tips

This is a collection of tips that help you make the most of Buildroot.

Display all commands executed by make:
```shell
make V=1 <target>
```

Display the list of boards with a defconfig:
```shell
make list-defconfigs
```

Display all available targets: 
```shell
make help
```

Not all targets are always available, some settings in the `.config` file may hide some targets:

*   `busybox-menuconfig` only works when `busybox` is enabled;
*   `linux-menuconfig` and `linux-savedefconfig` only work when `linux` is enabled;
*   `uclibc-menuconfig` is only available when the uClibc C library is selected in the internal toolchain backend;
*   `barebox-menuconfig` and `barebox-savedefconfig` only work when the `barebox` bootloader is enabled.
*   `uboot-menuconfig` and `uboot-savedefconfig` only work when the `U-Boot` bootloader is enabled and the `uboot` build system is set to `Kconfig`.

Cleaning: Explicit cleaning is required when any of the architecture or toolchain configuration options are changed.

To delete all build products (including build directories, host, staging and target trees, the images and the toolchain):
```shell
make clean
```

Generating the manual: The present manual sources are located in the *docs/manual* directory. To generate the manual:
```shell
make manual-clean
make manual
```

The manual outputs will be generated in *output/docs/manual*.

Resetting Buildroot for a new target: To delete all build products as well as the configuration:
```shell
make distclean
```

Notes: If `ccache` is enabled, running `make clean` or `distclean` does not empty the compiler cache used by Buildroot. To delete it, refer to [Section 8.14.3, “Using `ccache` in Buildroot”](https://buildroot.org/downloads/manual/manual.html#ccache "8.14.3. Using ccache in Buildroot").

Dumping the internal make variables: One can dump the variables known to make, along with their values:
```shell
make -s printvars VARS='VARIABLE1 VARIABLE2'
VARIABLE1=value_of_variable
VARIABLE2=value_of_variable
```

It is possible to tweak the output using some variables:

*   `VARS` will limit the listing to variables which names match the specified make-patterns - this must be set else nothing is printed
*   `QUOTED_VARS`, if set to `YES`, will single-quote the value
*   `RAW_VARS`, if set to `YES`, will print the unexpanded value

For example:

```shell
$ make -s printvars VARS=BUSYBOX_%DEPENDENCIES
BUSYBOX_DEPENDENCIES=skeleton toolchain
BUSYBOX_FINAL_ALL_DEPENDENCIES=skeleton toolchain
BUSYBOX_FINAL_DEPENDENCIES=skeleton toolchain
BUSYBOX_FINAL_PATCH_DEPENDENCIES=
BUSYBOX_RDEPENDENCIES=ncurses util-linux

$ make -s printvars VARS=BUSYBOX_%DEPENDENCIES QUOTED_VARS=YES
BUSYBOX_DEPENDENCIES='skeleton toolchain'
BUSYBOX_FINAL_ALL_DEPENDENCIES='skeleton toolchain'
BUSYBOX_FINAL_DEPENDENCIES='skeleton toolchain'
BUSYBOX_FINAL_PATCH_DEPENDENCIES=''
BUSYBOX_RDEPENDENCIES='ncurses util-linux'

$ make -s printvars VARS=BUSYBOX_%DEPENDENCIES RAW_VARS=YES
BUSYBOX_DEPENDENCIES=skeleton toolchain
BUSYBOX_FINAL_ALL_DEPENDENCIES=$(sort $(BUSYBOX_FINAL_DEPENDENCIES) $(BUSYBOX_FINAL_PATCH_DEPENDENCIES))
BUSYBOX_FINAL_DEPENDENCIES=$(sort $(BUSYBOX_DEPENDENCIES))
BUSYBOX_FINAL_PATCH_DEPENDENCIES=$(sort $(BUSYBOX_PATCH_DEPENDENCIES))
BUSYBOX_RDEPENDENCIES=ncurses util-linux
```

The output of quoted variables can be reused in shell scripts, for example:
```shell
$ eval $(make -s printvars VARS=BUSYBOX_DEPENDENCIES QUOTED_VARS=YES)
$ echo $BUSYBOX_DEPENDENCIES
skeleton toolchain
```

### Understanding when a full rebuild is necessary

Buildroot does not attempt to detect what parts of the system should be rebuilt when the system configuration is changed through `make menuconfig`, `make xconfig` or one of the other configuration tools. In some cases, Buildroot should rebuild the entire system, in some cases, only a specific subset of packages. 

Instead, it is the responsibility of the user to know when a full rebuild is necessary. As a hint, here are a few rules of thumb that can help you understand how to work with Buildroot:

*   When the target architecture configuration is changed, a complete rebuild is needed.
*   When the toolchain configuration is changed, a complete rebuild generally is needed.
*   When an additional package is added to the configuration, a full rebuild is not necessarily needed. Buildroot will detect that this package has never been built, and will build it. However, if this package is a library that can optionally be used by packages that have already been built, Buildroot will not automatically rebuild those. Either you know which packages should be rebuilt, and you can rebuild them manually, or you should do a full rebuild.
*   When a package is removed from the configuration, Buildroot does not do anything special. It does not remove the files installed by this package from the target root filesystem or from the toolchain *sysroot*. A full rebuild is needed to get rid of this package. However, generally you don’t necessarily need this package to be removed right now: you can wait for the next lunch break to restart the build from scratch.
*   When the sub-options of a package are changed, the package is not automatically rebuilt. After making such changes, rebuilding only this package is often sufficient, unless enabling the package sub-option adds some features to the package that are useful for another package which has already been built. Again, Buildroot does not track when a package should be rebuilt: once a package has been built, it is never rebuilt unless explicitly told to do so.
*   When a change to the root filesystem skeleton (骨架) is made, a full rebuild is needed.
*   When a package listed in `FOO_DEPENDENCIES` is rebuilt or removed, the package `foo` is not automatically rebuilt. For example, if a package `bar` is listed in `FOO_DEPENDENCIES` with `FOO_DEPENDENCIES = bar` and the configuration of the `bar` package is changed, the configuration change would not result in a rebuild of package `foo` automatically. In this scenario, you may need to either rebuild any packages in your build which reference `bar` in their `DEPENDENCIES`, or perform a full rebuild to ensure any `bar` dependent packages are up to date.

Generally speaking, when you’re facing a build error and you’re unsure of the potential consequences of the configuration changes you’ve made, do a full rebuild. 

For reference, a full rebuild is achieved by running:
```shell
$ make clean all
```

### Understanding how to rebuild packages

Removing a package is unsupported by Buildroot without rebuilding from scratch (Buildroot 不支持直接删除软件包，必须从头重新构建). 

The easiest way to rebuild a single package from scratch is to remove its build directory in `output/build`. Buildroot will then re-extract, re-configure, re-compile and re-install this package from scratch. You can ask buildroot to do this with the `make <package>-dirclean` command.

On the other hand, if you only want to restart the build process of a package from its compilation step, you can run `make <package>-rebuild`. It will restart the compilation and installation of the package, but not from scratch: it basically re-executes `make` and `make install` inside the package, so it will only rebuild files that changed.

If you want to restart the build process of a package from its configuration step, you can run `make <package>-reconfigure`. It will restart the configuration, compilation and installation of the package.

While `<package>-rebuild` implies `<package>-reinstall` and `<package>-reconfigure` implies `<package>-rebuild`, these targets as well as `<package>` only act on the said package, and do not trigger re-creating the root filesystem image. If re-creating the root filesystem in necessary, one should in addition run `make` or `make all`.

### Offline builds

If you intend to do an offline build and just want to download all sources that you previously selected in the configurator (*menuconfig*, *nconfig*, *xconfig* or *gconfig*), then issue:

```shell
$ make source
```

You can now disconnect or copy the content of your `dl` directory to the build-host.

### Building out-of-tree

As default, everything built by Buildroot is stored in the directory `output` in the Buildroot tree.

Buildroot also supports building out of tree with a syntax similar to the Linux kernel. To use it, add `O=<directory>` to the make command line:
```shell
$ make O=/tmp/build menuconfig
```
Or:
```shell
$ cd /tmp/build; make O=$PWD -C path/to/buildroot menuconfig
```

All the output files will be located under `/tmp/build`. If the `O` path does not exist, Buildroot will create it.

**Note:** the `O` path can be either an absolute or a relative path, but if it’s passed as a relative path, it is important to note that it is interpreted relative to the main Buildroot source directory, **not** the current working directory.

When using out-of-tree builds, the Buildroot `.config` and temporary files are also stored in the output directory. This means that you can safely run multiple builds in parallel using the same source tree as long as they use unique output directories.

For ease of use, Buildroot generates a Makefile wrapper in the output directory - so after the first run, you no longer need to pass `O=<…>` and `-C <…>`, simply run (in the output directory):
```shell
$ make <target>
```

### Environment variables

Buildroot also honors some environment variables, when they are passed to `make` or set in the environment:

*   `HOSTCXX`, the host C++ compiler to use
*   `HOSTCC`, the host C compiler to use
*   `UCLIBC_CONFIG_FILE=<path/to/.config>`, path to the uClibc configuration file, used to compile uClibc, if an internal toolchain is being built. Note that the uClibc configuration file can also be set from the configuration interface, so through the Buildroot `.config` file; this is the recommended way of setting it.
*   `BUSYBOX_CONFIG_FILE=<path/to/.config>`, path to the BusyBox configuration file. Note that the BusyBox configuration file can also be set from the configuration interface, so through the Buildroot `.config` file; this is the recommended way of setting it.
*   `BR2_CCACHE_DIR` to override the directory where Buildroot stores the cached files when using ccache.
*   `BR2_DL_DIR` to override the directory in which Buildroot stores/retrieves downloaded files. Note that the Buildroot download directory can also be set from the configuration interface, so through the Buildroot `.config` file. See [Section 8.14.4, “Location of downloaded packages”](https://buildroot.org/downloads/manual/manual.html#download-location "8.14.4. Location of downloaded packages") for more details on how you can set the download directory.
*   `BR2_GRAPH_ALT`, if set and non-empty, to use an alternate color-scheme in build-time graphs
*   `BR2_GRAPH_OUT` to set the filetype of generated graphs, either `pdf` (the default), or `png`.
*   `BR2_GRAPH_DEPS_OPTS` to pass extra options to the dependency graph; see [Section 8.10, “Graphing the dependencies between packages”](https://buildroot.org/downloads/manual/manual.html#graph-depends) for the accepted options
*   `BR2_GRAPH_DOT_OPTS` is passed verbatim as options to the `dot` utility to draw the dependency graph.
*   `BR2_GRAPH_SIZE_OPTS` to pass extra options to the size graph; see [Section 8.12, “Graphing the filesystem size contribution of packages”](https://buildroot.org/downloads/manual/manual.html#graph-size "8.12. Graphing the filesystem size contribution of packages") for the acepted options

An example that uses config files located in the toplevel directory and in your \$HOME:
```shell
$ make UCLIBC_CONFIG_FILE=uClibc.config BUSYBOX_CONFIG_FILE=$HOME/bb.config
```

If you want to use a compiler other than the default `gcc` or `g`++ for building helper-binaries on your host, then do
```shell
$ make HOSTCXX=g++-4.3-HEAD HOSTCC=gcc-4.3-HEAD
```

### Dealing efficiently with filesystem images

略

### Details about packages

Buildroot can produce a JSON blurb that describes the set of enabled packages in the current configuration, together with their dependencies, licenses and other metadata. This JSON blurb is produced by using the `show-info` make target:
```shell
make show-info
```

Buildroot can also produce information in the `show-info` format about all packages regardless of the configuration or architecture by using `show-info-all`. This is used for maintenance tasks that require information about every package in the tree, such as generating a full-tree SBOM for [https://security.buildroot.org](https://security.buildroot.org/). It does not require a `.config` file:
```shell
make show-info-all
```

Buildroot can also produce details about packages as HTML and JSON output using the `pkg-stats` make target. Amongst other things, these details include whether known CVEs (security vulnerabilities) affect the packages in your current configuration. It also shows if there is a newer upstream version for those packages.
```shell
make pkg-stats
```

### Generating CycloneDX SBOM

略

### Graphing the dependencies between packages

To generate a dependency graph of the full system you have compiled, simply run:
```shell
make graph-depends
```

You will find the generated graph in `output/graphs/graph-depends.pdf`.

If your system is quite large, the dependency graph may be too complex and difficult to read. It is therefore possible to generate the dependency graph just for a given package:
```shell
make <pkg>-graph-depends
```

You will find the generated graph in `output/graph/<pkg>-graph-depends.pdf`.

Note that the dependency graphs are generated using the `dot` tool from the *Graphviz* project, which you must have installed on your system to use this feature. In most distributions, it is available as the `graphviz` package.

By default, the dependency graphs are generated in the PDF format. However, by passing the `BR2_GRAPH_OUT` environment variable, you can switch to other output formats, such as PNG, PostScript or SVG. All formats supported by the `-T` option of the `dot` tool are supported.
```shell
BR2_GRAPH_OUT=svg make graph-depends
```

The `graph-depends` behaviour can be controlled by setting options in the `BR2_GRAPH_DEPS_OPTS` environment variable. The accepted options are:

*   `--depth N`, `-d N`, to limit the dependency depth to `N` levels. The default, `0`, means no limit.
*   `--stop-on PKG`, `-s PKG`, to stop the graph on the package `PKG`. `PKG` can be an actual package name, a glob, the keyword *virtual* (to stop on virtual packages), or the keyword *host* (to stop on host packages). The package is still present on the graph, but its dependencies are not.
*   `--exclude PKG`, `-x PKG`, like `--stop-on`, but also omits `PKG` from the graph.
*   `--transitive`, `--no-transitive`, to draw (or not) the transitive dependencies. The default is to not draw transitive dependencies.
*   `--colors R,T,H`, the comma-separated list of colors to draw the root package (`R`), the target packages (`T`) and the host packages (`H`). Defaults to: `lightblue,grey,gainsboro`
```shell
BR2_GRAPH_DEPS_OPTS='-d 3 --no-transitive --colors=red,green,blue' make graph-depends
```

### Graphing the build duration

When the build of a system takes a long time, it is sometimes useful to be able to understand which packages are the longest to build, to see if anything can be done to speed up the build. In order to help such build time analysis, Buildroot collects the build time of each step of each package, and allows to generate graphs from this data.

To generate the build time graph after a build, run:
```shell
make graph-build
```

This will generate a set of files in `output/graphs` :

*   `build.hist-build.pdf`, a histogram of the build time for each package, ordered in the build order.
*   `build.hist-duration.pdf`, a histogram of the build time for each package, ordered by duration (longest first)
*   `build.hist-name.pdf`, a histogram of the build time for each package, order by package name.
*   `build.pie-packages.pdf`, a pie chart of the build time per package
*   `build.pie-steps.pdf`, a pie chart of the global time spent in each step of the packages build process.

This `graph-build` target requires the Python Matplotlib and Numpy libraries to be installed (`python-matplotlib` and `python-numpy` on most distributions), and also the `argparse` module if you’re using a Python version older than 2.7 (`python-argparse` on most distributions).

By default, the output format for the graph is PDF, but a different format can be selected using the `BR2_GRAPH_OUT` environment variable. The only other format supported is PNG:
```shell
BR2_GRAPH_OUT=png make graph-build
```

### Graphing the filesystem size contribution of packages

To generate these data after a build, run:
```shell
make graph-size
```

This will generate:

*   `output/graphs/graph-size.pdf`, a pie chart of the contribution of each package to the overall root filesystem size
*   `output/graphs/package-size-stats.csv`, a CSV file giving the size contribution of each package to the overall root filesystem size
*   `output/graphs/file-size-stats.csv`, a CSV file giving the size contribution of each installed file to the package it belongs, and to the overall filesystem size.

...

### Top-level parallel build

Note: This section deals with a very experimental feature, which is known to break even in some non-unusual situations. Use at your own risk.

...

In order to use top-level parallel build, one must:

1.  Enable the option `BR2_PER_PACKAGE_DIRECTORIES` in the Buildroot configuration
2.  Use `make -jN` when starting the Buildroot build

...

### Advanced usage

#### Using the generated toolchain outside Buildroot

You may want to compile, for your target, your own programs or other software that are not packaged in Buildroot.In order to do this you can use the toolchain that was generated by Buildroot.

The toolchain generated by Buildroot is located by default in `output/host/`. The simplest way to use it is to add `output/host/bin/` to your PATH environment variable and then to use `ARCH-linux-gcc`, `ARCH-linux-objdump`, `ARCH-linux-ld`, etc.

Alternatively, Buildroot can also export the toolchain and the development files of all selected packages, as an SDK, by running the command `make sdk`. This generates a tarball of the content of the host directory `output/host/`, named `<TARGET-TUPLE>_sdk-buildroot.tar.gz` (which can be overridden by setting the environment variable `BR2_SDK_PREFIX`) and located in the output directory `output/images/`.

*   This tarball can then be distributed to application developers, when they want to develop their applications that are not (yet) packaged as a Buildroot package.
*   Upon extracting the SDK tarball, the user must run the script `relocate-sdk.sh` (located at the top directory of the SDK), to make sure all paths are updated with the new location.
*   Alternatively, if you just want to prepare the SDK without generating the tarball (e.g. because you will just be moving the `host` directory, or will be generating the tarball on your own), Buildroot also allows you to just prepare the SDK with `make prepare-sdk` without actually generating a tarball.

For your convenience, by selecting the option `BR2_PACKAGE_HOST_ENVIRONMENT_SETUP`, you can get a `environment-setup` script installed in `output/host/` and therefore in your SDK. This script can be sourced with `. your/sdk/path/environment-setup` to export a number of environment variables that will help cross-compile your projects using the Buildroot SDK: the `PATH` will contain the SDK binaries, standard *autotools* variables will be defined with the appropriate values, and `CONFIGURE_FLAGS` will contain basic `./configure` options to cross-compile *autotools* projects. It also provides some useful commands. Note however that once this script is sourced, the environment is setup only for cross-compilation, and no longer for native compilation.

#### Using `gdb` in Buildroot

Buildroot allows to do cross-debugging, where the debugger runs on the build machine and communicates with `gdbserver` on the target to control the execution of the program.

To achieve this:

*   If you are using an *internal toolchain* (built by Buildroot), you must enable `BR2_PACKAGE_HOST_GDB`, `BR2_PACKAGE_GDB` and `BR2_PACKAGE_GDB_SERVER`. This ensures that both the cross gdb and gdbserver get built, and that gdbserver gets installed to your target.
*   If you are using an *external toolchain*, you should enable `BR2_TOOLCHAIN_EXTERNAL_GDB_SERVER_COPY`, which will copy the gdbserver included with the external toolchain to the target. If your external toolchain does not have a cross gdb or gdbserver, it is also possible to let Buildroot build them, by enabling the same options as for the *internal toolchain backend*.

Now, to start debugging a program called `foo`, you should run on the target:
```shell
gdbserver :2345 foo
```

This will cause `gdbserver` to listen on TCP port 2345 for a connection from the cross gdb.

Then, on the host, you should start the cross gdb using the following command line:
```shell
<buildroot>/output/host/bin/<tuple>-gdb -ix <buildroot>/output/staging/usr/share/buildroot/gdbinit foo
```

Of course, `foo` must be available in the current directory, built with debugging symbols. Typically you start this command from the directory where `foo` is built (and not from `output/target/` as the binaries in that directory are stripped).

The `<buildroot>/output/staging/usr/share/buildroot/gdbinit` file will tell the cross gdb where to find the libraries of the target.

Finally, to connect to the target from the cross gdb:
```shell
(gdb) target remote <target ip address>:2345
```

#### Using `ccache` in Buildroot

[ccache](http://ccache.samba.org/) is a compiler cache. It stores the object files resulting from each compilation process, and is able to skip future compilation of the same source file (with same compiler and same arguments) by using the pre-existing object files. When doing almost identical builds from scratch a number of times, it can nicely speed up the build process.

`ccache` support is integrated in Buildroot. You just have to enable `Enable compiler cache` in `Build options`. This will automatically build `ccache` and use it for every host and target compilation.

The cache is located in the directory defined by the `BR2_CCACHE_DIR` configuration option, which defaults to `$HOME/.buildroot-ccache`. This default location is outside of Buildroot output directory so that it can be shared by separate Buildroot builds. If you want to get rid of the cache, simply remove this directory.

You can get statistics on the cache (its size, number of hits, misses, etc.) by running `make ccache-stats`.

...

##### Location of downloaded packages

The various tarballs that are downloaded by Buildroot are all stored in `BR2_DL_DIR`, which by default is the `dl` directory. If you want to keep a complete version of Buildroot which is known to be working with the associated tarballs, you can make a copy of this directory. This will allow you to regenerate the toolchain and the target filesystem with exactly the same versions.

If you maintain several Buildroot trees, it might be better to have a shared download location. This can be achieved by pointing the `BR2_DL_DIR` environment variable to a directory. If this is set, then the value of `BR2_DL_DIR` in the Buildroot configuration is overridden. The following line should be added to `<~/.bashrc>`.
```shell
export BR2_DL_DIR=<shared download location>
```

The download location can also be set in the `.config` file, with the `BR2_DL_DIR` option. Unlike most options in the .config file, this value is overridden by the `BR2_DL_DIR` environment variable.

#### Package-specific *make* targets

Running `make <package>` builds and installs that particular package and its dependencies.

For packages relying on the Buildroot infrastructure, there are numerous special make targets that can be called independently like this:
```shell
make <package>-<target>
```

The package build targets are (in the order they are executed):

| command/target    | Description                                                                                    |
| :---------------- | :--------------------------------------------------------------------------------------------- |
| `source`          | Fetch the source (download the tarball, clone the source repository, etc)                      |
| `depends`         | Build and install all dependencies required to build the package                               |
| `extract`         | Put the source in the package build directory (extract the tarball, copy the source, etc)      |
| `patch`           | Apply the patches, if any                                                                      |
| `configure`       | Run the configure commands, if any                                                             |
| `build`           | Run the compilation commands                                                                   |
| `install-staging` | **target package:** Run the installation of the package in the staging directory, if necessary |
| `install-target`  | **target package:** Run the installation of the package in the target directory, if necessary  |
| `install`         | **target package:** Run the 2 previous installation commands                                   |

Additionally, there are some other useful make targets:

| command/target            | Description                                                                                                                                                                                                                       |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `show-depends`            | Displays the first-order dependencies required to build the package                                                                                                                                                               |
| `show-recursive-depends`  | Recursively displays the dependencies required to build the package                                                                                                                                                               |
| `show-rdepends`           | Displays the first-order reverse dependencies of the package (i.e packages that directly depend on it)                                                                                                                            |
| `show-recursive-rdepends` | Recursively displays the reverse dependencies of the package (i.e the packages that depend on it, directly or indirectly)                                                                                                         |
| `graph-depends`           | Generate a dependency graph of the package, in the context of the current Buildroot configuration. See [this section](https://buildroot.org/downloads/manual/manual.html#graph-depends) for more details about dependency graphs. |
| `graph-rdepends`          | Generate a graph of this package reverse dependencies (i.e the packages that depend on it, directly or indirectly)                                                                                                                |
| `graph-both-depends`      | Generate a graph of this package in both directions (i.e the packages that depend on it and on which it depends, directly or indirectly)                                                                                          |
| `dirclean`                | Remove the whole package build directory                                                                                                                                                                                          |
| `reinstall`               | Re-run the install commands                                                                                                                                                                                                       |
| `rebuild`                 | Re-run the compilation commands - this only makes sense when using the `OVERRIDE_SRCDIR` feature or when you modified a file directly in the build directory                                                                      |
| `reconfigure`             | Re-run the configure commands, then rebuild - this only makes sense when using the `OVERRIDE_SRCDIR` feature or when you modified a file directly in the build directory                                                          |

#### Using Buildroot during development

However, if one uses Buildroot during the development of certain components of the system, this behavior is not very convenient: one would instead like to make a small change to the source code of one package, and be able to quickly rebuild the system with Buildroot.

Making changes directly in `output/build/<package>-<version>` is not an appropriate solution, because this directory is removed on `make clean`.

Therefore, Buildroot provides a specific mechanism for this use case: the `<pkg>_OVERRIDE_SRCDIR` mechanism. Buildroot reads an *override* file, which allows the user to tell Buildroot the location of the source for certain packages.

The default location of the override file is `$(CONFIG_DIR)/local.mk`, as defined by the `BR2_PACKAGE_OVERRIDE_FILE` configuration option. `$(CONFIG_DIR)` is the location of the Buildroot `.config` file, so `local.mk` by default lives side-by-side with the `.config` file, which means:

*   In the top-level Buildroot source directory for in-tree builds (i.e., when `O=` is not used)
*   In the out-of-tree directory for out-of-tree builds (i.e., when `O=` is used)

If a different location than these defaults is required, it can be specified through the `BR2_PACKAGE_OVERRIDE_FILE` configuration option.

In this *override* file, Buildroot expects to find lines of the form:
```shell
<pkg1>_OVERRIDE_SRCDIR = /path/to/pkg1/sources
<pkg2>_OVERRIDE_SRCDIR = /path/to/pkg2/sources
```

For example:
```shell
LINUX_OVERRIDE_SRCDIR = /home/bob/linux/
BUSYBOX_OVERRIDE_SRCDIR = /home/bob/busybox/
```

When Buildroot finds that for a given package, an `<pkg>_OVERRIDE_SRCDIR` has been defined, it will no longer attempt to download, extract and patch the package. Instead, it will directly use the source code available in the specified directory and `make clean` will not touch this directory. This allows to point Buildroot to your own directories, that can be managed by Git, Subversion, or any other version control system. To achieve this, Buildroot will use *rsync* to copy the source code of the component from the specified `<pkg>_OVERRIDE_SRCDIR` to `output/build/<package>-custom/`.

This mechanism is best used in conjunction with the `make <pkg>-rebuild` and `make <pkg>-reconfigure` targets. A `make <pkg>-rebuild all` sequence will *rsync* the source code from `<pkg>_OVERRIDE_SRCDIR` to `output/build/<package>-custom` (thanks to *rsync*, only the modified files are copied), and restart the build process of just this package.

In the example of the `linux` package above, the developer can then make a source code change in `/home/bob/linux` and then run:
```shell
make linux-rebuild all
```

and in a matter of seconds gets the updated Linux kernel image in `output/images`. Similarly, a change can be made to the BusyBox source code in `/home/bob/busybox`, and after:
```shell
make busybox-rebuild all
```

the root filesystem image in `output/images` contains the updated BusyBox.

Source trees for big projects often contain hundreds or thousands of files which are not needed for building, but will slow down the process of copying the sources with *rsync*. Optionally, it is possible define `<pkg>_OVERRIDE_SRCDIR_RSYNC_EXCLUSIONS` to skip syncing certain files from the source tree. For example, when working on the `webkitgtk` package, the following will exclude the tests and in-tree builds from a local WebKit source tree:
```shell
WEBKITGTK_OVERRIDE_SRCDIR = /home/bob/WebKit
WEBKITGTK_OVERRIDE_SRCDIR_RSYNC_EXCLUSIONS = \
    --exclude JSTests --exclude ManualTests --exclude PerformanceTests \
    --exclude WebDriverTests --exclude WebKitBuild --exclude WebKitLibraries \
    --exclude WebKit.xcworkspace --exclude Websites --exclude Examples
```

By default, Buildroot skips syncing of VCS artifacts (e.g., the **.git** and **.svn** directories). Some packages prefer to have these VCS directories available during build, for example for automatically determining a precise commit reference for version information. To undo this built-in filtering at a cost of a slower speed, add these directories back:
```shell
LINUX_OVERRIDE_SRCDIR_RSYNC_EXCLUSIONS = --include .git
```
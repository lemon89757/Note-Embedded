# ubuntu 根文件系统

## 获取
[ubuntu base 下载](http://cdimage.ubuntu.com/ubuntu-base/releases/)

下载 [20.04 版本](http://cdimage.ubuntu.com/ubuntu-base/releases/20.04/release/ubuntu-base-20.04.1-base-armhf.tar.gz)

## 构建
1. 解压
    ```shell
    tar -zxf ubuntu-base-20.04.1-base-armhf.tar.gz -C /path/to/rootfs-ubuntu/
    # ubuntu 根文件系统下的内容：
    # bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
    ```
2. 配置
   - 在 *PC* 的 *ubuntu* 上安装 *qemu* 工具：
    ```shell
    sudo apt-get install qemu-user-static
    # 将安装的 qemu-user-static 拷贝至 ubuntu base 目录中
    sudo cp /usr/bin/qemu-arm-static /path/to/rootfs-ubuntu/usr/bin
    ```
   - 设置软件源
     - 将 *Ubuntu* 主机下的 *DNS* 配置文件 `/etc/resolv.conf` 拷贝到根文件系统中
        ```shell
        sudo cp /etc/resolv.conf /path/to/rootfs-ubuntu/etc/resolv.conf
        ```
     - 在 `/path/to/rootfs-ubuntu/etc/apt/sources.list` 文件内添加如下内容（中科大软件源）。需要注意的是，使用对应 *ubuntu* 版本的 *ARM* 源。*ubuntu-ports* 路径通常是为 *ARM* 等架构准备的，如果系统是普通的 *x86/amd64* 架构，需要将 *URL* 中的 *ubuntu-ports* 去掉，改为 *http://mirrors.ustc.edu.cn/ubuntu/*
        ```txt
        deb http://mirrors.ustc.edu.cn/ubuntu-ports/ focal main multiverse restricted universe
        deb http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-backports main multiverse restricted universe
        deb http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-proposed main multiverse restricted universe
        deb http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-security main multiverse restricted universe
        deb http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-updates main multiverse restricted universe
        deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ focal main multiverse restricted universe
        deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-backports main multiverse restricted universe
        deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-proposed main multiverse restricted universe
        deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-security main multiverse restricted universe
        deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ focal-updates main multiverse restricted universe
        ```
   - 在主机挂载并配置根文件系统
     - 在主机挂载根文件系统：需要挂载 *proc、sys、dev、dev/pts* 等文件系统，并使用 `chroot` 将主机的根文件系统切换到前面制作的根文件系统中
     - 挂载脚本：
        ```shell
        #!/bin/bash
        echo "MOUNTING"
        sudo mount -t proc /proc    /path/to/rootfs-ubuntu/proc
        sudo mount -t sysfs /sys    /path/to/rootfs-ubuntu/sys
        sudo mount -o bind /dev     /path/to/rootfs-ubuntu/dev
        sudo mount -o bind /dev/pts /path/to/rootfs-ubuntu/dev/pts
        sudo chroot /path/to/rootfs-ubuntu
        ```
     - 卸载脚本
        ```shell
        #!/bin/bash
        echo "UNMOUNTING"
        sudo umount /path/to/rootfs-ubuntu/proc
        sudo umount /path/to/rootfs-ubuntu/sys
        sudo umount /path/to/rootfs-ubuntu/dev/pts
        sudo umount /path/to/rootfs-ubuntu/dev
        ```
     - 给予两个脚本可执行权限
     - 运行 *mount.sh*
     - 在当前 *PC* 上挂载好 *rootfs-ubuntu* 根文件系统后，安装常用命令的软件：
        ```shell
        apt update
        apt install sudo vim kmod net-tools ethtool ifupdown language-pack-en-base rsyslog htop iputils-ping
        ```
        - 试着运行 `sudo apt-get update`，但输出错误信息：*bash: sudo: command not found* (*Ubuntu Base* 镜像为了追求最小体积，只包含了最核心的运行时库和包管理器（*apt*），像 *sudo、vim、net-tools* 这类工具都被剥离了)
        - `apt update` 时的错误：
            ```shell
            root@melodic-Lenovo-Legion-R7000P2021:/# apt-get update
            Get:1 http://mirrors.ustc.edu.cn/ubuntu-ports focal InRelease [265 kB]
            Get:2 http://ports.ubuntu.com/ubuntu-ports focal InRelease [265 kB]
            Get:3 http://mirrors.ustc.edu.cn/ubuntu-ports focal-backports InRelease [128 kB]
            Err:1 http://mirrors.ustc.edu.cn/ubuntu-ports focal InRelease
            Couldn't create temporary file /tmp/apt.conf.rKSUDM for passing config to apt-key
            Err:3 http://mirrors.ustc.edu.cn/ubuntu-ports focal-backports InRelease
            Couldn't create temporary file /tmp/apt.conf.TOdALX for passing config to apt-key
            Get:4 http://mirrors.ustc.edu.cn/ubuntu-ports focal-proposed InRelease [277 kB]
            Err:4 http://mirrors.ustc.edu.cn/ubuntu-ports focal-proposed InRelease
            Couldn't create temporary file /tmp/apt.conf.x1HmM7 for passing config to apt-key
            Get:5 http://mirrors.ustc.edu.cn/ubuntu-ports focal-security InRelease [128 kB]
            Err:5 http://mirrors.ustc.edu.cn/ubuntu-ports focal-security InRelease
            ...
            ```
            - 错误核心是 `/tmp` 目录权限不正确，导致 *apt* 无法创建临时文件来验证软件源的 *GPG* 签名，进而报出“仓库未签名”的连锁错误
            - 在终端中运行：`chmod 1777 /tmp`
            - 是 1777，而不是 777 的原因：`/tmp` 是系统临时目录，需要让所有用户都能写入，但同时必须防止用户删除他人的文件。1777 权限中的 1 代表粘滞位（*Sticky Bit*），它确保了只有文件的所有者（或 *root*）才能删除或重命名该文件。这是 *Linux* 系统的标准安全设置。如果只设为 777，任何用户都可以删除他人放在 `/tmp` 里的文件，存在安全隐患
        - 还需要安装另外两个包：`apt-get install systemd-sysv udev`
          - *systemd-sysv* 未安装时，在后续创建软链接时，在 `/lib/systemd/system/` 下不存在对应的文件
          - *udev* 未安装时，串口终端超时：
            ```shell
            [  OK  ] Started System Logging Service.
            [  OK  ] Finished Permit User Sessions.
            [  OK  ] Started Getty on tty1.
            [  OK  ] Started Login Service.
            [  OK  ] Finished Remove Stale Onli…ext4 Metadata Check Snapshots.
            [  OK  ] Started Dispatcher daemon for systemd-networkd.
            [ TIME ] Timed out waiting for device /dev/ttymxc0.
            [DEPEND] Dependency failed for Serial Getty on ttymxc0.
            [  OK  ] Reached target Login Prompts.
            [  OK  ] Reached target Multi-User System.
            [  OK  ] Reached target Graphical Interface.
                    Starting Update UTMP about System Runlevel Changes...
            [  OK  ] Finished Update UTMP about System Runlevel Changes.
            ```
     - 设置 *root* 用户密码
        ```shell
        passwd root
        # 根据提示操作
        ```
     - 设置本机名称和 IP 地址
        ```shell
        echo "imx6ull" > /etc/hostname
        echo "127.0.0.1 localhost" >> /etc/hosts
        echo "127.0.0.1 imx6ull" >> /etc/hosts
        ```
     - 设置串口终端
        ```shell
        ln -s /lib/systemd/system/getty@.service /etc/systemd/system/getty.target.wants/getty@ttymxc0.service
        ```
        - 创建软连接，根据实际情况调整窗口名称，上述示例为 *ttymxc0*
        - 可能会因为相关目录不存在而导致错误。创建该目录，再次执行上述命令即可
        - 实际使用时，使用的命令是：`ln -s /lib/systemd/system/serial-getty@.service /etc/systemd/system/getty.target.wants/serial-getty@ttymxc0.service`
     - 退出
        ```shell
        exit
        ./unmount.sh
        ```
3. 测试
   - 通过 *nfs* 启动 *rootfs-ubuntu*
    ```shell
    Ubuntu 20.04.1 LTS imx6ull ttymxc0

    imx6ull login: root
    Password:
    Welcome to Ubuntu 20.04.1 LTS (GNU/Linux 4.1.15-g3dc0a4b armv7l)

    * Documentation:  https://help.ubuntu.com
    * Management:     https://landscape.canonical.com
    * Support:        https://ubuntu.com/advantage

    This system has been minimized by removing packages and content that are
    not required on a system that users do not log into.

    To restore this content, you can run the 'unminimize' command.

    The programs included with the Ubuntu system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
    applicable law.

    root@imx6ull:~#
    ```
   - *rootfs-ubuntu* 烧写：打包、烧写（详情略）
   - 添加新用户：
    ```shell
    adduser new-user-name
    # 根据提示操作
    # 设置新用户可以使用 sudo 命令
    su
    chmod u+w /etc/sudoers
    vim /etc/sudoers
    # 在 root ALL=(ALL:ALL)ALL 下添加：
    # new-user-name ALL=(ALL:ALL)ALL
    chmod u-w /etc/sudoers
    ```
   - 网络 *DHCP* 配置
     - *ubuntu* 启动以后不能直接联网，需要手动启动网卡并设置 *IP* 地址
     - 配置一下网络 *DHCP*，这样系统启动以后就会自动设置好网络
        ```shell
        # 默认打开 eth0 网卡
        su
        echo auto eth0 > /etc/network/interfaces.d/eth0
        echo iface eth0 inet dhcp >> /etc/network/interfaces.d/eth0
        /etc/init.d/networking restart
        ```
   - `ping` 不通百度：
     ```shell
     ping: www.baidu.com: Temporary failure in name resolution
     ```
     - 确认是 *DNS* 问题而非网络完全不通：`ping -c 3 8.8.8.8`。如果能 *ping* 通 *IP*，就证实了网络可达，问题纯粹出在 *DNS* 解析上
     - 检查当前 *DNS* 配置状态
         ```shell
         cat /etc/resolv.conf
         # 输出内容：
         nameserver 127.0.0.53
         options edns0 trust-ad

         resolvectl status
         # 输出内容：
         Global
             LLMNR setting: no
         MulticastDNS setting: no
         DNSOverTLS setting: no
             DNSSEC setting: no
             DNSSEC supported: no
                 DNSSEC NTA: 10.in-addr.arpa
                             16.172.in-addr.arpa
                             168.192.in-addr.arpa
                             17.172.in-addr.arpa
                             18.172.in-addr.arpa
                             19.172.in-addr.arpa
                             20.172.in-addr.arpa
                             21.172.in-addr.arpa
                             22.172.in-addr.arpa
                             23.172.in-addr.arpa
                             24.172.in-addr.arpa
                             25.172.in-addr.arpa
                             26.172.in-addr.arpa
                             27.172.in-addr.arpa
                             28.172.in-addr.arpa
                             29.172.in-addr.arpa
                             30.172.in-addr.arpa

         ```
     - 通过 *systemd-resolved* 配置 *DNS*
       - `vi /etc/systemd/resolved.conf`
       - 在 `[Resolve]` 段落下添加或修改 `DNS=` 行，例如：
         ```shell
         [Resolve]
         DNS=114.114.114.114 8.8.8.8
         ```
      - 建立指向 *systemd-resolved* 实际配置的软链接：
         ```shell
         # 备份旧的 resolv.conf（如果存在）
         mv /etc/resolv.conf /etc/resolv.conf.bak

         # 建立指向 systemd-resolved 实际配置的软链接
         ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf

         # 重启解析服务
         systemctl restart systemd-resolved
         ```
     - 重新 `ping`，能够成功 *ping* 通
   - *FTP* 服务器搭建n
     - 在开发板上安装 *vsftpd*

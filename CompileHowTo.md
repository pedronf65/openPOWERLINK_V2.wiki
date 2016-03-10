Steps to compile the stack in kernel driver mode, the EdrvFec.c kernel driver and the demo_cn_console app.

    create base folders, get the code, the git command will create a openPOWERLINK_V2 folder:
    $ mkdir dev
    $ cd dev
    $ mkdir github-pedronf65
    $ cd github-pedronf65
    $ git clone https://github.com/pedronf65/openPOWERLINK_V2.git
    $ cd openPOWERLINK_V2

    the changes are in the develop-2.4-feature-edrv-fec branch:
    $ git checkout develop-2.4-feature-edrv-fec

    compile the stack in kernel driver mode, chose debug or release:
    $ cd ~/dev/github-pedronf65/openPOWERLINK_V2/stack/build/linux
    $ cmake -DCMAKE_BUILD_TYPE=Debug -DCFG_COMPILE_LIB_CNAPP_KERNELINTF=ON ../..
    $ make
    $ sudo make install

    compile the kernel driver:
    $ cd ~/dev/github-pedronf65/openPOWERLINK_V2/drivers/linux/drv_kernelmod_edrv/build
    $ cmake -DCMAKE_BUILD_TYPE=Debug -DCFG_POWERLINK_EDRV="Fec" ..
    $ make
    $ make install

    build the demo_cn_console app:
    $ cd ~/dev/github-pedronf65/openPOWERLINK_V2/apps/demo_cn_console/build/linux
    $ cmake -DCMAKE_BUILD_TYPE=Debug -DCFG_BUILD_KERNEL_STACK="Linux Kernel Module" ../..
    $ make
    $ make install

    insert the driver:
    $ cd ~/dev/github-pedronf65/openPOWERLINK_V2/bin/linux/armv7l/oplkdrv_kernelmodule_edrv
    $ sudo insmod demo_powerlinkfecmn.ko

    execute the demo app:
    $ cd ~/dev/github-pedronf65/openPOWERLINK_V2/bin/linux/armv7l/demo_cn_console
    $ sudo ./demo_cn_console

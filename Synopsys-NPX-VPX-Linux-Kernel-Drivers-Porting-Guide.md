# Synopsys NPX/VPX Linux Kernel Drivers Porting Guide

## Build Environment and Requirements

You can use the Buildroot environment to build the required toolchain and Linux system image for the supported platform.
These instructions are written based on an ARC HS host processor, with specific instructions for adapting to an ARM host where required.

Linux host environment (desktop or server):
  * Linux Ubuntu 20.04 distro or equivalent

Information about packages necessary for Buildroot is available at: https://buildroot.org/downloads/manual/manual.html#requirement

To setup the Buildroot environment, download the Buildroot sources and switch to the stable 2023.11 tag:
```
 git clone https://github.com/buildroot/buildroot.git
 cd ./buildroot
 git checkout 2023.11
```

## Driver Code

The Synopsys NPX and VPX Linux drivers are available as part of the MetaWare MX toolchain in the form of `diff` patches for the Linux 5.15 and 6.6 kernel source trees as well as from the Linux kernel source repository on GitHub:

https://github.com/foss-for-synopsys-dwc-arc-processors/snps-accel-linux

To get the Linux kernel source and apply the patch with the drivers:
```
 git clone https://github.com/torvalds/linux.git
 cd linux
 git checkout v6.6
 cp ~/0001-snps-accel-6.6.patch ./
 patch -p1 -i 0001-snps-accel-6.6.patch
```
To get the Linux kernel tree with the drivers:
```
 git clone https://github.com/foss-for-synopsys-dwc-arc-processors/snps-accel-linux.git
```
The default branch contains only a README file with brief instructions. Select the required branch manually to access a specific kernel source tree with the NPX and VPX drivers. 

Stable branches:
* snps_accel-v5.15 - the Linux 5.15 kernel source trees with the drivers 
* snps_accel-v6.6 - the Linux 6.6 kernel source trees with the drivers 

Switch to the required branch:
```
 git switch snps_accel-v5.15
```
Out-of-tree branch:
* snps_accel-out-of-tree - a standalone repository that contains only the driver sources (no full Linux kernel tree). The out-of-tree build is
  described in the [Out-of-Tree Module Build](#out-of-tree-module-build) section below.

Switch to the out-of-tree branch:
```
 git switch snps_accel-out-of-tree
```

### File Hierarchy

The NPX and VPX drivers location in the Linux device tree is show below.
```
[Linux kernel source tree top directory]
|-- drivers
    |-- misc
        |-- snps_accel                         -> ARCSync and accelerator drivers source dir
            |-- Kconfig
            |-- Makefile
            |-- snps_accel_drv.c               -> accel helper driver API 
            |-- snps_accel_drv.h               -> accel helper driver internal structures
            |-- snps_accel_mem.c               -> accel helper driver memory management
            |-- snps_accel_mem.h               -> accel helper driver mm internal header
            |-- snps_arcsync.c                 -> ARCSync control driver
    |-- remoteproc
        |-- snps_accel
            |-- accel_rproc.c                  -> VPX/NPX driver in rempteproc framework
            |-- accel_rproc.h                  -> VPX/NPX rproc internal header
            |-- npx_config.c                   -> NPX Cluster Network setup
|-- include
    |-- linux
        |-- snps_arcsync.h                     -> ARCSync driver header to share with drivers
    |-- uapi
        |-- misc
            |-- snps_accel.h                   -> accel helper driver header for user space applications
|-- arch
    |-- arc
        |-- boot
            |-- configs
                |--haps_hs_npp_defconfig      -> Example of the kernel defconfig for the NPU prototyping
                                                 platform with ARC host (NPP)
            |-- dtc
                |-- zebu_hs_npp.dts           -> Example of the DTS file for the NPP running on ZeBu
                |-- haps_hs_npp.dts           -> Example of the DTS file for the NPP running on HAPS
                |-- haps_hs_npx6_8k_vpx.dts   -> Example of extended configuration for NPP on HAPS
```

### Drivers description

The NPX and VPX drivers stack implements several drivers to cover all the requirements of user-space runtime such as the Synopsys NN Runtime for NPX for privileged-function access. It includes the following drivers:

- **snps_accel_rproc** - driver in the remoteproc framework for setting up VPX and NPX processors, and uploading and starting processor firmware. It enables use of the common remoteproc controls in `/sys/class/remoteproc`.

- **snsp_arcsync** - platform driver for managing instances of ARCSync IP present in a given SoC. It provides functions to control reset/start/stop/power_on/power_off for NPX and VPX processors and lets you receive notifications by means of ARCSync interrupts to the host. This driver doesn't provide an API for user-space clients.

- **snps_accel_app** - platform driver for facilitating user-space runtime access to kernel-space objects such as the accelerator shared-memory region, ARCSync MMIO, notification interrupts, and DMA buffers.

### Enabling Drivers in the Kernel Config

To enable accelerator drivers, select options do 'make menuconfig' and select options as shown below. The options appear if the patch with the drivers is correctly applied.
```
SNPS_ACCEL_APP=y
SNPS_ACCEL_RPROC=y
```
It is possible to build the drivers as kernel modules. The NPX and VPX drivers require several extra nodes in the kernel device-tree source file 
with the description of accelerator resources. The drivers' DTS nodes and their configuration are described in detail below.

### Building the Linux Image

If you have a kernel config for your SoC chip or board, a correct device-tree Source file, a file with a prepared rootfs, and a cross toolchain, you can build a Linux image from a Linux source tree:
```
 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- make -j8 CONFIG_INITRAMFS_SOURCE=../rootfs.cpio
```
Another way is to use build environments such as Buildroot or YOCTO, to simplify and automate the process of building a complete Linux system for an embedded system using cross-compilation.

## Preparing a Linux Image with a NPX or VPX Driver Using the Buildroot Environment

The following steps describe how to add Synopsys accelerator drivers to a system Linux image.

In the buildroot environment run ```make menuconfig``` and choose desired Linux kernel version (6.6 used in the example below) :
```  
 make snps_archs38_haps_defconfig
 make menuconfig
```
Set the following options:
```
BR2_LINUX_KERNEL_CUSTOM_VERSION=y
BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.6"
```
If you have a patch with the driver, put the `diff` patch file in the `buildroot/linux/6.61 directory to allow Buildroot to apply this patch before building.

If you are using the Linux kernel tree with integrated NPX and VPX drivers from GitHub you can create a `local.mk` file in your Buildroot directory and specify the path for the directory with the kernel code:
```
 echo "LINUX_OVERRIDE_SRCDIR=path/to/linux/kernel/src" > local.mk
```
Set the directory containing the accelerator firmware image(s) and extra host apps to copy to the root file system of the image:
```
BR2_ROOTFS_OVERLAY="$(O)/override"
```
Set post-build script:

One additional step is needed to copy the driver public UAPI header to the toolchain `sysroot` directory to enable the use of application helper driver API headers in user-space applications. To do this, create a post-build script in the Buildroot directory, for example:
```
 echo '#!/bin/sh' > board/synopsys/npp/post-build.sh
 echo 'cp $BUILD_DIR/linux-6.6/include/uapi/misc/snps_accel.h  $STAGING_DIR/usr/include/misc' >> board/synopsys/npp/post-build.sh
 chmod +x board/synopsys/npp/post-build.sh
```
Then set the ROOTFS_POST_BUILD_SCRIPT option:
```
BR2_ROOTFS_POST_BUILD_SCRIPT="board/synopsys/npp/post-build.sh"
```
Ensure that you have a Linux config file for your host CPU (SoC) and that this
config is specified in the Buildroot config, and that the correct device-tree source 
file is used:
```
BR2_LINUX_KERNEL_DEFCONFIG="npu_platform_host_cpu_config"
```
If a previous build exists, clear the Linux kernel source directory so that you can apply patches 
in the next build:
```
 make linux-dirclean
```
Run ```linux menuconfig``` and enable accelerator drivers:
```
 make linux-menuconfig
```
To enable accel drivers, select options:
```
SNPS_ACCEL_APP=y
SNPS_ACCEL_RPROC=y
```
After completing all the above changes, build the Linux image:
```
  make
```

## Out-of-Tree Module Build

The `snps_accel-out-of-tree` branch contains only the driver sources (no full Linux kernel tree) and provides a top-level `Makefile` and `Kbuild` to build the drivers as out-of-tree loadable modules against an already-configured, pre-built Linux kernel build directory. This is convenient when you don't want to patch the kernel source tree and only need the driver `*.ko` modules for a target that runs a matching kernel.

The out-of-tree tree keeps the same in-kernel path layout, so the sources are still located under `drivers/misc/snps_accel`, `drivers/remoteproc/snps_accel`, and `include`. The top-level `Kbuild` adds the local `include` directory to the include search path and references both driver subdirectories: 
```
obj-m += drivers/misc/snps_accel/
obj-m += drivers/remoteproc/snps_accel/
```

The target kernel config must enable loadable modules (`CONFIG_MODULES=y`), otherwise Kbuild rejects external module builds.

**Build environment**

Set up the cross toolchain and point the build at your kernel build directory. For an ARM64 host:
```
 export PATH=$PATH:/opt/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin
 export CROSS_COMPILE=aarch64-none-linux-gnu-
 export ARCH=arm64
 export KERNEL_DIR=/path/to/linux
```
The top-level `Makefile` assigns `KERNEL_DIR` to `KDIR`. You can set `KERNEL_DIR` once in the environment, or pass `KDIR` explicitly on every `make` command line. If you use separate kernel source and output directories, set `KERNEL_DIR` (or `KDIR`) to the build output directory.

**Building the modules**

From the top of the `snps_accel-out-of-tree` tree:
```
 make
```
or with an explicit kernel directory:
```
 make KDIR=/path/to/linux-6.6
```
By default the `Makefile` passes `CONFIG_SNPS_ARCSYNC=m CONFIG_SNPS_ACCEL_APP=m CONFIG_SNPS_ACCEL_RPROC=m`. To build only selected modules, override the config values through the `SNPS_CONFIG` variable, for example:
```
 make KDIR=/path/to/linux-6.6 \
      SNPS_CONFIG="CONFIG_SNPS_ARCSYNC=m CONFIG_SNPS_ACCEL_APP=n CONFIG_SNPS_ACCEL_RPROC=m" \
      install
```
To build the drivers with debug messages enabled (`dev_dbg()` output), pass `DEBUG=1`, which adds `-DDEBUG` to the compiler flags for all drivers:
```
 make DEBUG=1
```

**Installing the modules**

Use the standard kernel module install layout under
`<INSTALL_MOD_PATH>/lib/modules/<kernel-release>/...`:
```
 make KDIR=/path/to/linux \
      modules_install INSTALL_MOD_PATH=/tmp/linux-build-mod-install
```
`modules_install` works best when `INSTALL_MOD_PATH` points to a tree that already contains modules installed during your kernel build, so that `modprobe` can resolve dependencies when loading the drivers.

Alternatively, use the flat gather install target to collect all built `*.ko` files into a single directory (`build/modules` by default):
```
 make install
```
You can then copy the modules to the target system and load them with `insmod`.

The out-of-tree build validates the drivers against newer kernels; the sources handle the kernel API changes introduced up to Linux 6.12.

## Device Tree Source (DTS) Bindings

To bring-up the NPX and VPX drivers, update the kernel DTS file with
the proper accelerator resources description.

### Structure of Special DTS Accelerator Nodes

Each accelerator chip (SoC) with NPX and VPX cores must have its own `snps_accel` node with a ```"snps,accel"``` `compatible` label.
The `snps_accel_app` driver creates an accelerator instance for each node.

Each accelerator node may have one or several remoteproc nodes with a description of the core or cores and the firmware that runs on these cores. Each remoteproc node must have a `compatible` label: ```"snps,npx-rproc"``` or ```"snps,vpx-rproc"```.
Based on the properties in the remoteproc node the `snps_accel_rproc` driver configures NPX or VPX groups and cores and starts execution of the firmware.

Each accelerator node may have one or several application nodes with a description of the resources accessible to the user-space drivers and user-space clients. Each application node must have a `compatible` label ```"snps,accel-app"```. For each node with this label the `snps_accel_app` driver creates an application device instance and creates character device with index in ```/dev/snps/arcnet<N>/app<M>```, where `<M>` is the device index, and `<N>` is the index of ARCnet (ARCSync). Optionally, an application node references its main NPX/VPX remoteproc through the ```snps,main-rproc``` property so user space can query host and target cluster/VP IDs through ```SNPS_ACCEL_IOCTL_INFO_CLUSTER```.

For example, for a configuration with two different firmware instances for NPX cores and one firmware instance for an VPX core and separate Linux host applications for NPX and VPX, the configuration of nodes in DTS has the following high-level structure.
```
snps_accel ---
             |---remoteproc_npx0
             |---remoteproc_npx1
             |---remoteproc_vpx
             |---app_npx
             |---app_vpx
```
In addition to the accelerator node ```snps_accel``` the accelerator configuration in device tree should contain two extra types of nodes: an ARCSync IP (control unit) node and an NPX configuration node.

The ARCSync node must contain a compatible ```"snps,arcsync"``` label. If the system has several ARCSync IP units, add the ARCSync node for each control unit. For each node with the ```"snps,arcsync"``` `compatible` label the snps_arcsync driver creates an instance.
The `snps_arcsync` driver provides an internal API for the `snps_accel_app` and the `snps_accel_rproc` driver to control NPX and VPX cores through the ARCSync unit. Each remoteproc and application node must contain a property ```snps,arcsync-ctrl``` with the reference to the ARCsync node.

The NPX config node contains the address of the NPX AXI configuration interface MMIO and a set of cluster-network parameters used by the `snps_accel_rproc` driver to set up the NPX cluster network. The first remoteproc node for NPX processors should contain a property ```snps,npu-cfg``` with a reference to the NPX config node to perform initial cluster-network setup.

## Device Tree Source Properties and Usage 

### Top level snps_accel node properties:
```
...
#address-cells = <2>;
#size-cells = <2>;
...
snsp_accel@0 {
	compatible = "snps,accel", "simple-bus";
	#address-cells = <1>;
	#size-cells = <1>;
	reg = <0x0 0x0000000 0x1 0x00000000>;
	range = <0x10000000 0x0 0x10000000 0x20000000>;
	...
}
...
```
**compatible**

The top-level node with the accelerator description should contain a `compatible` property with the ```"snps,accel"``` and ```"simple-bus"``` labels.

```"snps,accel"``` – compatible string for driver matching

```"simple_bus"``` – bus functionality to manage child nodes

**#address-cells and #size-cells**

Within an accelerator node (`snps_accel`) and in child nodes the device address (DA) must be used to describe shared-memory regions.
The accelerator has shared memory in the 32-bit address space.
```
#address-cells = <1>;
#size-cells = <1>;
```
Set the address and size cells number to `1` for convenience. This should be enough for a 32-bit space.

**reg**

The ```reg``` property describes the location of the entire accelerator shared memory in pairs of ```<address>``` and ```<size>```. This property must contain the device address (DA), not the CPU address. The drivers don't map this entire shared memory region. This value is used by the 
```remoteproc``` and ```accel_app``` drivers to check that their shared-memory regions, specified in the remoteproc and application child nodes, are in the correct range.

**ranges**

The ```ranges``` property describes shared memory DA->PA (device address to CPU address) translations. ```ranges``` is a list of address translations. Each entry in the ranges table is a tuple containing the child address, the parent address, and the size of the region 
in the child address space. The size of each field is determined by taking the child's ```#address-cells``` value, the parent's ```#address-cells value```, and the child's ```#size-cells``` value.

The remoteproc driver reads the ```ranges``` property and calculates the offset between the device and the CPU address. This offset is needed to correctly locate the firmware loadable sections linked with the device address.

Usage examples reg and ranges:

The system has a 64 Mb shared-memory region between the accelerator and the host CPU. The accelerator and the host CPU view this memory at address 0xC0000000. Translation is one-to-one, with no offset. The description of this shared-memory
region should be the following:
```
reg = <0x0 0xC0000000 0x0 0x4000000>;
ranges = <0xC0000000 0x0 0xC0000000 0x4000000>;
```
The system has a 64 Mb shared-memory region between the accelerator and the host CPU. The accelerator address is 0xD0000000, but the host CPU has shared memory at 0xC0000000. There is a -0x10000000 device-to-CPU translation offset. 
The description of this shared-memory region should be the following:
```
reg = <0x0 0xD0000000 0x0 0x4000000>;
ranges = <0xD0000000 0x0 0xC0000000 0x4000000>;
```
The default DTS files contain the following description:
```
reg = <0x0 0x00000000 0x0 0x8000000>;
ranges = <0x00000000 0x0 0x00000000 0x8000000>;
```
This default config tells the accelerator and remoteproc drivers to consider the first 2 GB of CPU address space as shared memory with one-to-one memory translation and allows drivers to use this region for the firmware code and runtime data.

### remoteproc Driver Node Properties
```
	remoteproc_npx0: remoteproc_npx@0x8000000 {
		compatible = "snps,npx-rproc";
		reg = <0x10000000 0x1000000>;
		firmware-name = "npx-app.elf";
		snps,npu-cfg = <&npu_cfg0>;
		snps,arcsync-ctrl = <&arcsync0>;
		snps,arcsync-cluster-id = <0x0>;
		snps,arcsync-core-id = <0x1>;
		snps,auto-boot;
	};
```

**compatible**

Each remoteproc node for the accelerator must contain a ```compatible``` label with `"snps,npx-rproc"` or `"snps,vpx-rproc"`. Use the `"snps,vpx-rproc"` ```compatible``` label if the remoteproc driver starts the VPX cores. Use the `"snps,npx-rproc"` ```compatible``` label for NPX cores. For NPX cores the driver (if it is described in the DTS) performs additional setup of NPX groups and the NPX cluster network.

**reg**

The ```reg``` property describes shared-memory regions for firmware loadable sections. The remoteproc framework requires a static memory definition for firmware code. Memory for all loadable sections that the remoteproc driver loads must be specified in the ```reg``` property. The driver maps regions specified in the ```reg``` property before ELF sections load. If multiple shared-memory regions are needed for firmware, they can be added as a comma-separated array:
```
reg = <0x10000000 0x100000>,
      <0x10200000 0x100000>,
      <0x10300000 0x100000>;
```

**firmware-name**

The ```firmware-name``` property contains the firmware file name in the `/lib/firmware` directory. The driver
looks for the firmware file with the name specified in this property. The firmware name can be changed later by writing to the remoterpoc sysfs entry
_firmware_:
```
	$ echo new_firmware.elf > /sys/class/remoteproc/remoteproc0/firmware
```
**snps,npu-cfg**

The `snps,npu-cfg` property contains a reference (phandle) to a NPX config node. This property tells the driver to read the NPU Cluster network description from the NPX config node and perform the cluster-network setup. The NPU cluster-network setup should be done once. If the accelerator description contains several remoteproc nodes for NPX cores only the first node should contain the `snps,npu-cfg` property with the NPX config node reference.

**snps,cluster-restart**

When present, this property instructs the driver to perform a full reset and power-down of the NPX cluster (including all groups and cores) when the control core (identified by the `snps,npu-cfg` property) is stopped. It also triggers a full cluster start sequence each time the control core is started. This is useful for platforms that require complete cluster shutdown and reinitialization for proper power management or restart behavior.

**snps,arcsync-ctrl**

The `snps,acrsync-ctrl` property contains a reference (phandle) to a ARCSync node. This property allows the remoteproc driver to get the ARCSync device reference from the ```arcsync``` driver and to address the specific ARCSync control unit. If several instances of ARCSync are present in the system, different accelerators can reference a different ARCSync unit by this property.

**snps,main-rproc**

This optional property is a phandle to the remoteproc node of the application's main NPX/VPX target (`"snps,npx-rproc"` or `"snps,vpx-rproc"`). The driver reads `snps,arcsync-cluster-id` and the first `snps,arcsync-core-id` from that node to build `target_cluster_id` for `SNPS_ACCEL_IOCTL_INFO_CLUSTER` ioctl. In virtualized ARCSync mode (`"snps,arcsync-virt"`), the ioctl returns the VP ID from `snps,arcsync-cluster-id`. In physical mode, it returns the packed ARCSync core ID `(cluster << corenum_width) | core`. If the phandle is omitted, `target_cluster_id` defaults to `0`.
 
Each application has a single main target with an IPC channel to the host, and `snps,main-rproc` references the node of that target.

**snps,arcsync-cluster-id**

This property tells the driver the accelerator cluster identifier (cluster number) visible to the ARCSync interface. Each processor (cluster) in the system controlled by the ARCSync unit has a unique cluster identifier. The driver uses this identifier to calculate the core ID and to send control commands to the cores though the ARCSync driver. This property is not an array; only one cluster number can be specified.

For example, the NPP development platform has the following cluster identifiers: _NPX - 0_, _VPX - 1_, _host CPU - 2_;

**snps,arcsync-core-id**

The `snps,arcsync-core-id` property contains one or more core numbers. These numbers are core numbers inside the cluster. For example, for an NPX cluster that has one L2 and four L1 cores numbers, the `snps,arcsync-core-id` is _L2 - 0_, _L1<sub>0</sub> - 1_, _L1<sub>1</sub> - 2_,
_L1<sub>2</sub> - 3_, _L1<sub>3</sub> - 4_.
The remoteproc driver uses the `cluster-id` and `core-id` to send control commands to a specific core through ARCSync driver function calls. The ARCSync driver calculates the effective `core-id` based on the `cluster-id` and the `core-id` received from the remotproc driver.

If the firmware is single-core, specify only one number. Several core numbers can be specified only for firmware with SMP support, as the driver initializes all cores with one reset vector.

**snps,auto-boot**

This property tells the driver to upload firmware and start cores during the driver startup. Without this option the firmware can be started later by writing to the remoteproc sysfs entry _state_:
``` 
 echo start > /sys/class/remoteproc/remoteproc0/state
```
### Application helper driver node properties:
```
	app_npx0: app_npx@20000000 {
		compatible = "snps,accel-app";
		reg = <0x20000000 0x10000000>;
		snps,arcsync-ctrl = <&arcsync0>;
		snps,main-rproc = <&remoteproc_npx0>;
		interrupt-parent = <&arcsync0>;
		interrupts = <0>;
		snps,dma-bits = <32>;
		snps,pgprot-bits = <1>;
		memory-region = <&dma_pool0>;
	};
```

**compatible**

Each application node must contain an `"snps,accel-app"` `compatible` label. For each node with this label the `snps_accel_app` driver creates an application device instance and creates a character device.

**reg**

The `reg` property describes a region in the accelerator shared memory reserved for the core firmware runtime (control structures, communication queues, buffers). The firmware and user-space host application share this region. The driver reads only the first region from the `reg` property.

_Usage notes:_

The integrator is responsible for specifying the correct amount of shared memory for the firmware and host user-space application. The size must match the amount of available shared memory and the accelerator firmware and user-space application requirements. A user-space application is allowed to
map this region to its own address space to access it, and an incorrect value in this property can cause the user-space application to crash if it needs to access memory outside the allowed space.

**snps,arcsync-ctrl**

The `snps,acrsync-ctrl` property contains a reference (phandle) to an ARCSync node. This property allows the application driver to get an ARCsync device reference from the ARCsync driver and to address the specific ARCSync control unit and to receive notifications about interrupts from this unit. If several ARCSync units are present in the system different accelerators may reference different ARCSync units by this property.

**interrupts**

The application node takes its host doorbell from the ARCSync irqdomain. The specifier is a single cell, the host-line index (hwirq) in the ARCSync node's `interrupts` list. Index `0` is the first parent line, `1` the second, and so on. The driver reads only the first specifier and requests that Linux irq with `request_irq()`. Several application nodes may share the same hwirq. Each is woken when the doorbell fires.

Point the node at the ARCSync interrupt controller with either form:

```
interrupt-parent = <&arcsync0>;
interrupts = <0>;
```

```
interrupts-extended = <&arcsync0 0>;
```

`interrupts-extended` is useful when the application node already has another `interrupt-parent`. Both forms resolve to the same domain irq.

An existing tree that still repeats the parent interrupt number (the same specifier as one entry of the ARCSync `interrupts` property, for example `interrupts = <23>`) still resolves to that domain irq. New trees should use the hwirq index.


**snps,dma-bits**

This optional property specifies the width (in bits) of the DMA address mask used for the application device when allocating and mapping DMA buffers (`dma-bufs`). The default value is `32`. Set this property to a larger value (for example, `40`) on platforms where the accelerator and the DMA-capable devices can address more than 32 bits of memory. The value is applied to both the streaming and coherent DMA masks of the application device.

**snps,pgprot-bits**

This optional property selects the page-protection (caching) attributes the driver applies when a user-space application maps the shared-memory region (the region described by the `reg` property) into its address space. Supported values:

* `0` – map the shared memory as non-cached.
* `1` – map the shared memory as write-combining (the default).

If the property is omitted, the driver uses write-combining.

**memory-region**

This optional property contains one or more phandles to reserved-memory nodes used as the pools from which the driver allocates DMA buffers (`dma-bufs`) for this application device. The property replaces reliance on the global system CMA pool and lets the integrator dedicate specific reserved regions to a given accelerator application. See [Usage of Memory Regions for DMA Buffers](#usage-of-memory-regions-for-dma-buffers) for the allocation behavior with one or several regions and for the interaction with an IOMMU.

### ARCSync Driver Node Properties
```
	arcsync0: arcsync@d4000000 {
		compatible = "snps,arcsync";
		reg = <0x0 0xd4000000 0x0 0x1000000>;
		snps,arcnet-id = <0x0>
		snps,host-cluster-id = <0x2>;
		interrupt-controller;
		#interrupt-cells = <1>;
		interrupts = <23>, <22>;
	};
```

**compatible**

The ARCSync node must contain a `compatible` label. For each node with this label the `snps_arcsync` driver creates a device instance. 
Two `compatible` labels are supported:

```"snps,arcsync"``` – the ARCSync unit uses the physical (non-virtualized) host interrupt path. This is the default for platforms without ARCSync virtualization.

```"snps,arcsync-virt"``` – the ARCSync uses the virtualized (per-VM) host interrupt path. Use this label on platforms where the host runs as a virtual machine (VM) behind the ARCSync virtualization. Virtualization is supported only by ARCSync IP version 2; if the driver detects an ARCSync v1 IP, it falls back to the physical interrupt path and prints a warning. See [Virtual and Non-Virtual Interrupts](#virtual-and-non-virtual-interrupts) for details.

To enable virtual interrupt support, add `snps,arcsync-virt` to the ARCSync node's compatible property.
```
compatible = "snps,arcsync-virt", "snps,arcsync";
```

**reg**

This property contains the address and size of the ARCsync MMIO region.

**snps,arcnet-id**

The logical ARCSync (ARCnet) identifier. This option can be skipped. The default value is `0`. The logical ARCSync identifier is used by the application driver to create character device in a specific ARCnet: `/dev/snps/arcnet<N>/app<M>`, where `<N>` is the index of the ARCnet (ARCSync), and `<M>` is the device index.

**snps,host-cluster-id**

This property describes the host processor (cluster) identifier as it is visible to the ARCsync interface. This value is needed for the ARCsync driver to calculate the offset in the ARCSync MMIO to manage host interrupts (for interrupt ACK).
On an ARC host (`CONFIG_ISA_ARCV2`), if this property is omitted the driver reads the host cluster ID and core ID from the ARC identity and cluster ID auxiliary registers. On other architectures, if this property is omitted the default host cluster ID `0x2` is used.

**snps,host-core-id**

The host processor core identifier inside its cluster, as it is visible to the ARCSync interface. This property is optional and defaults to `0`. It is used together with `snps,host-cluster-id` to build the effective host core ID for the physical (non-virtualized) interrupt ACK path. In the virtualized interrupt path only the host cluster ID is used, so this property has no effect there.

**snps,vdk-fix**

This optional boolean property enables a workaround for the VDK (Virtualizer Development Kit) model. When present, the driver reduces the reported cluster count by one and writes the interrupt vector table (IVT) address to the ARCSync core registers without the usual right shift. Use this property only on VDK-based simulation platforms that require it.

**snps,irqs-per-vm**

This optional property applies only when the virtualized interrupt path is used (the `"snps,arcsync-virt"` compatible label). It specifies how many host interrupt lines belong to each VM. The default value is `1` (the one-IRQ-per-VM layout). The interrupt specifiers in the `interrupts` property are grouped by VM: the first `snps,irqs-per-vm` interrupts belong to VM 0, the next group to VM 1, and so on. The driver uses this value to map each linear interrupt index to a (VM ID, per-VM IRQ index) pair when computing the per-VM EID ACK register offsets. See [Virtual and Non-Virtual Interrupts](#virtual-and-non-virtual-interrupts).

**snps,default-vm-map**

This optional boolean property programs a default virtual-machine to virtual-processor (VM/VP) map at probe time. When present, the driver writes a one-to-one mapping of physical cluster IDs into the ARCSync VM map: for every VM, each VP entry is marked valid and assigned the corresponding cluster index (`VP 0` → cluster `0`, `VP 1` → cluster `1`, and so on).
Some user-space runtimes use virtual events and virtual interrupts and require this identity map to be in place before they start. Leave the property out if the runtime or firmware programs the VM map itself.

**interrupt-controller** and **#interrupt-cells**

The ARCSync node is an interrupt controller. `#interrupt-cells` must be `<1>`. The cell is the host-line index into this node's `interrupts` list (the irqdomain hwirq). Consumer nodes, including `snps,accel-app`, reference that index through `interrupt-parent` and `interrupts`, or through `interrupts-extended`.

**interrupts**

The `interrupts` property lists the parent interrupt lines that connect ARCSync to the host interrupt controller (the GIC, or the platform controller named by this node's `interrupt-parent`). Each specifier is one host doorbell. The driver chains a handler on every line: it acknowledges the EID register and dispatches the matching irqdomain irq. It supports up to `ARCSYNC_HOST_MAX_IRQS` (16) lines. Extra specifiers are ignored.

**interrupt-names**

This optional property names the parent lines. The default format is `arcsyncN-irqM`, where N is the ARCNet index and M is the host-line index. If `interrupt-names` is set, the name is `arcsyncN-<irqname>`. The names are used in debug prints.

### Virtual and Non-Virtual Interrupts

The ARCSync unit signals the host by raising interrupts and expects the host to acknowledge (ACK) them by writing its own identifier into a dedicated EID ACK register. The location of that ACK register depends on whether the host uses the physical (non-virtualized) or the virtualized interrupt path. The `snps_arcsync` driver selects the path from the `compatible` label of the ARCSync node and computes the ACK register offset for every host interrupt once, at probe time.

**Non-virtual (physical) interrupts**

Selected by the `"snps,arcsync"` `compatible` label. The host is addressed by an effective core ID built from `snps,host-cluster-id` and `snps,host-core-id` (or read from the ARC auxiliary registers on an ARC host). The EID ACK register offset is computed per host core ID and per interrupt line index. This path is available on both ARCSync v1 and v2.

Example of a non-virtual ARCSync node with two interrupt lines:
```
	arcsync0: arcsync@d4000000 {
		compatible = "snps,arcsync";
		reg = <0x0 0xd4000000 0x0 0x1000000>;
		snps,host-cluster-id = <0x2>;
		interrupt-controller;
		#interrupt-cells = <1>;
		interrupts = <23>, <22>;
	};
```

**Virtual (per-VM) interrupts**

Selected by the `"snps,arcsync-virt"` `compatible` label and supported only by ARCSync IP version 2. In a virtualized mode the host is addressed by its cluster ID only (`snps,host-cluster-id`), which is used as the virtual processor index into the per-VM EID registers.
Runtimes that rely on virtual events and virtual interrupts typically also need `snps,default-vm-map` on the ARCSync node so the driver installs an identity VM/VP map at probe.

The `interrupts` specifiers are laid out as a flat list that is grouped into VMs according to `snps,irqs-per-vm`. For each interrupt the driver derives its VM ID and its index within that VM and precomputes the matching per-VM EID ACK register offset. With the default `snps,irqs-per-vm = <1>`, each interrupt line corresponds to a separate VM.

Example of a virtual ARCSync node where two interrupt lines belong to a single VM:
```
	arcsync0: arcsync@d4000000 {
		compatible = "snps,arcsync-virt", "snps,arcsync";
		reg = <0x0 0xd4000000 0x0 0x1000000>;
		snps,host-cluster-id = <0x2>;
		snps,irqs-per-vm = <2>;
		interrupt-controller;
		#interrupt-cells = <1>;
		interrupts = <23>, <22>;
	};
```

### NPU Config Node Properties

The remoteproc driver for the NPX processor reads properties from the NPU config  node and performs group setups and cluster-network setup. 
The driver finds this node by the `phandle` reference in the `snps,npu-cfg` property in the remoteproc node.
```
	npu_cfg0: npu_cfg@d3000000 {
		reg = <0x0 0xd3000000 0x0 0xF4000>;
		snps,npu-slice-num = <4>;
		snps,npu-group-num = <1>;
		snps,cln-revision = <0>;
		snps,cln-map-start = <0xE0000000>;
		snps,csm-size = <0x4000000>;
		snps,csm-window = <0x4000000>;
		snps,csm-banks-per-group = <8>;
		snps,csm-bank-lsb = <12>;
		snps,l2-dccm-size = <0x80000>;
		snps,stu-per-group = <2>;
		snps,cln-safety-lvl = <1>;
	};
```

**reg**

This property contains the address and size of the NPX AXI configuration interface MMIO.

**snps,cln-revision**

Cluster Network (CLN) hardware revision. Selects the CLN port shuffle map and related aperture programming:

- `0` – CLN 1.0 (default)
- `1` – CLN 1.5

CLN 1.5 uses a different group-to-port mapping, programs additional CBU apertures and uses a different bottom-matrix local destination. Use `snps,cln-revision = <1>` on platforms with a CLN 1.5 interconnect.

**snps,npu-slice-num**

Number of L1 slices in the NPX processor. This is the main property for the NPX remoteproc driver. The driver counts all other CLN setup options based on this property.

**snps,npu-group-num**

Number of groups in the NPX processor. If number of groups is not specified, the driver counts number of groups as:
```
   1 group if num of slices <= 4,
   2 groups if 4 < num of slices <= 8,
   4 groups if num of slices > 8.
```

**snps,cln-map-start**

The start offset (address) of DMI mappings in the cluster-network address space. The default value is `0xE0000000`.

**snps,csm-size**

The size of the NPX Cluster Shared Memory (CSM). This property can be skipped. The default value is 64 Mb (`0x4000000`).

**snps,csm-window**

Fixed CSM address-decode window in the CLN map. The driver uses this value (not `snps,csm-size`) to build CSM region masks. The default value is 64 Mb (`0x4000000`).

**snps,csm-banks-per-group**

Number of L2 CSM banks in each group. If this property is not specified, the default value is used. Default is `8`.

**snps,csm-bank-lsb**

Log2 of the CSM bank granularity (address-decode shift) and corresponds to the bottom-matrix aperture shift. Default values:

- `12` – 4 KB banks (CLN 1.0 default when the property is omitted)
- `10` – 1 KB banks (CLN 1.5 default when the property is omitted and `snps,cln-revision = <1>`)

If this property is present, its value overrides the revision-based default for both CSM bank geometry and bottom-matrix local decode.

**snps,l2-dccm-size**

Size of the L2 DCCM window (not actual DCCM size) programmed in the CLN address maps. The default value is 512 KB (`0x80000`).

**snps,stu-per-group**

Number of STU channels in each group. The default value is `2`.

**snps,cln-safety-lvl**

This value tells the driver if the NPX processor has a functional-safety extension or not. The default value is `1`. If the L1 and L2 cores of the NPX processor doesn't have safety registers (no FS extension) use option `snps,cln-safety-lvl` with a value of `0`.

**snps,skip-cln-setup**

This property tells the driver to skip interconnect (CLN) setup during the initial bring-up of the NPX cluster or during each start of the control core (identified by the snps,npu-cfg property) when the `snps,cluster-restart` property is present. It is intended for platforms that have default interconnect configurations pre-set in hardware.

__Usage notes:__

All these options affect cluster-network configuration. In general, it is best to use the setup default values. The only mandatory parameters are **reg** and `snps,npu-slice-num`.
```
	npu_cfg0: npu_cfg@d3000000 {
		reg = <0x0 0xd3000000 0x0 0xF4000>;
		snps,npu-slice-num = <4>;
	};
```
The driver implements a standard CLN configuration for CLN 1.0 and CLN 1.5. Select the layout with `snps,cln-revision`. If this configuration is not suitable for a specific chip, some changes in code may be needed. First, check the _remoteproc/snps_accel/npx_config.c_ file. A good starting point is the definitions in the beginning of this file.

For example, some cluster-network properties, like group connections, are hardwired to specific ports according to the outgoing shuffle table. The driver implements revision-specific tables (for CLN 1.0 and for CLN 1.5). Change those tables if you need a non-standard connections map.

If the platform has interconnect configuration pre-set in hardware, it is possible to skip interconnect setup in the driver by using the `snps,skip-cln-setup` option.

### Reserve Host CPU Physical Address Region for Cluster Shared Memory

For some configurations, where shared memory is part of the system memory, it is necessary to exclude the accelerator shared-memory region from the system-memory pool. You can do so with help of the reserved-memory node:
```
reserved-memory {
	#address-cells = <2>;
	#size-cells = <2>;
	ranges;
	reserved: buffer@0 {
		compatible = "removed-dma-pool";
		no-map;
		reg = <0x0 0x10000000 0x0 0x20000000>;
	};
};
```
This description tells the kernel memory manager that it should not use the region with PA from `0x10000000` to `0x30000000` to allocate system memory.


### Use of the Linux Contiguous Memory Allocator

The accelerator helper driver supports `dma-bufs`, and allocates contiguous buffers for `dma-bufs`. The default Linux physical memory allocator (buddy allocator) does not allow getting huge contiguous buffers. The contiguous memory allocator (CMA) lets you overcome this limitation.
The VPX and NPX driver uses an internal Linux kernel DMA framework to allocate buffers in system memory, and if CMA is enabled for DMA buffers (the Linux configuration option `CONFIG_DMA_CMA` is set), the driver requests buffers through the CMA.

To enable CMA, set the kernel configuration option `CONFIG_DMA_CMA`.

Reserve some memory in the `.dts` file for the CMA pool. Example of a reserved memory node in DTS:
```
reserved-memory {
	#address-cells = <2>;
	#size-cells = <2>;
	ranges;

	reserved: buffer@0 {
		compatible = "shared-dma-pool";
		reusable;
		reg = <0x0 0xC0000000 0x0 0x10000000>;
		linux,cma-default;
	};
};
```
### Usage of Memory Regions for DMA Buffers

Instead of relying on the single global (default) CMA pool, the application helper driver can allocate `dma-bufs` from one or several dedicated reserved-memory regions bound to a specific application node through the `memory-region` property. This lets the integrator reserve separate physical memory pools for different accelerator applications. Each referenced reserved-memory node should be a `shared-dma-pool` (with the `reusable` property) so that the DMA framework can allocate contiguous buffers from it through CMA.

The driver handles the `memory-region` property as follows:

* **No `memory-region` property** – the driver falls back to the default device DMA   allocations (system memory, or the global CMA pool if configured).
* **A single region** – the region is bound directly to the application device, and all `dma-bufs` are allocated from it.
* **Several regions** – the driver creates a child device for each region (up to 16 regions) and binds each child to its reserved-memory node. When a `dma-buf` is allocated, the driver tries the regions in order until an allocation succeeds. This multi-region memory confinement is not supported when an IOMMU is enabled.

Example of an application node using two dedicated DMA pools:
```
	reserved-memory {
		#address-cells = <2>;
		#size-cells = <2>;
		ranges;

		dma_pool0: buffer@c0000000 {
			compatible = "shared-dma-pool";
			reusable;
			reg = <0x0 0xC0000000 0x0 0x10000000>;
		};

		dma_pool1: buffer@d0000000 {
			compatible = "shared-dma-pool";
			reusable;
			reg = <0x0 0xD0000000 0x0 0x10000000>;
		};
	};

	...

	app_npx0: app_npx@20000000 {
		compatible = "snps,accel-app";
		reg = <0x20000000 0x10000000>;
		snps,arcsync-ctrl = <&arcsync0>;
		interrupts-extended = <&arcsync0 0>;
		memory-region = <&dma_pool0>, <&dma_pool1>;
	};
```

### IOMMU Support

If the platform has an IOMMU and the application device is placed behind it (through the standard `iommus` device-tree property), the driver configures DMA/IOMMU for the application device and allocates DMA buffers that are IOMMU-translated. At probe time the driver reports whether the buffers are `IOMMU-translated` or `physically addressed`. When the device is IOMMU-backed, address translation is handled by the IOMMU, so at most one `memory-region` is used (if several are specified, the driver uses only the first and prints a warning); otherwise system memory allocations are
used.

On platforms where the scalar accesses from the ARC cores of the NPX/VPX devices to system RAM go through a CBU bus behind an IOMMU, and where those accesses must not be translated, the remoteproc driver can install an identity (bypass) IOMMU domain for the remote-processor device. This behavior is controlled by the `CONFIG_SNPS_ACCEL_RPROC_CBU_IOMMU_BYPASS` kernel configuration option, which depends on `IOMMU_API`. It is intended for the Xilinx Zynq development platform; unless your platform requires this workaround, leave it disabled.

### Device tree example 1

This example describes a simple configuration for the ARC host based NPP:
* The accelerator has two L1 slices
* NPU configs MMIO at 0xd3000000
* ARCSync MMIO is at 0xd4000000
* ARCSync has two interrupt lines (23 and 22) connected to the host CPU
* The shared memory region is 0x10000000 - 0x30000000
* One-to-one DA-PA translation
* The remoteproc driver starts three different firmware instances:
  * Firmware for NPX L2 core (cluster-id 0x0, core-id 0x0) - _Deployment_l2.elf_ linked at base - `0x10000000` size - `0x01000000`
  * Firmware for NPX L1 slice 0 (cluster-id 0x0, core-id 0x1) - _Deployment_l1_0.elf_ linked at base - `0x11000000` size - `0x01000000`
  * Firmware for NPX L1 slice 1 (cluster-id 0x0, core-id 0x2) - _Deployment_l1_1.elf_ linked at base - `0x12000000` size - `0x01000000`
* The application helper driver reserves a region 0x20000000-0x30000000 in the accelerator shared memory for access by the firmware runtime and the host user-space driver. The application helper driver receives notifications from host doorbell 0 (parent interrupt 23).
```
	reserved-memory {                     <--- reserve shared memory area if needed
		#address-cells = <2>;              to exclude from the system ram
		#size-cells = <2>;
		ranges;
		reserved: buffer@0 {
			compatible = "removed-dma-pool";
			no-map;
			reg = <0x0 0x10000000 0x0 0x20000000>;
		};
	};

	npu_cfg0: npu_cfg@d3000000 {                     <--- Cluster Network config node
		reg = <0x0 0xd3000000 0x0 0xF4000>;
		snps,npu-slice-num = <2>; 
		snps,skip-cln-setup; 
	};

	arcsync0: arcsync@d4000000 {                     <--- ARCSync node
		compatible = "snps,arcsync";
		reg = <0x0 0xd4000000 0x0 0x1000000>;
		snps,host-cluster-id = <0x2>;
		interrupt-controller;
		#interrupt-cells = <1>;
		interrupts = <23>, <22>;
	};

	snsp_accel@0 {                                  <--- Top level snps_accel node
		compatible = "snps,accel", "simple-bus";
		#address-cells = <1>;
		#size-cells = <1>;
		reg = <0x0 0x10000000 0x0 0x20000000>;
		range = <0x10000000 0x0 0x10000000 0x20000000>;

		remoteproc_npx_l2: remoteproc_npx@10000000 {   <--- Remoteproc node
			compatible = "snps,npx-rproc";
			reg = <0x10000000 0x1000000>; 
			firmware-name = "Deployment_l2.elf";
			snps,npu-cfg = <&npu_cfg0>;
			snps,cluster-restart;
			snps,arcsync-ctrl = <&arcsync0>;
			snps,arcsync-cluster-id = <0x0>;
			snps,arcsync-core-id = <0x0>;
			snps,auto-boot;
		};

		remoteproc_npx_l1_0: remoteproc_npx@0x11000000 { 
			compatible = "snps,npx-rproc";
			reg = <0x11000000 0x1000000>; 
			firmware-name = "Deployment_l1_0.elf";
			snps,arcsync-ctrl = <&arcsync0>;
			snps,arcsync-cluster-id = <0x0>;
			snps,arcsync-core-id = <0x1>;
			snps,auto-boot;
		};

		remoteproc_npx_l1_1: remoteproc_npx@0x12000000 { 
			compatible = "snps,npx-rproc";
			reg = <0x12000000 0x1000000>; 
			firmware-name = "Deployment_l1_1.elf";
			snps,arcsync-ctrl = <&arcsync0>;
			snps,arcsync-cluster-id = <0x0>;
			snps,arcsync-core-id = <0x2>;
			snps,auto-boot;
		};

		app_npx: app_npx@0x20000000 {                         <--- Application node
			compatible = "snps,accel-app";
			reg = <0x20000000 0x10000000>
			snps,arcsync-ctrl = <&arcsync0>; 
			snps,main-rproc = <&remoteproc_npx_l2>;
			interrupt-parent = <&arcsync0>;
			interrupts = <0>;
		};
	};
```

### Device tree example 2

This example describes a simple configuration for an ARC host-based NPP:
* The accelerator has two L1 slices and VPX DSP
* NPU configs MMIO at 0xd3000000
* ARCSync MMIO is at 0xd4000000
* ARCSync has one interrupt line connected to the host CPU - 24
* The shared memory region is 0x10000000 - 0x40000000
* One-to-one DA-PA translation
* The remoteproc driver starts three different firmware instances:
  * Firmware for VPX core (cluster-id 0x1, core-id 0x0) - _Deployment_vpx.elf_ linked at base - `0x18000000` size - `0x01000000`
  * Firmware for NPX L2 core (cluster-id 0x0, core-id 0x1) - _Deployment_l2.elf_ linked at base - `0x20000000` size - `0x02000000`
  * Firmware for NPX L1 core (cluster-id 0x0, core-id 0x1) - _Deployment_l1.elf_ linked at base - `0x10000000` size - `0x02000000`
* The application helper driver reserves a region 0x30000000-0x40000000 in the accelerator shared memory for access by the firmware runtime and the host user-space driver. The application helper driver receives notifications from host doorbell 0 (parent interrupt 24).

```
	npu_cfg0: npu_cfg@d3000000 {
		reg = <0x0 0xd3000000 0x0 0xF4000>;
		snps,npu-slice-num = <2>;
	};

	arcsync0: arcsync@d4000000 {
		compatible = "snps,arcsync";
		reg = <0x0 0xd4000000 0x0 0x1000000>;
		snps,host-cluster-id = <0x2>;
		interrupt-controller;
		#interrupt-cells = <1>;
		interrupts = <24>;
	};

	snps_accel@0 {
		compatible = "snps,accel", "simple-bus";
		#address-cells = <1>;
		#size-cells = <1>;
		reg = <0x0 0x10000000 0x0 0x30000000>;
		ranges = <0x10000000 0x0 0x10000000 0x30000000>;

		remoteproc_vpx0: remoteproc_vpx@0x18000000 {
			compatible = "snps,vpx-rproc";
			reg = <0x18000000 0x01000000>;
			firmware-name = "Deployment_vpx.elf";
			snps,arcsync-ctrl = <&arcsync0>;
			snps,arcsync-core-id = <0x0>;
			snps,arcsync-cluster-id = <0x1>;
			snps,auto-boot;
		};

		remoteproc_npx0: remoteproc_npx@0x5000000 {
			compatible = "snps,npx-rproc";
			reg = <0x20000000 0x2000000>;
			firmware-name = "Deployment_l2.elf";
			snps,npu-cfg = <&npu_cfg0>;
			snps,cluster-restart;
			snps,arcsync-ctrl = <&arcsync0>;
			snps,arcsync-core-id = <0x0>;
			snps,arcsync-cluster-id = <0x0>;
			snps,auto-boot;
		};

		remoteproc_npx1: remoteproc_npx@0x8000000 {
			compatible = "snps,npx-rproc";
			reg = <0x10000000 0x2000000>;
			firmware-name = "Deployment_l1.elf";
			snps,arcsync-ctrl = <&arcsync0>;
			snps,arcsync-core-id = <0x1>;
			snps,arcsync-cluster-id = <0x0>;
			snps,auto-boot;
		};

		app_npx2: app_npx@2 {
			compatible = "snps,accel-app";
			reg = <0x30000000 0x10000000>;
			snps,arcsync-ctrl = <&arcsync0>;
			snps,main-rproc = <&remoteproc_npx0>;
			interrupts-extended = <&arcsync0 0>;
		};
	};
```

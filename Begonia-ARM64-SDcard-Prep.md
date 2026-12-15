<html><body>
<!--StartFragment--><h1 data-pm-slice="0 0 []">💿 Building a Bootable ARM64 Linux microSD Card for <code>begonia</code></h1><p>This guide walks you through preparing a bootable <strong>microSD card</strong> containing a native <strong>ARM64 (<code>aarch64</code>) GNU/Linux</strong> root filesystem to boot via <strong>U-Boot</strong> on the <strong>Xiaomi Redmi Note 8 Pro (<code>begonia</code>)</strong>.</p><blockquote><p><strong>Note:</strong> You can use <strong>any</strong> Linux distribution (Debian, Devuan, Alpine Linux, Arch Linux ARM, postmarketOS, Void Linux, etc.) as long as the root filesystem is built for the <strong><code>aarch64</code> (<code>arm64</code>)</strong> architecture.</p></blockquote><h2>📋 Prerequisites</h2><h3>Hardware</h3><ul><li><p><strong>Xiaomi Redmi Note 8 Pro (<code>begonia</code> / <code>begoniain</code>)</strong> with U-Boot already flashed.</p></li><li><p>A <strong>microSD card</strong> (minimum <strong>8 GB</strong>, Class 10 / U1 or faster recommended).</p></li><li><p>A PC running Linux (or WSL2 / Linux VM with direct USB card reader passthrough).</p></li></ul><h3>Host Packages</h3><p>Make sure the following utilities are installed on your host PC:</p><ul><li><p><code>parted</code></p></li><li><p><code>dosfstools</code> (<code>mkfs.vfat</code>)</p></li><li><p><code>e2fsprogs</code> (<code>mkfs.ext4</code>)</p></li><li><p><code>tar</code></p></li><li><p><em>(Optional)</em> <code>qemu-user-static</code> &amp; <code>binfmt-support</code> (required only if you want to <code>chroot</code> into the ARM64 rootfs from an <code>x86_64</code> PC).</p></li></ul><h3>Required Files</h3><p>Prepare the following files beforehand:</p><ol><li><p><strong>ARM64 Rootfs Tarball</strong> (e.g., <code>rootfs-arm64.tar.xz</code> or <code>rootfs-arm64.tar.gz</code>) from your chosen distribution.</p></li><li><p><strong>Linux Kernel Image</strong> built for <code>begonia</code> (<code>Image</code> or <code>Image.gz</code>).</p></li><li><p><strong>Device Tree Blob (DTB)</strong> for <code>begonia</code> (e.g., <code>mt6785-xiaomi-begonia.dtb</code>).</p></li><li><p><strong>Kernel Modules</strong> (<code>/lib/modules/&lt;kernel-version&gt;/</code>), if your kernel relies on external loadable modules (<code>.ko</code>).</p></li></ol><h2>1. Identify the microSD Block Device</h2><p>Insert your microSD card into your PC and list all connected storage devices:</p><pre><code>lsblk
</code></pre><p>Identify your microSD card by its size (for example, <code>/dev/sdb</code> or <code>/dev/mmcblk0</code>).</p><blockquote><p>⚠️ <strong>CRITICAL WARNING:</strong> Double-check the device name! Selecting the wrong block device (such as <code>/dev/sda</code> or <code>/dev/nvme0n1</code>) will permanently wipe your PC's internal drive.</p></blockquote><p>In the commands below, replace <strong><code>/dev/sdX</code></strong> with your actual microSD device node.</p><p><em>(Note: If your card reader exposes the card as <code>/dev/mmcblk0</code>, the partitions will be named <code>/dev/mmcblk0p1</code> and <code>/dev/mmcblk0p2</code> instead of <code>/dev/sdX1</code> and <code>/dev/sdX2</code>.)</em></p><h2>2. Partition and Format the microSD Card</h2><p>We will create a <strong>GPT</strong> partition table with two partitions:</p><ol><li><p><strong>Partition 1 (<code>512 MiB</code>, <code>FAT32</code>)</strong>: Boot partition storing the kernel, DTB, and <code>extlinux.conf</code>.</p></li><li><p><strong>Partition 2 (<code>Remaining space</code>, <code>ext4</code>)</strong>: Root partition storing the ARM64 Linux root filesystem.</p></li></ol><pre><code># Unmount any auto-mounted partitions on the microSD card
sudo umount /dev/sdX* 2&gt;/dev/null || true

# Create a fresh GPT partition table and two partitions
sudo parted -s /dev/sdX mklabel gpt
sudo parted -s /dev/sdX mkpart boot fat32 1MiB 513MiB
sudo parted -s /dev/sdX set 1 boot on
sudo parted -s /dev/sdX mkpart rootfs ext4 513MiB 100%

# Inform the OS of partition table changes
sudo partprobe /dev/sdX

# Format both partitions
sudo mkfs.vfat -F 32 -n BOOT /dev/sdX1
sudo mkfs.ext4 -F -L ROOTFS /dev/sdX2
</code></pre><h2>3. Mount Partitions and Extract the ARM64 Rootfs</h2><p>Create temporary mount points, mount both partitions, and extract your chosen <code>aarch64</code> rootfs tarball onto the second partition:</p><pre><code>sudo mkdir -p /mnt/begonia_boot /mnt/begonia_root
sudo mount /dev/sdX1 /mnt/begonia_boot
sudo mount /dev/sdX2 /mnt/begonia_root

# Extract the ARM64 rootfs while preserving file permissions and ownership
sudo tar -xpf /path/to/rootfs-arm64.tar.xz -C /mnt/begonia_root --numeric-owner
</code></pre><p><em>(Alternative)</em> If you are bootstrapping a Debian/Devuan rootfs from scratch on an <code>x86_64</code> host:</p><pre><code>sudo debootstrap --arch=arm64 --foreign stable /mnt/begonia_root
sudo chroot /mnt/begonia_root /debootstrap/debootstrap --second-stage
</code></pre><h2>4. Configure the Root Filesystem</h2><h3>A. Install Kernel Modules (If Applicable)</h3><p>If your kernel uses external modules, copy them into <code>/lib/modules/</code> inside the rootfs:</p><pre><code>sudo mkdir -p /mnt/begonia_root/lib/modules
sudo cp -r /path/to/modules/&lt;kernel-version&gt; /mnt/begonia_root/lib/modules/
</code></pre><h3>B. Configure <code>/etc/fstab</code></h3><p>On <code>begonia</code>, the microSD card is typically enumerated by the Linux kernel as <code>/dev/mmcblk1</code>. Write a clean <code>/etc/fstab</code> so the root and boot partitions mount properly at boot:</p><pre><code>cat &lt;&lt; 'EOF' | sudo tee /mnt/begonia_root/etc/fstab
# &lt;file system&gt;   &lt;mount point&gt;   &lt;type&gt;   &lt;options&gt;          &lt;dump&gt;  &lt;pass&gt;
/dev/mmcblk1p2    /               ext4     defaults,noatime   0       1
/dev/mmcblk1p1    /boot           vfat     defaults,noatime   0       2
EOF
</code></pre><h3>C. Set Root Password, Hostname &amp; DNS (Recommended)</h3><p>If your rootfs tarball does not have a default password or network resolver configured, set them up now:</p><pre><code># Set hostname
echo "begonia-linux" | sudo tee /mnt/begonia_root/etc/hostname

# Set temporary DNS for package installation after first boot
echo "nameserver 1.1.1.1" | sudo tee /mnt/begonia_root/etc/resolv.conf

# Chroot into the ARM64 rootfs to set the root password (requires qemu-user-static on x86_64)
sudo chroot /mnt/begonia_root passwd root
</code></pre><h2>5. Install Kernel, DTB, and Configure <code>extlinux.conf</code></h2><p>Copy the kernel image and DTB to the <code>FAT32</code> boot partition (<code>/mnt/begonia_boot</code>), then create the <code>extlinux/extlinux.conf</code> boot configuration file read by U-Boot:</p><pre><code>sudo mkdir -p /mnt/begonia_boot/extlinux
sudo cp /path/to/Image.gz /mnt/begonia_boot/
sudo cp /path/to/mt6785-xiaomi-begonia.dtb /mnt/begonia_boot/
</code></pre><p>Create <code>/mnt/begonia_boot/extlinux/extlinux.conf</code>:</p><pre><code>cat &lt;&lt; 'EOF' | sudo tee /mnt/begonia_boot/extlinux/extlinux.conf
default linux
timeout 30

label linux
    menu label Native ARM64 Linux on begonia
    kernel /Image.gz
    fdt /mt6785-xiaomi-begonia.dtb
    append root=/dev/mmcblk1p2 rw rootwait console=tty0
EOF
</code></pre><blockquote><p><strong>Configuration Notes:</strong></p><ul><li><p>If you are using an uncompressed kernel image (<code>Image</code>), update <code>kernel /Image.gz</code> to <code>kernel /Image</code>.</p></li><li><p>Adjust the <code>fdt</code> filename if your DTB uses a different name.</p></li><li><p>Depending on your kernel tree, you may need extra <code>append</code> parameters such as <code>clk_ignore_unused pd_ignore_unused</code> or <code>earlycon</code>.</p></li></ul></blockquote><h2>6. Sync and Safely Unmount</h2><p>Flush all cached writes to the microSD card before unmounting and removing it from your PC:</p><pre><code>sync
sudo umount /mnt/begonia_boot /mnt/begonia_root
sudo rmdir /mnt/begonia_boot /mnt/begonia_root
</code></pre><h2>7. Booting on <code>begonia</code></h2><ol><li><p>Insert the prepared microSD card into your <strong>Xiaomi Redmi Note 8 Pro (<code>begonia</code>)</strong>.</p></li><li><p>Power on the device and enter <strong>U-Boot</strong> (depending on whether you flashed U-Boot to <code>boot</code> or <code>recovery</code>).</p></li><li><p>U-Boot will scan the microSD card for <code>/extlinux/extlinux.conf</code>, load the kernel and DTB into memory, and boot directly into your ARM64 Linux environment.</p></li></ol><h2>🛠️ Troubleshooting</h2>
Symptom | Possible Cause & Solution
-- | --
U-Boot cannot find extlinux.conf | Ensure Partition 1 is formatted as FAT32, has the boot flag enabled, and the file path is strictly /extlinux/extlinux.conf.
Kernel panics (VFS: Unable to mount root fs) | Check whether your kernel enumerates the microSD card as /dev/mmcblk1 or /dev/mmcblk0, and update root=/dev/mmcblkXp2 in both extlinux.conf and /etc/fstab.
Black screen after U-Boot hands off to kernel | Verify that SimpleFB / framebuffer support is enabled in your kernel config and console=tty0 is present in append.
System freezes mid-boot due to clock/power gating | Add clk_ignore_unused pd_ignore_unused to the append line in extlinux.conf.

<!--EndFragment-->
</body>
</html>

# Arch Linux Custom VM Installation – Process Documentation

1. Environment Setup

1. Host operating system: macOS
2. Virtualization software: Oracle VM VirtualBox
3. Guest operating system: Arch Linux (x86_64)
4. Firmware mode: UEFI
5. Disk type: Virtual SATA disk
6. Network configuration: NAT


2. Booting the Arch Linux Installer

1. Downloaded the official Arch Linux ISO.
2. Created a new VirtualBox VM configured for Linux (64-bit).
3. Enabled EFI boot mode in VM settings.
4. Attached the Arch Linux ISO as an optical disk.
5. Booted into the Arch Linux live environment (`archiso`).
6. Confirmed automatic root login.


 ##3. Network Configuration

1. Verified network connectivity using:


   ping -c 3 archlinux.org
   
2. Successful responses confirmed internet access via DHCP.


##4. Disk Identification

1. Listed block devices using: lsblk
   
2. Identified the primary disk as `/dev/sda`.



## 5. Disk Partitioning

1. Opened the partition editor: cfdisk /dev/sda

2. Created a GPT partition table.
3. Created a 512 MB EFI System Partition.
4. Created a root partition using remaining disk space.
5. Wrote the partition table to disk and exited.


## 6. Filesystem Creation

1. Formatted the EFI partition:    mkfs.fat -F32 /dev/sda1

2. Formatted the root partition:  mkfs.ext4 /dev/sda2
  


## 7. Mounting Filesystems

1. Mounted the root filesystem:

   mount /dev/sda2 /mnt

2. Created the boot directory:

mkdir -p /mnt/boot

3. Mounted the EFI partition:

  mount /dev/sda1 /mnt/boot



## 8. Base System Installation

1. Installed the base Arch system and essential packages:

 pacstrap -K /mnt base linux linux-firmware nano networkmanager
   

## 9. Filesystem Table Configuration

1. Generated the filesystem table:
 genfstab -U /mnt >> /mnt/etc/fstab

   2. Verified correct mount entries.



## 10. Chroot into Installed System

1. Entered the new system environment:

  arch-chroot /mnt




## 11. Time Zone Configuration

1. Set the system time zone:

   ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
   
2. Synced hardware clock:

   hwclock --systohc



## 12. Localization

1. Edited locale configuration:

 nano /etc/locale.gen
  
2. Uncommented:

  en_US.UTF-8 UTF-8
   
3. Generated locales:
   Locale-gen

   4. Set default locale:


   echo "LANG=en_US.UTF-8" > /etc/locale.conf
## 13. Hostname Configuration

1. Set system hostname:

echo "archlinux" > /etc/hostname
 
2. Edited hosts file:

 nano /etc/hosts
  
3. Added:


   127.0.0.1   localhost
   ::1         localhost
   127.0.1.1   archlinux.localdomain archlinux




## 14. Root Password

1. Set root password:


   passwd
   



## 15. Bootloader Installation (systemd-boot)

1. Installed systemd-boot:


   bootctl install
   
2. Created boot entry:

 nano /boot/loader/entries/arch.conf
   
3. Added:


   title   Arch Linux
   linux   /vmlinuz-linux
   initrd  /initramfs-linux.img
   options root=/dev/sda2 rw
  


## 16. Network Services

1. Enabled NetworkManager:


   systemctl enable NetworkManager
   


## 17. User Accounts and Sudo

1. Installed sudo:

 pacman -S sudo
 
2. Created user accounts:


   useradd -m molly
   useradd -m codi

3. Set passwords for both users.
4. Added users to wheel group:


   usermod -aG wheel molly
   usermod -aG wheel codi
   
5. Enabled sudo for wheel group:


   EDITOR=nano visudo
 
6. Uncommented:


   %wheel ALL=(ALL) ALL
  



## 18. Shell Installation and Customization

1. Installed zsh:

pacman -S zsh

2. Set zsh as default shell:

   chsh -s /bin/zsh molly
   chsh -s /bin/zsh codi
 
3. Added aliases and color support in `.zshrc`:


   alias ll='ls -la --color=auto'
   alias gs='git status'
   alias cls='clear'
   



## 19. SSH Installation

1. Installed OpenSSH:

   pacman -S openssh
   
2. Enabled SSH service:

 
   systemctl enable sshd




## 20. Desktop Environment Installation

1. Installed Xorg, LXQt, and display manager:
pacman -S xorg lxqt sddm

2. Enabled display manager:


   systemctl enable sddm




## 21. Finalization

1. Exited chroot:

exit

2. Unmounted all filesystems:

 umount -R /mnt

3. Shut down system:

   shutdown now

4. Removed Arch ISO from VirtualBox.
5. Booted into the installed Arch Linux system.


Problems and resolutions:

Confusion Between the Arch ISO and the Installed System
The system continued to display the archiso environment after installation, which made it unclear whether Arch was installed correctly.
This occurred because the installer environment remains active until the system is rebooted into the installed OS.
The issue was resolved by verifying installed files, exiting the installer, removing the ISO, and rebooting.

2.)Entering chroot Before the Base System Was Fully Installed
Attempted to enter the chroot environment before the base system was properly installed, resulting in missing commands.
This happened because chroot requires a complete filesystem hierarchy created by pacstrap.
The issue was fixed by re-running the base installation and only entering chroot after confirming system files existed.

3.)Incorrect or Missing Mounts During Installation
Installation steps failed when partitions were not mounted correctly.
The root and EFI partitions must be mounted in the correct locations before installing the system.
Unmounting all partitions and remounting them in the correct order resolved the issue.

4. pacstrap Appearing to Run Without Installing Files
pacstrap appeared to complete but did not populate the expected system directories.
This occurred due to running pacstrap with incorrect mounts or in the wrong environment.
Re-running pacstrap after verifying mounts resolved the problem.

5. Insufficient Virtual Machine Memory
The VM failed to boot and consistently returned to the EFI menu.
This was caused by an extremely low memory allocation in VirtualBox.
Increasing the VM’s memory to an appropriate level resolved the issue.

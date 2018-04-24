#!/bin/bash
str=("b" "c" "d" "e" "f" "g" "h" "i")
for  letter in ${str[@]}
do
   echo $letter

   parted /dev/sd${letter} mklabel gpt
   parted /dev/sd${letter} print
   echo "Ignore" | parted /dev/sd${letter} "mkpart primary ext4 0 -1"
   #echo "Ignore" | parted /dev/sdd "mkpart logic ext4 0 -1"
   mkfs.ext4 /dev/"sd${letter}"1
done
mkdir -p /mnt/{disk1,disk2,disk3,disk4,disk5,disk6,disk7,disk8}
echo "/dev/sdb1 /mnt/disk1   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sdc1 /mnt/disk2   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sdd1 /mnt/disk3   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sde1 /mnt/disk4   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sdf1 /mnt/disk5   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sdg1 /mnt/disk6   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sdh1 /mnt/disk7   ext4  defaults  0 0" >>/etc/fstab
echo "/dev/sdi1 /mnt/disk8   ext4  defaults  0 0" >>/etc/fstab
mount -a
https://blog.csdn.net/qq_27078095/article/details/56865443

                                                                                                                                                             
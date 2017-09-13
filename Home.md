# Welcome to the felixrepo wiki!


## When doing Audits:

df -h
cat/etc/issue
top
free -m
grep -i error /var/log/asterisk/full
grep -i error /var/log/messages
lspci -vv | grep -i raid



- lscpu or cat /proc/cpuinfo
- dmidecode
- dmidecode | grep -A3 '^System Information'
- biosdecode
- lsblk
- Memory check RAM - free -m | awk  '/Mem:/{print $2}'
- Check if RAID exists:
                - cat /proc/mdstat
                - lspci -vv | grep -i raid
                - mdadm -D /dev/mdxx
                - mdadm --examine /dev/sd[a-b]
- Check Hard Disk Drives and logical or physical partitions
                - fdisk -l
                - sfdisk -l -uM
                - lsblk
                - Check disks even if not mounted --- fdisk -l 2>/dev/null | grep "Disk \/" | grep -v "\/dev\/md" | awk '{print $2}' | sed -e 's/://g'
                - It is an LVM logical volume
                                lvdisplay to see logival volumes
                                vgdisplay to see volume groups
                                pvdisplay to see physical volumes


Check for python


journalctl -f
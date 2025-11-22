
Here you will find info and links to the latest versions of the Dabien builds.

## Latest ISOS
At the moment you will find tested Dabien ISO's, demos and other stuff on this Google drive link
> Google link: https://drive.google.com/drive/folders/16KeaBQv0rT0PH0iqkDsIIzNs1lk2AK8S?usp=sharing

## What is Dabien?
Dabien is a Debian version made using the Debian Live Build platform to cover the need for Danish pre-configuration and some beautification of the Gnome desktop. Also the need to make a USB stick with persistence is prioritized.
Among the files on the Goggle drive page above, there is a pdf file with embedded video that you can watch using a good PDF viewer, e.g. Okular.

## How to's

### How to ISO
Iso's are made in Debian using the present dabien-\<versionname\>.sh script. After fixing the home directory link in the top of the script, AND adjusting the package lists if you want,- just use 'sudo ./dabien-\<versionname\>', then after some time you have a Dabien.

### How to USB stick
1. Read-only stick Linux. The simplest is to just use the commandline: After finding the harddisk with 'sudo fdisk -l' use 'sudo dd if=filename.iso of=/dev/sdX bs=10M status=progress; sync'. This will NOT give an USB with persistence but just a readonly stick that can be used as LIVE/Install USB
2. Read-only stick Windows. Use an image tool like Rufus: https://rufus.ie 
3. Writable stick. Boot the stick to ram (append manually 'toram' to boot options duing boot) OR have a second USB stick available also. Then you can modify the target USB stick using the 'disks' tool inside gnome. 
> 1. make a partition table on the target disk, type 'gpt'
> 2. make a fat32 partition called 'LIVE', size: 5 GB
> 3. make an ext4 partition with encryption called 'persistence', size: the rest of the harddisk
> 4. using the play buttons in the disks GUI, mount both partitions, i.e. the LIVE and persistence partitions   
> 5. open a terminal and copy the image medium from /run/live/medium to the /medium/user/LIVE path: 
>    'sudo rsync -avH /run/live/medium/ /medium/usr/LIVE/ --progress; sync'
> 6. make the persistence.conf file. In the same terminal do 'echo "/ union" | sudo tee /media/persistence/persistence.conf' 
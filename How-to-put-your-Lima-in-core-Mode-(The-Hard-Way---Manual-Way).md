# The Benefits of the Core Mode:
Putting your device in Core Mode has many benefits:
* The possibility to have something wrong when setting up or installing other software reduced as it's a near base system
* You are already running other appliances already but you have some speed or reactivity problems
 
***

## Prerequisites
> The case of bricking the device is always there as the OS and this tutorial is not foolproof.
> It is recommended to make a Full dump of the eMMC via RKDumper
> Do not disconnect or reboot during the process (until stated) as it can cause a bootloop
*  A SCP capable software for browsing the /system partition (ex: WinSCP on windows)
*  Your ssh private key used for the rooting
*  This tutorial
*  Connect to ssh and make a screenshot of htop to compare the before and after.

## What to do
> For simplicity reasons, we will move files to other folders to keep an eye of what is already done (its trickier if we have to check the permissions of all the files)
### init.d folder
after connecting, please go to the root of the filesystem (you are automatically redirected to /home/root)
then go to /etc/init.d folder
create a disabled folder
move these files into the disabled folder:
* getstatus
* beacon
* monit
* fwupdater
* krb5-admin-server
* krb5-kdc
* lima-kb-events
* lima-led-blink
* lima-led-blink-ext
* lima-selftest
* lima-share-srv
* minicore
* nginx
* redis-server
* samba.sh

### Cron
return to /etc
create a folder named nocron
move these files from the cron.d folder to nocron
* lima.crom
* lima-share.cron

When done you can reboot your device and login to ssh and launch htop to see the result.
keep it connected at least half an hour to check that the is not stuck in a possible restart loop 


***
# Photos
![](https://github.com/ddrmax/FreeYourLima/blob/master/Photos/2019-05-14%20(2).png?raw=true)

 
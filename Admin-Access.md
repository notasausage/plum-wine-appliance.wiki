# Gaining Admin Access to Your Plum

This guide covers how to get access to the admin interface on your Plum wine appliance in order to clear errors, free a stuck bottle, and start enjoying 🍷 wine by the glass again.

**Note**: This is mostly thanks to the great work from [PaulieD8686](https://www.reddit.com/user/PaulieD8686/) and shared via [/wine on Reddit](https://www.reddit.com/r/wine/comments/13hoo7b/plum_wine_dispenser/).

**IN PROGRESS**: This guide still needs work and is currently in progress.

## Prerequisites

While there may be a way to remotely access the Plum’s internal software over the network, this method requires you to disassemble the appliance, make a copy of the software, modify it to allow network access, and then run commands remotely as an admin.

### Physical Tools

This process requires taking the back cover off the appliance, unscrewing the Raspberry Pi from the case (this is the hardest part because the mounting screws are tight and have little clearance), and pulling the microSD card out of Pi. A [mini ratchet wrench with swappable bits](https://amzn.to/44qrVAD) is perfect for the job.

### Software Tools

I did everything from my Windows machine but it’s probably easier from a linux box if you have one and the skills. I have a usb card reader for windows and used these tools:

* https://www.diskinternals.com/linux-reader/ to create an image file from the sd card (for backup purposes)
* https://etcher.balena.io/ to burn the image file to an sd card
* https://www.paragon-software.com/us/home/linuxfs-windows/ for mounting the linux partitions from windows so you can edit the files

### Hardware (Optional)

#### SD Card for New Image

Buy new microSD card(s) so that you don't touch your original image. The one in the Plum’s Raspberry Pi is 4GB so they are very inexpensive and that's all you really need.

#### SD Card Reader Extension

In order to easily access the SD card in the future, I purchased [this SD card extender](https://amzn.to/45FCCPp), looped it up through the argon access panel (and let it hang loose in there) and then closed up the machine. This way, if I ever need to pull out the SD card in the future, I only need to unscrew the single screw to access it.

Adafruit also sells [an SD card extension](https://www.adafruit.com/product/3688).

## Accessing the Plum SD Card

While you may be able to access the Plum’s internal Raspberry Pi and SD card by just removing the back panel of the appliance, the clearance is very tight and thus it’s recommended to do a full disassembly instead.

## Customizing the Plum Software Image

Follow these steps to create a new image of the Plum software on your new microSD card, saving the original image and microSD card as a backup.

### Create Image of the Existing Plum Software

Use linux reader to create an image of the sd card from the plum and then set that sd card aside

### Burn Image to New SD Card

Use balena to burn that image to a new sd card

### Mount the New SD Card Image

Use `linuxfs` to mount the image which will create 3 new drives in Windows. There are two identical 700MB partitions and a 2.25GB partition (there is also a 40MB FAT32 partition).

## Enabling SSH Access

`/etc/ssh/sshd_config` (on both 700MB partitions)

Edit two lines
allow password auth with `PasswordAuthentication yes`
disable empty passwords with `PermitEmptyPasswords no`
/etc/shadow (both 700mb partitions)
These files may be read-only. You can temporarily change that to edit them, then set them back to read-only.
Edit two lines
add "hackerman" as password for plum-app account (md5 format)
plum-app:$1$xyz$R48bKSLQywRmPhgxFaQdu0:15069:0:99999:7:::
add "hackerman" as password for plum-packaging (sha-256 format)
Plum-packing:$6$xyz$kLaSgq16.g7kEhY1fFuz1dmg7od4jxvYHgzSgjFC4gLBNq/qhFm64z802NJAEuqNUnbyniHPiG.UR4aQAYSRM.:15069:0:99999:7:::
(from win on the 2.5gb partition - /home/plum-app and /home/plum-packing - on win don't worry about the permissions)
(from linux /var/home/plum-app and /var/home/plum-packing)
create .ssh dir, chown and set perms 0700
create .ssh/authorized_keys file, chown and set perms 0600
// - add id_rsa.pub public key to .ssh/authorized_keys
open /lib/ssh/ssh_host_rsa_key.pub and copy the contents into .ssh/authorized_keys

okay

plug 2 usbs inside, batocera one and cachy os one

`lsblk`
find the harddrive
find the usb (batocera)

sudo dd if=/dev/BATOCERA_USB of=/dev/HARDDRIVE bs=4M status=progress

wait

reboot
wait after reboot cause it will expand itself to fit all the space
thats it

* r2_control: ERROR! Failed to init memory_pool.  
Solution: The `memlock` of the current user should be set to `unlimited`.
This is done if you install the driver of the usb-board-driver following the `raven ii wiki`. The simulation mode does not need the others except the `memlock`.
* The problem caused by installing windows after ubuntu.  
Solution: https://askubuntu.com/questions/831216/how-can-i-reinstall-grub-to-the-efi-partition
Then if the system stuck at the ubuntu logo, check the `/etc/fstab` of the partitions.
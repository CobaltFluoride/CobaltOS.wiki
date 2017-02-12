Virtualizing CobaltOS is easy! It can be run in pretty well any machine, but some bios do not detect CobaltOS as an operating system, primarily UEFI motherboards, even in Legacy mode! Virtualizing is the recommended method anyways, because there is not much you can do with CobaltOS. Here are the steps for virtualizing in QEMU:  
`qemu-system-i686 -fda bootloader.img`  
This will load bootloader.img as a floppy. This can be loaded as a drive too, but that's not much use for installation purposes which will be worked on at a later date.  
In virtualbox you can load the image as a floppy.  
As of now, **QEMU** is the preferred method.
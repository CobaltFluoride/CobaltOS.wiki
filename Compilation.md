To compile CobaltOS, you must use NASM, as that is what the source is written for. This can be downloaded for Windows using your google-fu.  
Here's how to use nasm to compile CobaltOS  
`nasm -f bin bootloader.asm -o bootloader.img`  
**Note** that it is better to use the script in the github repo, as it will have the most up to date command to use. The github repo also has a virtualization script. The compilation script requires nasm, and the virtualization script requires qemu.  
**Note** that even though the scripts are one liners, you never know when this will change.
That is it. Move on to the next page, virtualizing.
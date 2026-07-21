
***
## ``` Table of Content``` 🪼:

 1. [Pull the file]

 2. [Edit]

 3. [Apply]

***

### ``` 1. Pull the file ```🕵️

* **NOTE: this method will involve using ```dd``` , ```Binwalk``` and ```unsquashfs``` ( + ``` mount ``` )command. Do so to avoid any .symlink error in case of extracting the whole .bin file ❗**

<br/> 

>Firstly,

We should already have the firmware.bin extracted from SPI flash chip. ( It's easy with a little bit of soldering skill ) 

Now run it through Binwalk:

   
     binwalk firmware.bin
   
Which should be like this:
   
    
<img alt="image" src="https://github.com/user-attachments/assets/49a43b99-48fa-4d80-aa0f-4f2603dc617e" />

>This provide important info when using ```dd``` later, We only need to look for the address for the Squash FS file

<br/>

>secondly,

we find the Offset and the byte count for the file: Which is here: (different per firmware file)
<img width="1269" height="25" alt="image" src="https://github.com/user-attachments/assets/b70ca697-9dd2-4383-9b6b-9f51fdb0517f" />

Now using the demical ( Not Hexdemical:0xXXXXX ) as offset and take the size as count:

    dd if=firmware.bin of=change-name-if-you-want.squashfs bs=1 skip=[input_offset_here] count=[input_size_here]

following the image of mine, it should be:

   dd if=firmware.bin of=abcxyz.squashfs bs=1 skip=1309804 count=5123362

And we will have the abcxyz.squashfs in our folder.\
<br/>

>Thirdly,

Mount the file as loop device (or loop drive i dont remember)  

    sudo mkdir /mnt/any-name  ##Make folder (as entry) for the file
    mount -o loop /directory/of/the/squashfs_file.squashfs /mnt/any-name  ## mount the file as loop device and use the `any-name` in the `mnt` dir.
    ##To unmount
    sudo unmount /mnt/any-name






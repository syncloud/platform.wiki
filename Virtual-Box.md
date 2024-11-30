1. Install Virtual Box
2. Extract syncloud-vbox-[version].vdi.xz file into syncloud-vbox-[version].vdi
3. Extend disk (default is only 3GB). This will give you 50GB.
````
VBoxManage modifymedium disk syncloud-amd64-[version].vdi --resize 50000
````

4. Create New VM

![image](https://github.com/user-attachments/assets/cbe89c83-6ea8-4f4c-9f48-4858838e197f)

5. Linux Debian x64 (no ISO file)

![image](https://github.com/user-attachments/assets/fb514f52-cf92-46eb-bc1c-910b4d48b17a)

6. Hardware (no EFI)

![image](https://github.com/user-attachments/assets/2292a604-1479-4ea4-86bf-852fb0ef55db)

7. Use existing virtual hard drive and select extracted vdi file

![image](https://github.com/user-attachments/assets/09aa18bc-4de7-4e05-bd64-b7f0079e56f5)


1. [Optional] Settings -> Network -> Adapter 1: Attach to "Bridged Adapter"

    This will allow VM to be on a separate IP on your network so it can do port mappings and be visible for a phone discovery.

1. Start

7. Activate by opening VM IP address in the browser

8. Extend boot disk in Settings - Internal Memory
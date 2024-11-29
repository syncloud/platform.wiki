1. Install Virtual Box
2. Extract syncloud-vbox-[version].vdi.xz file into syncloud-vbox-[version].vdi
3. Extend disk (default is only 3GB). This will give you 50GB.
````
VBoxManage modifymedium disk syncloud-amd64-[version].vdi --resize 50000
````

4. Create VM based on Debian x64 (do not select any ISO file)
5. Use existing virtual hard drive and select extracted vdi file
6. [Optional] Settings -> Network -> Adapter 1: Attach to "Bridged Adapter"

    This will allow VM to be on a separate IP on your network so it can do port mappings and be visible for a phone discovery.

6. Start

7. Activate by opening VM IP address in the browser

8. Extend boot disk in Settings - Internal Memory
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


8. Settings -> Network -> Adapter 1: Attach to "Bridged Adapter"

    This will allow VM to be on a separate IP on your network so it can do port mappings and be visible for a phone discovery.

![image](https://github.com/user-attachments/assets/e65c8d5c-179f-4c4b-b40a-e199584332fe)


9. Start

![image](https://github.com/user-attachments/assets/1606cfdd-7ba9-4407-bbc4-f50beae48076)

10. Login

    User: root

    Password: syncloud (it will not be visible when typing)

![image](https://github.com/user-attachments/assets/5f053e91-e15d-4cc9-a357-0ea3ef28fb66)

11. Get IP address

    Run `hostname I` and IPv4 (left part of the output, 192.168.1.182 in my case)

![image](https://github.com/user-attachments/assets/2dd9192b-49b2-4878-819e-37e085d30a9b)


12. Open in browser (ex: https://192.168.1.182)

![image](https://github.com/user-attachments/assets/43c106d7-ffca-4aec-8e3e-fab6634744b1)

13. Activate by following the wizard

![image](https://github.com/user-attachments/assets/bd27aae5-2b82-4be2-9a7c-be253cea0966)

14. After activation you may need to refresh browser page to accept browser risk warning again (it will go away within few minutes as devices gets HTTPS certificate and you switch to DNS name from Settings - Activation)
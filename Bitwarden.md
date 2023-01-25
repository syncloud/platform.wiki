This app manages it's users so you need to use Create Account button before you can use it.

#### Disable registration

Currently there is no way to do it using the UI, as a workaround you can change this variable:
```
SIGNUPS_ALLOWED=false
```
In this file
```
/var/snap/bitwarden/current/config/.env
```
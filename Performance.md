# CPU

![](https://github.com/syncloud/platform/blob/master/wiki/images/performance.png)

## Command:

```
openssl speed -engine padlock -evp aes-256-cbc -bytes 16 -multi [cores] 2>/dev/null | grep evp
```
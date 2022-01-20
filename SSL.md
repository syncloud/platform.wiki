# Generate new certificate

```
snap run platform.cli cert
```

# Debug

```
openssl s_client -connect [domain]:443

openssl s_client -connect [domain]:993

openssl s_client -connect [domain]:587 -starttls smtp
```
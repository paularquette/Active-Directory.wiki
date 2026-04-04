By default Active Directory does not have a KDS Root Key enabled for group managed service accounts (gMSA)'s.  In order to create a key you can run the following command:

```
Add-KdsRootKey -EffectiveImmediately
```
To redirect the CN=Computers container:

1. Create the OU if does not already exist of where you want new bound computer objects to land
2. At an administrative command prompt (%systemroot%\system32):
```
redircmp ou=NEW-OU,OU-PATH,OU-PATH,DC=DOMAIN-NAME,DC=COM
```
The Domain Controller that is running the PDC Emulator FSMO role should be pointed to a trustworthy time source.

To find the DC running the role you can run from an elevated command prompt:
```
netdom query fsmo
```

To change this DC to point to a trusthworthy NTP server you can run the following:
```
w32tm /config /manualpeerlist:NTP-SERVER_FQDN_GOES_HERE /syncfromflags:manual /reliable:yes /update​
Restart-Service w32time
```

On all of your other Domain Controllers you can then follow domhier:
```
w32tm /config /syncfromflags:domhier /reliable:no /update
Restart-Service w32time
```

You should then be able to resync time:
```
w32tm /resync
w32tm /resync /rediscover   (If /resync doesn't work, this should)
```

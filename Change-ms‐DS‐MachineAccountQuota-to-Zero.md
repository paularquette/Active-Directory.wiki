By default Active Directory lets every user bind 10 machines to the domain.  In today's world this is very bad from a security perspective.  

To see how things are currently configured:

```
Get-ADObject -Identity ((Get-ADDomain).distinguishedName) -Properties ms-DS-MachineAccountQuota
```

To follow best practices and set this value to zero:

```
Set-ADDomain -Identity ((Get-ADDomain).distinguishedName) -Replace @{“ms-DS-MachineAccountQuota”=”0”}
```
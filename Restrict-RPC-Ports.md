With the Registry Editior you can modify the following parameters for RPC.  The RPC Port key values discussed below are all located in the following Registry Key:

```
HKEY_LOCAL_MACHINE\Software\Microsoft\Rpc\
```

## Change RPC Ports

1. Create the Registry Key (folder) "Internet" in the RPC key listed above.
2. Under the Internet Key you just created add the following:
   * Ports (MULTI_SZ)
      * Example: 50000-51000
   * PortsInternetAvailable (REG_SZ)
      * Example: Y
   * UseInternetPorts (REG_SZ)
      * Example: Y

Restart the server for this to take affect.
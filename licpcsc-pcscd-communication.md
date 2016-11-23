**libpcsc pcscd communication**

**1.0 Connection sequence**

When an application is started that uses the lipcsc library, the connection sequence is started to connect the application to pcscd.  Here is the connection sequence.

| libpcsc                 |               | pcscd                   |
| ----------------------- |:-------------:| ------                  |
| CMD_VERSION with header | >>            | CMD_VERSION with header |
| CMD_VERSION             | <<            | CMD_VERSION             |

**1.1 Message Header**
The header is attached before all messages going from libpcsc to pcscd.  The header includes.
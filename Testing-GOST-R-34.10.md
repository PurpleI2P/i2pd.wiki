Create additional http proxy tunnel in the tunnels.conf
```
[GOSTProxy]
type=httpproxy
port=insert port number here
keys=gost.dat
signaturetype=65280
```
Connect through this proxy to 333.i2p or any other GOST-capable eepsite. It should respond.

65280 is GOST R 34.10-2001 CryptoProA  
65281 is GOST R 34.10-2012 tc26-paramSetA-256  
65282 is GOST R 34.10-2012 tc26-paramSetA-512  
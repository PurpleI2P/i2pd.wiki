tunnels.cfg is designed to support multiple I2P tunnels.  
Must be located in ~/.i2pd.  

Consists of multiple [client] and [server] sections.  
Each [client] specifies I2P client tunnel and each [server] specifies I2P server tunnel.  

Example of client tunnel:  

 `[client]`  
 `name=IRC`    
 `port=6668`  
 `destination=irc.echelon.i2p`  
 `keys=irc.dat `  
 
If keys is empty, transient keys will be created on every restart.  
If keys file is not found, new keys will be created and store into specified file.
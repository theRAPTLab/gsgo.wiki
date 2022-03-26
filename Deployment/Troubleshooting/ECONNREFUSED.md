In the server terminal:

```
Can't connect Error: connect ECONNREFUSED 127.0.0.1:1883                                                           
    at TCPConnectWrap.afterConnect [as oncomplete] (net.js:1159:16) {                                                            
  errno: -61,                                                                                                                    
  code: 'ECONNREFUSED',                                                                                                          
  syscall: 'connect',                                                                                                            
  address: '127.0.0.1',                                                                                                          
  port: 1883                                                                                                                     
}                                                                                                                                
PTRACK        MQTT Connection Closed    
```

This means your Pozyx MQTT server was not set up or you cannot access it.

See [Pozyx Setup](Tracking/Pozyx-Setup)
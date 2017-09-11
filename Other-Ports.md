# Other Ports

Some people use other port numbers than 80 and 443 on their servers. There can be many reasons for this. The question relevant for ```mod_md``` is: is your server _reachable_ on port 80 and/or 443?

If the answer is no, then ```mod_md``` cannot work on your installation. The ```ACME``` protocol it uses to obtain certificates requires that your server is _reachable_ on at least one of those ports.

If the answer is yes, ```mod_md``` needs to know which _local_ port is 80 and which one is 443 from the _outside_ (e.g. the internet, where Let's Encrypt requests are coming from). 

Some people use port forwarding in their firewall to make their _outside_ port go to a local machine onto a different port. In the configuration, you can let ```mod_md``` know this. Let's say your port 80 is forwarded to port 8000 and 443 is forwarded to 8001. Then you'd configure:

```
MDPortMap 80:8000 443:8001
```



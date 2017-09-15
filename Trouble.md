## Trouble Shooting

Right now, the log files are your friend when trouble shooting ```mod_md```. It can become quite chatty if you adjust the ```LogLevel``` accordingly, as in:

```
LogLevel md:debug
```

which gives you quite some information about what the module is doing. ```md:info``` is also a good configuration to start with and if you really need to see all requests sent to Let's Encrypt, you can go up to ```md:trace2```.


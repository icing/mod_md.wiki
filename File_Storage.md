# File Storage

```mod_md``` stores all data about your managed domains, as well as the certificates and key in the file system. If you administrate an Apache httpd server (and why else would you be reading this), it's good to know where things are.

By default, ```mod_md``` creates a sub directory inside ```ServerRoot``` named ```md```. On a typical Ubuntu installation, this would be ```/etc/apache2/md```. Inside, you'll find the following:

```
md-+--
   +- accounts            # ACME account information, one subdir/account
   +- archive             # copies of older domain data
   +- challenges          # temporary files for answering ACME challenges
   +- domains             # one subdir per MD, contains keys and certificates
   +- httpd.json          # properties of the server, e.g. which ports it listens on
   +- md_store.json       # SECRET for private key protection, store version info
   +- staging             # MD information during certificate process
   +- tmp                 # temporary holding place when activating staging info

```
When you look inside ```domains``` you see files like:

```
md/domains/your_domain.de
  +- chain.pem            # all certificates between your and a trusted root cert
  +- md.json              # all info about the managed domain itself
  +- cert.pem             # the certificate
  +- pkey.pem             # the private key, unencrypted
```
All these files belong to the user that _starts_ your server and, on most platforms, are only read/writeable by that user. On Ubuntu, this is ```root```. Since you probably heard that the internet is a dangerous place, the Apache ```httpd``` will switch to another user for its traffic serving processes. So, when something bad comes in, it can also use privileges from that user, not ```root```.

```mod_md``` also runs inside those _less privileged_ processes when it talks to outside servers (e.g. Let's Encrypt). That is why certain directories and files get special permissions. Again, on Ubuntu, the lesser user is called ```www-data``` and listings from a ```md``` store look like the following:

```
drwxr-xr-x  4 root     root 4096 Aug  2 15:42 accounts
drwx------ 12 root     root 4096 Aug  3 12:23 archive
drwxr-xr-x  2 www-data root 4096 Aug  2 17:02 challenges
drwx------  4 root     root 4096 Aug  3 12:23 domains
-rw-------  1 root     root   56 Aug  3 12:35 httpd.json
-rw-------  1 root     root  105 Jul 22 11:16 md_store.json
drwxr-xr-x  3 www-data root 4096 Aug  3 12:36 staging
drwx------  2 root     root 4096 Aug  3 12:23 tmp
```
if you are familiar with ```ls```, you can see that ```challenges``` and ```staging``` belong to user ```www-data``` while all other files and directories belong to ```root```. A mix is ```accounts``` that stays writeable only for ```root``` but lets everyone else read.






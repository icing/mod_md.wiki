# Edge Cases

## Some Invalid Configs

Here are some invalid configurations that you might stumble upon:

### Overlaps

Managed Domains each have a list of domain names and those names may not overlap. 
You cannot use the same domain name in 2 or more MDs. That will be an error and
your server will refuse to start.

```
ManagedDomain www.xxx.org bla.yyy.org
ManagedDomain www.yyy.org bla.yyy.org
```
will not work.

### Missing Names in ```manual``` mode

By default, a MD always accumulates all ```ServerName``` and ```ServerAlias``` domain names of all ```VirtualHost```s that it matches:

```
ManagedDomain www.xxx.org
<VirtualHost *:443>
  ServerName  www.xxx.org
  ServerAlias xxx.org
</VirtualHost>
```
will obtain a certificate matching _both_ www.xxx.org and xxx.org. The following, however, will _not_ work:
```
ManagedDomain www.xxx.org manual
<VirtualHost *:443>
  ServerName  www.xxx.org
  ServerAlias xxx.org
</VirtualHost>
```

as the name xxx.org is missing. A MD needs to cover the names of a ```VirtualHost``` completely.

### Orphaned MDs

You may remove a virtual host from your configuration and forgot to remove its Managed Domain, but that is fine. When ```mod_md``` encounters an orphaned domain, e.g. one that does not belong to any virtual host, it saves the data, but otherwise ignores it.

This might bite you, if you misspell names, however.
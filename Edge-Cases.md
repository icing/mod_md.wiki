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

### Missing Names

While one MD may cover several ```VirtualHost```s, it may never cover only _part of_ one. All ```ServerName``` and ```ServerAlias``` names must be listed.

```
ManagedDomain www.xxx.org
<VirtualHost *:443>
  ServerName  www.xxx.org
  ServerAlias xxx.org
</VirtualHost>
```
will not work.

### Orphaned MDs

You may remove a virtual host from your configuration and forgot to remove its Managed Domain, but that is fine. When ```mod_md``` encounters an orphaned domain, e.g. one that does not belong to any virtual host, it saves the data, but otherwise ignores it.

This might bite you, if you misspell names, however.
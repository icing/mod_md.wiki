## Trouble Shooting

The Apache log files are your friend when trouble shooting ```mod_md```. It can become quite chatty if you adjust the ```LogLevel``` accordingly, as in:

```
LogLevel md:debug
```

which gives you quite some information about what the module is doing. ```md:info``` is also a good configuration to start with and if you really need to see all requests sent to Let's Encrypt, you can go up to ```md:trace2```. However when all is fine, you do not need to configure log levels. The major messages are done at level ```notice``` which are then always logged.

## The Good

A typical log entry that tells your Managed Domain is well looks like this:

```
[DateTime] [md:debug] [pid NNN:tid nnnn] mod_md.c(633): \
  AH10053: md(eissing.org): is complete, cert expires Tue, 07 Nov 2017 08:01:00 GMT
```

This means that the MD ```eissing.org``` has everything it needs and that the certificate expires on November 7th. Some time before this, ```mod_md``` will try to get another certificate and replace the existing one.

When certificates have been retrieved and need activation, a log entry at level ```Notice``` is done:

```
[DateTime] [md:notice] [pid NNN:tid nnnn] AH10059: \
  The Managed Domain eissing.org has been setup and \
  changes will be activated on next (graceful) server restart.
```

which means you should make a reload (graceful restart) at the next convenient time. You might also encounter a variation of this log message, such as:

```
[DateTime] [md:notice] [pid NNN:tid nnnn] AH10051: \
  eissing.org: has been renewed successfully and should \
  be activated at Thu, 14 Sep 2017 13:18:00 GMT (this \
  requires a server restart latest in 23:00:26 hours) \
```

This message is logged when your MD has a still valid certificate, but a new one was retrieved and is ready to replace the existing one. There is no need to do that right away, but it would be nice to do that at the time listed. ```mod_md``` uses a 24 hour grace period here when exchanging two valid certificates, because clients with a wrong clock or timezone setting might reject the new certificate on the day it was issued.

Periodically, you will also see this in your logs:

```
[DateTime] [md:debug] [pid NNN:tid nnnn] mod_md.c(700): \
  AH10057: next run in 11:59:59 hours
```

because ```mod_md``` tries to run at least twice a day and check if everything is fine.


## The Bad

When things go slightly wrong or do not look correct, ```mod_md``` logs a message at ```ERR``` or ```WARNING``` level. This can be an error accessing the file system, an unexpected result when talking to the Certificate Authority or some misconfigurations:

 * _Missing_: a Managed Domain cannot be further processed because there is information missing that you need to provide. The common mistake here is that you have no ```MDCertificateAgreement``` configured or that the configured URL is not the one the CA (e.g. Let's Encrypt) wants to see.
 * _Forgotten_: you once configured a Managed Domain X. It has been stored in the file system. But the current Apache configuration no longer mentions X! If your server no longer serves X, you should remove X from ```mod_md```'s store (default is ```$ServerRoot/md/domains/X```). But maybe you just misspelled a ```ServerName```in a virtual host configuration? Better check.
 * _Orphaned_: you have configured a Managed Domain X, but there is no ```VirtualHost``` with ```ServerName``` or ```ServerAlias``` of that name. This might be what you want, but it could be a misspelling or a no longer needed MD.
 * _TooDumb_: ```mod_md``` has trouble understanding what you want. For example, you configured ```MDRequireHttps``` for X, but there is no virtual host for X that matches to the https port.
 * _Errored_: if files for an MD could not be loaded or had the wrong format, ```mod_md``` logs a warning and will ignore this MD until the next restart.

## The Ugly

### Version Mismatch

```mod_md``` keeps version information in the file system so that it can detect data from an older version of itself that need upgrading. When it encounters a store version from the future, e.g. from a ```mod_md``` version higher than itself, it fails hard.

This sounds more troublesome that it really is as store versions are not the same as module versions. Store version change rarely and you can often switch between different module versions without any issues. But they _may_ and eventually _will_ change. Always have a backup of your important data!

### Corrupted/Missing Files

When you accidentally delete (part of) your ```mod_md``` store, there are files that can be recovered (simply by signing up for new certificates) and files that will render the others invalid. The most important file is the top level ```md_store.json``` as that one holds encryption information for several of the key files. Therefore: always have a backup of your important data!

The good news is: there is nothing really that cannot be generated anew. If you remove the complete store and restart the server, ```mod_md``` will generate everything again, eventually. There are limits against abuse enforced by the CA. If Let's Encrypt sees too frequent request for a domain name, it will block you for a while.

### Let's Encrypt is down/unreachable

This could be really ugly for the Internet. It can cause trouble for your site if you used OCSP Stapling (and ```MDMustStaple on```), but otherwise the certificates you have remain valid. Signing up for new certs is, by default, done weeks in advance. You will see errors in the log that contacting the CA was unsuccessful. ```mod_md``` has a retry strategy that delays repeated attempts up to an hour.

### Let's Encrypt Refuses to Verify

You see an ```ERR``` in the log, such as

```
eissing.org: unexpected AUTHZ state %d at https://letsencrypt.org/...
```

which usually indicates that Let's Encrypt was unable to verify your domain name. The question now is: what is causing this? The following should be checked:

 * _Bugs_: there is a bug affecting ```mod_md``` so that it does something wrong here. Try to delete the intermediate information and reset the sign-up process. Remove the store directory ```$ServerRoot/md/staging/<md_name>``` and reload the server. This causes the sign-up process to restart. If the error goes away, something went sproink here. If it repeats, open an issue here and provide the staging data causing the problem, please.
 * _Internet_: it may be that Let's Encrypt cannot reach your server. The internet is a strange place and your server might be able to open connections to the outside, but not the other way around. Try connecting to your server with your cell phone without using WLAN. If that does not work, the problem might be your server, the firewall(s), the DSL modem, a router at your provider....
 * _Ports_: Let's Encrypt will only try to verify your server over ports 80 or 443. One of those need to be open for it. By default, mod_md tries the port 80. Should that not work in your setup, use ```MDPortMap``` to disable it.
 * _Names_: your Managed Domain normally collects all domain names from ```ServerName``` and ```ServerAlias``` configurations. The certificate requested will be valid for all those names. If you have a single domain name in this list that is not working, the certificate will not be issued. I had once one name which still pointed to an old IP address where I had forgotten to change the DNS record. So, check all domain names with your cell phone.


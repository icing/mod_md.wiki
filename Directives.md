When all is done as I would like it to be, you just add a single line to your Apache config and that's it. Suppose you own the domains ```example.org``` and ```www.example.org``` and have an Apache reachable under this domain, then you'd add

```
  ManagedDomain example.org www.example.org
```
to your Apache configuration and ```mod_md``` will get you a certificate from Let's Encrypt, install it in your file system and restart the server to activate it. It will the peridically 
check if all is fine and, 14 days before the certificate expires, get you a new one.

(***Attention:*** before you head off and add this to your server, see the list of current [limitations](#limitations)! Also, by ***default right now*** certificates are retrieved from the Let's Encrypt _staging_ environment. Which is a playground. When this thing really gets production ready, I will change  this default. Now you need to do that explicitly, if you feel so brave. See under ***Advanced Usage***)

(***More Attention:*** if you want to play around with this now, nothing will work until you agree to Let's Encrypt's [Terms of Service](#terms-of-service) and give a [Contact Email Address](#contact-information).

Of course, you still need to configure a ```VirtualHost``` (or several) for it that defines which resources/applications are served and what security restrictions you have etc. So, a more complete config example would look like this:

```
  ManagedDomain example.org www.example.org
  
  <VirtualHost *:443>
    ServerName example.org
    ServerAlias www.example.org
    
    SSLEngine on
    # no certificates specification needed!
    
    ...
  </VirtualHost>
```
You can define one Managed Domain for many names and hosts, such as:

```
  ManagedDomain a.example.org b.another.com
  
  <VirtualHost *:443>
    ServerName a.example.org
    
    ...
  </VirtualHost>

  <VirtualHost *:443>
    ServerName b.another.com
    
    ...
  </VirtualHost>
```
and ```mod_md``` will retrieve one certificate that works for both of them.

You want to use that certificate also for you mail server? Just add its domain name and the certificate will also be made to work for that one. The names you specify as ```ManagedDomain``` do not have to be _all_ used by your web server (caveat: if none is used, ```mod_md``` will be lazy and skip it).

Also, you do not _have to_ use the same certificate:

```
  ManagedDomain a.example.org
  ManagedDomain b.another.com
  
  <VirtualHost *:443>
    ServerName a.example.org
    
    ...
  </VirtualHost>

  <VirtualHost *:443>
    ServerName b.another.com
    
    ...
  </VirtualHost>
```
will create two separate certificates.

### Terms of Service

When you use ```mod_md``` you become a customer of the CA (e.g. Let's Encrypt) and that means you need to read and agree to their Terms of Service, so that you understand what they offer and what they might exclude or require from you. It's a legal thing.

```mod_md``` cannot, by itself, agree to such a thing. ***You*** need to agree to it. For your convenience, you can tell ```mod_md``` that it should tell the CA that you agree. You do that by configuring:

```
MDCertificateAgreement <url-of-terms-of-service>
```
In case of Let's Encrypt, their current [Terms of Service are here](https://letsencrypt.org/documents/LE-SA-v1.1.1-August-1-2016.pdf). Those terms might (and probably will) change over time. So, the certificate renewal might require you to update this agreement URL.

### Contact Information

Also, the ACME protocol requires you to give a contact url when you sign up. Currently, Let's Encrypt wants an email address (and it will use it to inform you about renewals or changed terms of service). ```mod_md``` uses the ```ServerAdmin``` email in your Apache configuration, so please specify the correct address there.

## Advanced Usage

### Certificate Authority and Protocol

The configuration directives
  * ```MDCertificateAuthority``` gives the URL where the certificate protocol can be reached.
  * ```MDCertificateProtocol``` specifies the protocol used (only ```ACME``` supported for now)

The default now is

```
MDCertificateAuthority  https://acme-staging.api.letsencrypt.org/directory
MDCertificateProtocol   ACME
```
When this becomes production ready, the default will be changed to ```https://acme-v01.api.letsencrypt.org/directory``` which hands out _real_ certificates.

### Drive Mode

```mod_md``` calls it _driving_ a protocol/domain to obtain the certificates. And there are two separate modes, the default being:

```
MDDriveMode  auto
```
where, unsurprisingly, ```mod_md``` will do its best to automate everything. The other mode is ```manual``` where mod_md will not contact the CA itself. Instead, you may use the provided command line utility ```a2md``` to perform this - separate from your httpd process.

(***Note***: ```auto``` drive mode requires ```mod_watchdog``` to be active in your server.)

### When to Renew

Normally, certificates are valid for around 90 days and ```mod_md``` will renew them the earliest 14 days before they expire. If you think this is too close, you can specify the number of days, as in:

```
MDRenewWindow   21d
```
or as in

```
MDRenewWindow   30s
```
but 30 seconds might be cutting things a little close.

### When and how often does it check?

When in ```auto``` drive mode, the module will check every 12 hours at least what the status of the managed domains is and if it needs to do something. On errors, for example when the CA is unreachable, it will initially retry after some seconds. Should that continue to fail, it will back off to a maximum interval of hourly checks.

***It will contact no outside server at startup!*** All driving is done when the server is running and serving traffic. There is nothing that delays the startup/restart of your httpd.

If a Managed Domain does not have all information, it will answer all requests with a ```503 Service Unavailable``` - assuming your client even wants to talk to it (it might fall back to another vhost TLS definition, depending how you server is setup).

Expired certificates will continue being used until a replacement is available. So, when your server clock freaks out, nothing gets thrown away automatically. Also, speaking of throwing things away: ```mod_md``` keeps a copy of previous certificates/keys when it renews a domain. You have those files as part of your backups, right?

### MD Specific Settings

All the configuration settings discussed so far should be done in the global server configuration. But you can still make settings _specific_ to a particular Managed Domain:

```
<ManagedDomain example.org>
    MDMember www.example.org
    MDDriveMode manual
    MDCertificateAuthority   https://someotherca.com/ACME
</ManagedDomain>
```
This allows you to have one domain from Let's Encrypt and a second from some other provider. Or also Let's Encrypt, but using another protocol (version).

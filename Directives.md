Regular mod_md documentation can be found in [Apache httpd 'trunk'](https://httpd.apache.org/docs/trunk/mod/mod_md.html)

## Basic configuration

When all is done as I would like it to be, you just add a single line to your Apache config and that's it. Suppose you own the domains ```example.org``` and ```www.example.org``` and have an Apache reachable under this domain, then you'd add

```
  MDomain example.org
```
to your Apache configuration and ```mod_md``` will get you a certificate from Let's Encrypt, install it in your file system and restart the server to activate it. It will the peridically 
check if all is fine and, 14 days before the certificate expires, get you a new one.

(***Attention:*** before you head off and add this to your server, see the list of current [limitations](#limitations)!)

(***More Attention:*** if you want to play around with this now, nothing will work until you agree to Let's Encrypt's [Terms of Service](#terms-of-service) and give a [Contact Email Address](#contact-information).

Of course, you still need to configure a ```VirtualHost``` (or several) for it that defines which resources/applications are served and what security restrictions you have etc. So, a more complete config example would look like this:

```
  MDomain example.org www.example.org
  ServerAdmin www-admin@example.org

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
  MDomain a.example.org b.another.com
  
  <VirtualHost *:443>
    ServerName a.example.org
    SSLEngine on
    ...
  </VirtualHost>

  <VirtualHost *:443>
    ServerName b.another.com
    SSLEngine on    
    ...
  </VirtualHost>
```
and ```mod_md``` will retrieve one certificate that works for both of them.

You want to use that certificate also for you mail server? Just add its domain name and the certificate will also be made to work for that one. The names you specify as ```MDomain``` do not have to be _all_ used by your web server (caveat: if none is used, ```mod_md``` will be lazy and skip it).

Also, you do not _have to_ use the same certificate:

```
  MDomain a.example.org
  MDomain b.another.com
  
  <VirtualHost *:443>
    ServerName a.example.org
    SSLEngine on    
    ...
  </VirtualHost>

  <VirtualHost *:443>
    ServerName b.another.com
    SSLEngine on
    ...
  </VirtualHost>
```
will create two separate certificates.

# Directives

* [MDomain](#mdomain)
* [\<MDomainSet\>](#mdomainset--md-specific-settings)
* [MDCAChallenges](#mdcachallenges)
* [MDCertificateAgreement](##mdcertificateagreement--terms-of-service)
* [MDCertificateAuthority](#mdcertificateauthority)
* [MDCertificateProtocol](#mdcertificateprotocol)
* [MDDriveMode](#mddrivemode--drive-mode)
* [MDMember](#mdmember)
* [MDMembers](#mdmembers)
* [MDNotifyCmd](#mdnotifycmd)
* [MDPortMap](#mdportmap)
* [MDPrivateKeys](#mdprivatekeys)
* [MDHttpProxy](#mdhttpproxy)
* [MDRenewWindow](#mdrenewwindow--when-to-renew)
* [MDStoreDir](#mdstoredir)

## MDomain

***Define list of domain names that belong to one group***<BR/>
`MDomain dns-name [ other-dns-name... ]`

Can be repeated multiple times. All dns-names listed in a MDomain will be Subject Alternative Names in the certificate.

## \<MDomainSet\> / MD Specific Settings

***Container for directives applied to the same managed domains***<BR/>
`<MDomainSet dns-name [ other-dns-name... ]>...</MDomainSet>`

All the configuration settings discussed should be done in the global server configuration. But you can still make settings _specific_ to a particular Managed Domain:

```
<MDomainSet example.org>
    MDMember www.example.org
    MDDriveMode manual
    MDCertificateAuthority   https://someotherca.com/ACME
</MDomainSet>
```

This allows you to have one domain from Let's Encrypt and a second from some other provider. Or also Let's Encrypt, but using another protocol (version).

## MDCAChallenges

***Type of ACME challenge***<BR/>
`MDCAChallenges name [ name ... ]`<BR/>
Default: `tls-sni-01 http-01`

Currently implemented are `tls-sni-01` and `http-01` challenge methods.

## MDCertificateAgreement / Terms of Service

***The URL of the Terms-of-Service document, that the CA server requires you to accept***<BR/>
`MDCertificateAgreement url-of-terms-of-service`<BR/>
Default: `empty` to force manually accepting agreement

Currently no default. You ***MUST*** manually add (and thus accept) the agreement.
For LetsEncrypt the current agremeement is `https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf`

When you use ```mod_md``` you become a customer of the CA (e.g. Let's Encrypt) and that means you need to read and agree to their Terms of Service, so that you understand what they offer and what they might exclude or require from you. It's a legal thing.

```mod_md``` cannot, by itself, agree to such a thing. ***You*** need to agree to it. For your convenience, you can tell ```mod_md``` that it should tell the CA that you agree. You do that by configuring:

```
MDCertificateAgreement <url-of-terms-of-service>
```
In case of Let's Encrypt, their current [Terms of Service are here](https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf). Those terms might (and probably will) change over time. So, the certificate renewal might require you to update this agreement URL.

## MDCertificateAuthority

***The URL of the ACME CA service***<BR/>
`MDCertificateAuthority url`<BR/>
Default: `https://acme-v01.api.letsencrypt.org/directory`

The URL where the CA offers its service.<BR/>
Staging: `https://acme-staging.api.letsencrypt.org/directory`<BR/>
Production: `https://acme-v01.api.letsencrypt.org/directory` 

## MDCertificateProtocol

***The protocol to use with the CA***<BR/>
`MDCertificateProtocol protocol`<BR/>
Default: `ACME`

Currently only ACME (LetsEncrypt) is implemented.

## MDDriveMode / Drive Mode

***Controls when `mod_md` will try to obtain/renew certificates***<BR/>
`MDDriveMode always|auto|manual`<BR/>
Default: `auto`

```mod_md``` calls it _driving_ a protocol/domain to obtain the certificates. And there are two separate modes, the default being:

```
MDDriveMode  auto
```
where, unsurprisingly, ```mod_md``` will do its best to automate everything. The other mode is ```manual``` where mod_md will not contact the CA itself. Instead, you may use the provided command line utility ```a2md``` to perform this - separate from your httpd process.

(***Note***: ```auto``` drive mode requires ```mod_watchdog``` to be active in your server.)

## MDMember

***Additional hostname for the managed domain***<BR/>
`MDMember hostname`

Alternative to `MDomain`

## MDMembers

***Controls if `ServerAlias` name are automatically added***<BR/>
`MDMembers auto|manual`<BR/>
Default: `auto`

Defines if ServerName and ServerAlias names of a VirtualHost are automatically added to the members of a Managed Domain or not.

## MDMustStaple

`MDMustStaple on|off`<BR/>
Default: `off`

Defines if newly requested certificate should have the OCSP Must Staple flag set or not. If a certificate has this flag, the server is ***required*** to send a OCSP stapling response to every client. This only works if you configure ```mod_ssl``` to generate this (see [SSLUseStapling](https://httpd.apache.org/docs/current/en/mod/mod_ssl.html#sslusestapling) and friends).

## MDNotifyCmd

`MDNotifyCmd <path to executable>`<BR/>
Default: `none`

Define a program to be called when the certificate of a Managed Domain has been obtained/renewed. The program is given the list of all MD names that have been processed successfully. The program should return 0 to indicate that the notification has been handled successfully.

## MDPortMap

***Map external to internal ports***<BR/>
`MDPortMap map1 [ map2 ]`<BR/>
Default: `80:80 443:443`

With MDPortMap you can tell it which 'Internet port' corresponds to which local port. A map is composed of external:internal port numbers.

## MDPrivateKeys

***Control type and size of keys***<BR/>
`MDPrivateKeys type [ params... ]`<BR/>
Default: 'RSA 2048'

Currently only supports RSA. `param` selects size of the key. Use `RSA 4096` for 4k keys.

## MDHttpProxy

***The URL of the http-proxy to use***<BR/>
`MDHttpProxy url` 

Use a proxy (on `url`) to connect to the MDCertificateAuthority url. Use if your webserver has no outbound connectivity in combination with your forward proxy.

## MDRenewWindow / When to renew

***Control when the certificate will be renewed***<BR/>
`MDRenewWindow duration`<BR/>
Default: 33%

If the validity of the certificate falls below `duration`, `mod_md` will get a new signed certificate.

Normally, certificates are valid for around 90 days and `mod_md` will renew them the earliest 33% of their complete lifetime before they expire (so for 90 days validity, 30 days before it expires). If you think this is not what you need, you can specify either the exact time, as in:
```
MDRenewWindow   21d
```
or as in
```
MDRenewWindow   30s
```
but 30 seconds might be cutting things a little close.<BR/>
Or you may specify another precentage:
```
MDRenewWindow   10%
```

### When and how often does it check?

When in ```auto``` drive mode, the module will check every 12 hours at least what the status of the managed domains is and if it needs to do something. On errors, for example when the CA is unreachable, it will initially retry after some seconds. Should that continue to fail, it will back off to a maximum interval of hourly checks.

***It will contact no outside server at startup!*** All driving is done when the server is running and serving traffic. There is nothing that delays the startup/restart of your httpd.

If a Managed Domain does not have all information, it will answer all requests with a ```503 Service Unavailable``` - assuming your client even wants to talk to it (it might fall back to another vhost TLS definition, depending how you server is setup).

Expired certificates will continue being used until a replacement is available. So, when your server clock freaks out, nothing gets thrown away automatically. Also, speaking of throwing things away: ```mod_md``` keeps a copy of previous certificates/keys when it renews a domain. You have those files as part of your backups, right?

## MDRequireHttps

This is a directive to ease ```http:``` to ```https:``` migration of your Managed Domains. With

```
MDRequireHttps temporary
```

you announce that you want all traffic via ```http:``` URLs to be _redirected_ to the ```https:``` ones, for now. If you want client to no longer use the ```http:``` URLs, configure

```
MDRequireHttps permanent
```

***This only works if your domains are reachable on the standard https port 443! ***

You can achieve the same with ```mod_alias``` and some ```Redirect``` configuration, basically. If you do it yourself, please make sure to exclude the paths ```/.well-known/*``` from your redirection, otherwise ```mod_md``` might have trouble signing on new certificates.

If you set this globally, it applies to all managed domains. If you want it for a specific domain only, use

```
<MDomainSet xxx.yyy>
  MDRequireHttps permanent
</MDomainSet>
```

You still need to define a VirtualHost for port 80. If that does not exist, no redirects will happen. 

### Permanent and Security

When you configure ```MDRequireHttps permanent```, an additional security feature is automatically applied: [HSTS](https://tools.ietf.org/html/rfc6797). This adds the header `Strict-Transport-Security` to responses sent out via ```https:```. Basically, this instructs the browser to only perform secure communications with that domain. This instruction holds for the amount of time specified in the header as ```max-age```. This is about half a year as generated by ```mod_md```. 

It is therefore advisable to first test the ```MDRequireHttps temporary``` configuration and switch to ```permanent``` only once that works satisfactory. 

## MDStoreDir

***Location for the mod_md files***<BR/>
`MDStoreDir path`<BR/>
Default: `md`

This is where `mod_md` will store all the files (i.e. account key, private keys and certs etc.)<BR/>
The path is relevant to `ServerRoot`.

## MDBaseServer

`MDBaseServer on|off`<BR/>
Default: `off`

Controls if the base server, the one outside all ```VirtualHost```s should be managed by ```mod_md``` or not. Default is to not do this, for the very reason that it may have confusing side-effects. It is recommended that you have virtual hosts for all managed domains and do not rely on the global, fallback server configuration.

## ServerAdmin / Contact Information

Also, the ACME protocol requires you to give a contact url when you sign up. Currently, Let's Encrypt wants an email address (and it will use it to inform you about renewals or changed terms of service). ```mod_md``` uses the ```ServerAdmin``` email in your Apache configuration, so please specify the correct address there.
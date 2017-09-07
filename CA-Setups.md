# CA Setups

"CA" is the common abbreviation for a _Certificate Authority_, e.g. the organisation
that hands out certificates. Let's Encrypt is a CA. So is Verisign and hundreds of
others.

So, how do you chose another CA than Let's Encrypt. And how do you get part of your
certificates from LE and others from somewhere else?

## The LE Defaults

```mod_md``` comes with a default configuration that obtains certificates
from [Let's Encrypt](https://letsencrypt.org) in the most easiest way. 
Specifically, these settings are as if your write:

```
MDCertificateAuthority https://acme-v01.api.letsencrypt.org/directory
# If you prefer to just do some test runs, use 
# MDCertificateAuthority https://acme-staging.api.letsencrypt.org/directory

MDCertificateProtocol ACME
# the protocol supported by LE in 2017

MDCAChallenges tls-sni-01 http-01
# which ACME challenge types shall be used
```

If another organisation offers the ACME protocol, you can configure
their URL as ```MDCertificateAuthority``` and ```mod_md``` will talk
to them.

While ACME is currently the only protocol supported by ```mod_md```, other
implementations are possible. One idea of mine for the future is a ```Static```
protocol that just uses the file system. For people who like the new configuration
possibilities and have certificates from somewhere else.

The challenge types are part of the ACME protocol. One uses port 443 and one
uses port 80. ```mod_md``` tries to figure out which ports the server listens on
and select the challenge accordingly. Should that be wrong, use this configuration
directive to force ```mod_md``` to a specific challenge type. The order you list it
also gives preference, so you might want to change it just for that.

## More CAs

What do you do when you want one managed domain from Let's Encrypt and another
from somewhere else? The configuration directives shown above can only be used
in the _global_ config part and apply to all managed domains.

Well, there is also ```ManagedDomain``` as a section. So you can write:

```
<ManagedDomain your_test_domain.de>
  MDMember www.your_test_domain.de
  MDCertificateAuthority https://acme-staging.api.letsencrypt.org/directory
</ManagedDomain>

<ManagedDomain your_real_domain.de>
  MDCertificateAuthority https://acme-v01.api.letsencrypt.org/directory
</ManagedDomain>
```
This makes ```mod_md``` use the _staging_ are from Let's Encrypt for your test domain and the real CA service (the one that makes green locks in browsers) for your real domain. This is nice for testing things, since staging is less strict in its rate limitations (before they lock you out).

This way of using MD sections for local settings is usable with most, but not all configuration directives of ```mod_md```.

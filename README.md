
Overview
--------

`acme-tinydns-apitinyfile` is an API service that supports
[letsencrypt DNS-01 challenges](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)
on a [tinydns](https://cr.yp.to/djbdns/tinydns.html) instance.
It allows clients to push letsencrypt ACME challenge records to tinydns,
and then delete them afterwards, typically via a [certbot](https://certbot.eff.org/)
authentication hook script.

`acme-tinydns-apitinyfile` is a [daemontools](https://cr.yp.to/daemontools.html)
service that uses [apitinyfile](https://github.com/gavincarr/apitinyfile) to
provide the API functionality.


Installation
------------

1. Clone the `acme-tinydns-apitinyfile` repo to your server somewhere
(using `/opt` in the example below).

```
cd /opt
git clone https://github.com/gavincarr/acme-tinydns-apitinyfile
cd acme-tinydns-apitinyfile
```

2. Review the `setup` script, and then run it as root.

```
cat setup
sudo ./setup
```

3. Copy the `env.dist` config file and customise for your environment.
You probably want to use TLS with a letsencrypt certificate, so provide
the certificate and key paths in the CERT and KEY env variables. If you
want to change the ip or port for the api endpoint, do that via the
LISTEN variable.

```
cp service/env.dist service/env
$EDITOR service/env
```

4. Add at least one username and password to the `htpasswd` file for
authentication (if you don't have `htpasswd` installed, it is usually
available via an `apache2-utils` or `httpd-tools` package).

```
htpasswd -B /etc/tinydns/root/htpasswd USERNAME
```

5. Start up the service under daemontools.

```
cd /service
ln -s /opt/acme-tinydns-apitinyfile/service acme-tinydns-apitinyfile
svstat /service/acme-tinydns-apitinyfile
```

6. Allow connections to port 3137 (or whatever you've changed it to)
on your firewall, if necessary.


7. Test from outside by adding the username/password you created to
your `~/.netrc` file, and then try:

```
echo "'_acme-challenge.test.example.com:test:60" > test.txt
curl --netrc -i -X PUT --data-binary @test.txt https://host.example.com:3137/foo
```

If everything is working you should get a successful '204' response back,
and your challenge should appear in `/etc/tinydns/root/acme/foo` on the
server.

To delete it, do:

```
curl --netrc -i -X DELETE https://host.example.com:3137/foo
```


Author
------

Copyright 2023 Gavin Carr <gavin@openfusion.net>.


Licence
--------

`acme-tinydns-apitinyfile` is available under the terms of the MIT Licence.


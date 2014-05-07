Research on WebSphere is ongoing. Currently there are no known pre-authentication vulnerabilities, however weak credentials are often observer 'in the wild'. If access to the administrative interfaces can be gained, remote code execution is possible by deploying a malicious web application (similar to Tomcat/JBoss).

## Administrative Interfaces

WebSphere is unique in that SOME of the administrative interfaces are actually used to manage multiple application servers. If credentials can be guessed for such an interface, multiple application servers may be compromised.

The web administrative console has been observed at the following locations:

```
https://<host>:9043/ibm/console
https://<host>:9044/ibm/console
http://<host>:9061/ibm/console
http://<host>:9060/ibm/console
```

There are also RPC and SOAP administrative interfaces that can be interacted with using the `wsadmin.sh` script that comes bundled with websphere. The same credentials are required for these as the web interface and there are currently no known bypasses:

```
https://<host>:8880 (SOAP)
```

## Credential Guessing Attacks

While there are no "default" credentials for WebSphere, a username of "root" is most common and passwords have been observed to be empty or easily guessable (root, admin, websphere, etc...). Bruteforce attacks may be worthwhile as there is no account lockout.
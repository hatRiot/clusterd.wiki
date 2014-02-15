## TODO
* General
    - Payload obfuscator; primarily for WARs
    - Undeployers
    - Finish and test WebSphere
    - SOCKS proxy support (waiting on requests)
* JBoss
    - JMXInvokerServlet improvements
    - Several of the deployers that run serialized Java requests (bsh, webconsole invoker)
      don't currently support authentication.  Not sure what the bug is quite yet.
* Coldfusion
    - Deployers
          + Test task scheduler against older versions
          + fckeditor deployer
          + probe.cfm deployer
    - Other exploits, i.e. anything on exploit-db
    - Improve the RDP bypass, or turn it into a generic interface for executing functions in
      the coldfusion interface.
    - Fingerprints for older versions
    - Figure out how to implement the SMB hash retrieval method
    - Implement the hash retrieval auxiliary module into the authentication process (especially for CF6)
* Weblogic
    - Fingerprints for older versions
    - Need to test deployer against other versions
    - Attempt to rewrite the deployer so we can avoid the need for Oracle libraries

## Information
* _WebLogic shows not supported, with debug message_```WebLogic libraries not found, disabling platform```

  Because of redistribution licensing with WebLogic, clusterd cannot provide the necessary libraries to deploy.  There is currently no web-only way to deploy, though that is being looked into.  The required WebLogic library, ```wlfullclient.jar``` can be found in the default installation of all WebLogic versions.
## TODO
* General
    - Payload obfuscator; primarily for WARs (target 0.3)
    - Undeployers (target 0.2)
    - Finish and test WebSphere (target unknown)
    - SOCKS proxy support (waiting on requests) (target unknown)
* JBoss
    - JMXInvokerServlet improvements
    - Several of the deployers that run serialized Java requests (bsh, webconsole invoker)
      don't currently support authentication.  Not sure what the bug is quite yet.
* Coldfusion
    - Deployers
          + Test task scheduler against older versions (target 0.2)
          + fckeditor deployer (target 0.2)
          + probe.cfm deployer (target 0.2)
    - Other exploits, i.e. anything on exploit-db (target 0.2)
    - Improve the RDP bypass, or turn it into a generic interface for executing functions in
      the coldfusion interface.
    - Fingerprints for older versions
    - Figure out how to implement the SMB hash retrieval method
    - Implement the hash retrieval auxiliary module into the authentication process (especially for CF6)
* Weblogic
    - Fingerprints for older versions
    - Need to test deployer against other versions
    - Attempt to rewrite the deployer so we can avoid the need for Oracle libraries (target 0.2)

## Information
* _WebLogic shows not supported, with debug message_```WebLogic libraries not found, disabling platform```

  Because of redistribution licensing with WebLogic, clusterd cannot provide the necessary libraries to deploy.  There is currently no web-only way to deploy, though that is being looked into.  The required WebLogic library, ```wlfullclient.jar``` can be found in the default installation of all WebLogic versions.
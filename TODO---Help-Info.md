## TODO
* General
    - Payload obfuscator; primarily for WARs (target 0.2 ; switching to java/jsp_reverse_shell_tcp)
    - Undeployers (target 0.2)
    - SOCKS proxy support (waiting on requests) (target unknown)
    - Additional platforms:
        + Axis2
        + Jenkins
        + WebSphere
* JBoss
    - Several of the deployers that run serialized Java requests (bsh, webconsole invoker)
      don't currently support authentication.  Not sure what the bug is quite yet.
* Coldfusion
    - Deployers
          + Test task scheduler against older versions (target 0.2)
          + fckeditor deployer (target 0.2)
          + probe.cfm deployer (target 0.2)
    - Other exploits, i.e. anything on exploit-db (target 0.2)
    - Improve the RDP bypass, or turn it into a generic interface for executing functions in
      the coldfusion interface (target 0.2)
    - Fingerprints for older versions (target 0.2)
    - Figure out how to implement the SMB hash retrieval method
    - Implement the hash retrieval auxiliary module into the authentication process (especially for CF6)
* Weblogic
    - Fingerprints for older versions
    - Need to test deployer against other versions

## Information
* _WebLogic shows not supported, with debug message_```WebLogic libraries not found, disabling platform```

  You're likely running an old version of clusterd.  WebLogic modules have since been revamped to perform all actions through the web console, and not via the WebLogic libraries.  Please update your version of clusterd.

* _Why won't_ ```--invoke``` _work with WebLogic?_

  WebLogic 8.1 and above does not allow us to deploy exploded WAR's; this means that we must deploy them as Applications.  In this context, we do not have access to ```application.getRealPath```, a common function used to retrieve the working directory in which contains our payload.  I have yet to find a decent way to access the local path, outside of the ```Archived Real Path Enabled``` setting.

* _Where's the ColdFusion undeployer?_

  ColdFusion does not deploy applications in the same way that most of the other platforms here do.  Instead of managing a deployed package, clusterd simply writes the payload out to the web root.  There is currently no way to remove all remnants of a deployed payload without direct shell access.
## TODO
* General
    - SOCKS proxy support (waiting on requests) (target unknown)
    - Additional platforms:
        + Jenkins
        + WebSphere (target 0.3)
        + Glassfish (target 0.3)
    - Write a fuze.cfml equivalent for JSP
    - Platform-specific wiki entries as in-depth exploitation guides
    - Update --gen-payload to accurately support Linux
* JBoss
    - Several of the deployers that run serialized Java requests (bsh, webconsole invoker)
      don't currently support authentication.  Not sure what the bug is quite yet.
* Coldfusion
    - Deployers
          + probe.cfm deployer (target 0.2.2)
    - Implement flex XXE for 7.x/8.x/9.x (target 0.3)
    - Update LFI deployer with support for 9.x/10.x
* Weblogic
    - Fingerprints for older versions
    - Need to test deployer against other versions
* Railo
    - Drop 0days
* Axis2
    - REST deployer (target 0.3)
    - Public vulnerabilities (1.4.1 LFI) (target 0.3)
    - Doesn't run JSP files, so we'll need a java web shell (target 0.3)

## Information
* _WebLogic shows not supported, with debug message_```WebLogic libraries not found, disabling platform```

  You're likely running an old version of clusterd.  WebLogic modules have since been revamped to perform all actions through the web console, and not via the WebLogic libraries.  Please update your version of clusterd.

* _Why won't_ ```--invoke``` _work with WebLogic?_

  WebLogic 8.1 and above does not allow us to deploy exploded WAR's; this means that we must deploy them as Applications.  In this context, we do not have access to ```application.getRealPath```, a common function used to retrieve the working directory in which contains our payload.  I have yet to find a decent way to access the local path, outside of the ```Archived Real Path Enabled``` setting.

* _Where's the ColdFusion undeployer?_

  ColdFusion does not deploy applications in the same way that most of the other platforms here do.  Instead of managing a deployed package, clusterd simply writes the payload out to the web root.  There is currently no way to remove all remnants of a deployed payload without direct shell access.

* _How can I change setting N?_

  clusterd stores a majority of it's settings inside of `src/core/state.py`.  If you need to change something like the temp directory location, that can be done here.  Most of these variables can be set via the CLI at runtime, though some cannot.
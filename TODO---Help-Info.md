## TODO
All todo lists are managed on Trello via a public board (https://trello.com/b/Bwcmrsyd/clusterd)

## Information
* _WebLogic shows not supported, with debug message_```WebLogic libraries not found, disabling platform```

  You're likely running an old version of clusterd.  WebLogic modules have since been revamped to perform all actions through the web console, and not via the WebLogic libraries.  Please update your version of clusterd.

* _Why won't_ ```--invoke``` _work with WebLogic?_

  WebLogic 8.1 and above does not allow us to deploy exploded WAR's; this means that we must deploy them as Applications.  In this context, we do not have access to ```application.getRealPath```, a common function used to retrieve the working directory in which contains our payload.  I have yet to find a decent way to access the local path, outside of the ```Archived Real Path Enabled``` setting.

* _Where's the ColdFusion undeployer?_

  ColdFusion does not deploy applications in the same way that most of the other platforms here do.  Instead of managing a deployed package, clusterd simply writes the payload out to the web root.  There is currently no way to remove all remnants of a deployed payload without direct shell access.

* _How can I change setting N?_

  clusterd stores a majority of it's settings inside of `src/core/state.py`.  If you need to change something like the temp directory location, that can be done here.  Most of these variables can be set via the CLI at runtime, though some cannot.
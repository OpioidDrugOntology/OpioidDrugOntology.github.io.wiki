The repositories that we will have are for a Django API, a React application, and a set of Python scripts.  Everything else is being set directly on the server (AWS).

The AWS instance is configured with a static IP (34.195.90.169).  We need an “A Record” from the domain [opioiddrugontology.org](http://opioiddrugontology.org/) to 34.195.90.169 and a “Cname Record” from www to our new A Record.
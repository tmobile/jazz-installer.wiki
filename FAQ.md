##### Q: What configuration is recommended for Scenario 3?
We test with and recommend an `t2.small` CentOS7 AMI. We are working on supporting other AMI types and smaller instances.

##### Q:  What types of services can I create using Jazz?
You can create:
1. RESTful API's
2. AWS Lambda functions (schedule based too!)
3. Web applications 

##### Q: How do I enable _code quality_ and _vulnerability scanning_ in Jazz?
For release v1.7 and higher you can benefit from automatic code quality and vulnerability scanning. You can enable this in multiple ways:
 
1. Easiest is to enable this during install. Pass the flag `-c true`. The updated command to install from `master` would look like:  

`curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/master/centos7-provision.sh | sh -s -- -ib master && cd jazz-installer && sh Installer.sh -b master -c true`

2. Post-Install: To enable code quality post install, navigate to SLF/jazz-build-module and update the config file's values under the node $.CODE_QUALITY.   

Note: As per the https://github.com/tmobile/jazz-installer/wiki#limitations , you have to disable the vulnerability scan
from Jazz version > v1.12 since it has disk space limit of 10GB.

##### Q:  How can I invite users to register with my Jazz Instance?
Share your Jazz home URL along with the registration code (default is Jazz)

##### Q:  Can I put my Installer box to sleep when not using Jazz?
Yes. Just remember that if you delete the Git repo you installed Jazz from it will nuke you Terraform statefile, and you will not be able to destroy the stack. Because we are (mis)using Terraform backup your `.tfstate` is not sufficient. That will be fixed, but in the meantime we strongly recommend you retain the entire Git folder you ran the installer from. 

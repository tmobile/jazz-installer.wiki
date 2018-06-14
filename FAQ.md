##### Q: What configuration is recommended for Scenario 3?
###### A: We test with and recommend a `xlarge` CentOS7 AMI. We are working on supporting other AMI types and smaller instances.

##### Q:  What types of services can I create using Jazz?

##### Q:  How can I invite users to register with my Jazz Instance?

##### Q:  Can I put my Installer box to sleep when not using Jazz?
###### A: Yes. Just remember that if you delete the Git repo you installed Jazz from it will nuke you Terraform statefile, and you will not be able to destroy the stack. Because we are (mis)using Terraform backup your `.tfstate` is not sufficient. That will be fixed, but in the meantime we strongly recommend you retain the entire Git folder you ran the installer from. 

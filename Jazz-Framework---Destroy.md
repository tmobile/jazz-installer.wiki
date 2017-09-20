# Jazz Framework - Destroy

## Overview

Jazz Framework destroy will delete all the Jazz Stack from the AWS Account. Please do not destroy your Jazz Installer EC2 Instances until you destroy the stack. You could stop the Installer Instance for later use as required.

## Destroy Stack

Jazz Installer scripts also includes the destroy Jazz Framework scripts.

We are constantly updating the Jazz Framework: the destroy command will be either of the below locations

a) Please execute ./destroy.sh & in the directory (/home/ec2-user/jazz-installer). This will cleanup the entire Stack. The deletion/destroy logs are outputted into stack_deletion.out file.

b) Please execute ./destroy.sh & in the directory (/home/ec2-user/jazz-installer/installscripts/terraform-unix-demo-jazz/scripts) or directory (/home/ec2-user/jazz-installer/installscripts/terraform-unix-networkstack/scripts). This will cleanup the entire Stack. The deletion/destroy logs are outputted into stack_deletion.out file.


## Manual Clean-up

Some Cloud formations will be left over to be deleted manually. In your AWS Account, please search for Cloud Formations starting with the Stack name 



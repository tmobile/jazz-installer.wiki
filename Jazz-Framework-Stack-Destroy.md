# Jazz Framework - Destroy

## Overview

Jazz Framework destroy will delete all the Jazz Stack from the AWS Account. Please do not destroy your Jazz Installer EC2 Instances until you destroy the stack. You could stop the Installer Instance for later use as required.

## Destroy Stack

Jazz Installer scripts also includes the destroy Jazz Framework scripts. Just before you decide to delete/destroy the Jazz Framework stack, it is advised to login into the Jazz-Web-UI and delete all stacks that were created using the Framework.

Note: We are constantly updating the Jazz Framework: the destroy command will be in either of the below locations

a) Please execute ./destroy.sh in the directory (/home/ec2-user/jazz-installer). This will cleanup the entire Stack. The deletion/destroy logs are outputted into stack_deletion.out file.

      tail -f stack_deletion.out | grep 'Destroy Completed!'

b) Please execute ./destroy.sh in the directory

   Directory (/home/ec2-user/jazz-installer/installscripts/terraform-unix-demo-jazz/scripts) - If full stack creation options have been selected during Installation  

  or Directory (/home/ec2-user/jazz-installer/installscripts/terraform-unix-networkstack/scripts) - for stack creation with existing network. 

This will cleanup the entire Stack. The deletion/destroy logs are outputted into nohup.out file.

      tail -f nohup.out

## Manual Clean-up

Post Jazz framework destroy, there might be some Cloud formation stacks that are not yet destroyed, these stacks would need to be deleted manually. In your AWS Account, please search for Cloud Formations starting with the Stack name (that is given during the installation). Select and delete each one of the cloud formations starting with stack name which looks like {Jazz-Stack-Name}-{servicename}-dev/stg/prod.


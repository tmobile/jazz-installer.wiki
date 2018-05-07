## Overview

The Jazz destroy script will execute `terraform destroy` and delete all the AWS resources that got created during the installation process. Please **DO NOT** destroy your Jazz installer instance (EC2) until you cleanup Jazz's components, or the Terraform state file that Terraform uses to keep track of what should be deleted will be destroyed. However, you may stop the installer instance for later use as required.

## Cleanup scripts

Just before you decide to destroy Jazz, you may login into the Jazz's management console and delete all services that were created using the framework.

Note: We are constantly updating the Jazz Framework - the cleanup script will be in either of the below locations in the installer directory:
* `jazz-installer`
* `jazz-installer/installscripts/wizard`

Please execute `./destroy.sh &` in the directory. This will cleanup the entire stack and the logs are sent into stack_deletion.out file.

      tail -f stack_deletion.out | grep 'Destroy Completed!'

## Manual cleanup (for the services that you would have created)

Post cleanup, there might be few cloud formation stacks (one per service) that will not be cleaned up (these are not cleaned up purposefully). They need to be deleted manually. If you want to delete them all, please search for cloud formation stacks starting with the stack name (that is given during the installation). Select and delete each one of the cloud formation stacks starting with stack name which looks like _{jazz_stack_name}-{service}-dev/stg/prod_.


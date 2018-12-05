The installer is made up of 3 main layers, which are invoked in sequence:

## Python wizard
This is what is invoked by the user by running Installer.sh (old installer) and Installer.py (new installer). this should consist entirely of Python3 code and no shell scripts, but currently consists of a mixture of Python2 and shell scripts.

This layer is where all user input is collected. Collected info is placed into `[installscripts/jazz-terraform-unix-noinstances/terraform.tfvars](installscripts/jazz-terraform-unix-noinstances/terraform.tfvars)` 

## Terraform

## Provisioning scripts
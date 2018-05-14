## Launch CentOS7 EC2 Instance
1. Open the [EC2 console](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceState) in your browser.

2. Click on the Launch Instance button

3. Select a CentOS (7.x+) AMI

4. Select a "t2.micro" instance type (If you are targeting [Scenario 2 or 3](https://github.com/tmobile/jazz-installer/wiki#scenarios), we recommend a `t2.large` instance, as the Java-vased Jenkins and Gitlab containers eat large amounts of memory)

5. Click on the "Review and Launch" button
* If you are targeting [Scenario 3](https://github.com/tmobile/jazz-installer/wiki#scenarios) make sure you open the following ports for the installer to work:
 [[https://github.com/tmobile/jazz/blob/master/wiki/images/security%20group%20for%20scenario%203.png|Scenario 3 Ports]]
* If you are targeting [Scenario 2 or 3](https://github.com/tmobile/jazz-installer/wiki#scenarios) and plan to start/stop instance, assign an Elastic IP so that the stack continues to function when you stop and restart your instance.

6. Click on the "Launch" button

7. Select the appropriate “Existing RSA Key" so that you can later connect via SSH. **IF YOU DO NOT DO THIS YOU CANNOT CONNECT TO THE MACHINE**

8. Click on “Launch Instances”. It will take some time to launch the instance.

Once the instance is up and running, provide a name to the Instance.

Now you can login into the installer box `(ssh -i {your pem key} centos@{Installer IP Address})`. Do so, and continue with the below steps to install necessary prerequisites.

## Install prerequisites

A helper script has been provided to install required tooling on the CentOS7 installer box and clone the [`jazz-installer`](https://github.com/tmobile/jazz-installer) repo to the current directory.

1. Run `curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/master/centos7-provision.sh | sh`

This will clone the `master` branch of [`jazz-installer`](https://github.com/tmobile/jazz-installer) by default. If you wish to clone a specific branch of the [`jazz-installer`](https://github.com/tmobile/jazz-installer) repo with this script, provide the `-ib` (installer branch) flag as shown here:
* `curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/master/centos7-provision.sh | sh -s -- -ib v1.4.6`

Note: If this script fails, run the script again with the verbose flag set as shown below, and raise a bug with the output.
* `curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/master/centos7-provision.sh | sh -s -- v 1`

Once provisioning has completed, [continue with the installation](https://github.com/tmobile/jazz-installer/wiki/#install).

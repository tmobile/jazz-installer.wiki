1. Open EC2 console in your browser
https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceState

2. Click on launch Instance button

3. Select CentOS (7.x+) AMI

4. Select Instance type "t2.micro" (If your scenario requires containers, please choose t2.medium/large)

5. Click on "Review and Launch" button 
* If you are targeting [Scenario 3](https://github.com/tmobile/jazz-installer/wiki#scenarios) make sure you open the following ports for the installer to work: 
 [[https://github.com/tmobile/jazz/blob/master/wiki/images/security%20group%20for%20scenario%203.png|Scenario 3 Ports]]
* If you are targeting [Scenario 2 or 3](https://github.com/tmobile/jazz-installer/wiki#scenarios) and plan to start/stop instance, assign an Elastic IP so that the stack continues to function when you stop and restart your instance.

6. Click on "Launch" Button

7. Select the appropriate “Existing RSA Key" to later connect via Putty/SSH.

8. Click on “Launch Instances”. This will take some time to launch the instance.

Once the instance is up and running, provide a name to the Instance.

Now you can login into the installer box `(ssh -i {your pem key} centos@{Installer IP Address})` and follow the installation instructions.

Click [here](https://github.com/tmobile/jazz-installer/wiki/#prerequisites) for instructions to resume installation. 
1. Open EC2 console in your browser
https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceState

2. Click on launch Instance button

3. Select CentOS (7.x+) AMI

4. Select Instance type "t2.micro" (If your scenario requires containers, please choose t2.medium/large)

6. Click on "Review and Launch" button 

7. Click on "Launch" Button

8. Select the appropriate “Existing RSA Key" to later connect via Putty/SSH.

9. Click on “Launch Instances”. This will take some time to launch the instance.

Once the instance is up and running, provide a name to the Instance.

Now you can login into the installer box `(ssh -i {your pem key} centos@{Installer IP Address})` and follow the installation instructions.

Click [here](https://github.com/tmobile/jazz-installer/#prerequisites) for instructions to resume installation. 
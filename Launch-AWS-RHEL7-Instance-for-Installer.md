

1. Open EC2 in your browser
https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceState

2. Click on launch Instance button

3. Select RHEL7 instances

4. Select Instance type "t2.medium"

6. Click on "Review and Launch" button 

7. Click on "Edit on security group" link and add Link for Custom tcp and port 8080

8. Click on "Launch" Button

9. Select the appropriate “Existing RSA Key" to later connect via Putty.

10. Click on “Launch Instances”.
    This will take some time to launch the instance.

Once the instance is up and running, provide a proper name to the Instance.

Connect via putty - for which Identify the IP Address of the Instance   
1) IP Address 
2) also provide the SSH --> Auth --> Private key path and filename

Once you login into the RHEL7 installer box, follow the installation instructions.

Return back to Installer documentation. [BACK](https://github.com/tmobile/jazz-installer/wiki#prerequisites)
1. Open EC2 console in your browser
https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:sort=instanceState

2. Click on launch Instance button

3. Select RHEL7 instances

4. Select Instance type "t2.micro"

6. Click on "Review and Launch" button 

7. Click on "Launch" Button

8. Select the appropriate “Existing RSA Key" to later connect via Putty/SSH.

9. Click on “Launch Instances”. This will take some time to launch the instance.

Once the instance is up and running, provide a proper name to the Instance.

Connect via putty - for which Identify the IP Address of the Instance   
1) IP Address 
2) also provide the SSH --> Auth --> Private key path and filename

Once you login into the RHEL7 installer box, follow the installation instructions.

Click [here](https://github.com/tmobile/jazz-installer/#prerequisites) for instructions to resume installation. 
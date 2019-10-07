# Overview
This page describes the steps required for installing the [Jazz framework](https://github.com/tmobile/jazz), using the [Jazz Installer](https://github.com/tmobile/jazz-installer). For more details on the Jazz Serverless Development Framework, please refer [here](https://github.com/tmobile/jazz/wiki).

* [Prerequisites](#prerequisites)
* [Supported Scenarios](#scenarios)
* [Install](#install)
* [Limitations](#limitations)

# Prerequisites
* **Installer box**: Installer box that brings up the Jazz stack.

   * You can use a CentOS (7.x) or Ubuntu18 instance as your installer box. To create a new CentOS/Ubuntu instance please refer [here](Installer-Box-Setup).
   * You can use local machines with CentOS (7.x) or Ubuntu18

* **AWS account**: Installation will deploy the platform components as well as create user services in AWS.

Ensure you have the IAM keys with sufficient permissions to create the following AWS resources in us-east-1/us-west-2:

    AWS::ApiGateway
    AWS::CloudFormation
    AWS::CloudFront
    AWS::Cognito
    AWS::DynamoDB    
    AWS::ECR
    AWS::Elasticsearch
    AWS::IAM::Policy
    AWS::Kinesis
    AWS::Lambda
    AWS::S3::Bucket

Note that not all AWS regions support all of these AWS resources yet, and if you pick a region that lacks support for one or more of these resource types, the installer will fail. Refer to [the AWS offical region table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) for an up-to-date listing. The installer has been tested in the following regions:
* us-east-1
* us-west-2

A list of the resources the Terraform installer will create [can be found here](Resources), though running `terraform plan` will provide a more detailed and accurate listing.

# Scenarios
* **Scenario 1**: Building stack in AWS using existing Jenkins and BitBucket instances. (Requires additional prep, see [Additional Prerequisites for Existing Instances](https://github.com/tmobile/jazz-installer/wiki/Additional-Prerequsites-For-Existing-Instances)) 
* **Scenario 2**: Building stack in AWS using an existing BitBucket instance and a Jenkins container. (Requires additional prep, see [Additional Prerequisites for Existing Instances](https://github.com/tmobile/jazz-installer/wiki/Additional-Prerequsites-For-Existing-Instances)) 
* **Scenario 3**: Building stack in AWS using a Gitlab and Jenkins container. (Recommended starting point)

# Install

* Ensure that you have a standard install of Python 3.6 or greater, with `pip` and `setuptools`

**NOTE:** If you want to use the SCM(Gitlab) and CI system(Jenkins) instances the installer sets up for you, then no additional steps are required. If you wish to "bring your own" SCM and CI instances, please verify you have completed all the [Additional Prerequisites for Existing Instances](https://github.com/tmobile/jazz-installer/wiki/Additional-Prerequsites-For-Existing-Instances) steps _first_. 

1. If have not already SSH'ed into to the installer box that you set up [here](Installer-Box-Setup), do so.
    (a). (Optional) Export your AWSCLI credentials as environment variables if you have not already done so. If the credentials are not detected in the environment you will be asked for them later:
    ```
    export AWS_ACCESS_KEY_ID=<YOUR_ACCESS_KEY>
    export AWS_SECRET_ACCESS_KEY=<YOUR_SECRET_KEY>
    ```


2. Run the below commands to start the installation. This will set up a Python3 virtual env and install the required packages. 
    ```
    git clone https://github.com/tmobile/jazz-installer.git
    cd jazz-installer
    python3 -m virtualenv env && source env/bin/activate
    pip install -r requirements.txt
    python Installer.py install --stackprefix myteststack --adminemail test@tst.com --region us-east-1 scenario3
    ```

    * **NOTE:** If you are looking to enable optional features like _code quality_, use the command listed [here](https://github.com/tmobile/jazz-installer/wiki/FAQ#q-how-do-i-enable-code-quality-and-vulnerability-scanning-in-jazz).

    * **NOTE:** If you want to install a specific version of Jazz, or the latest `develop` version, simply:
        1. Clone the correct installer branch (e.g. for version 1.7): `git clone --branch 1.7 https://github.com/tmobile/jazz-installer.git`
        2. Instruct the installer script to use the matching branch when installing the Jazz core: `python Installer.py install --branch 1.7 <other_args> scenario3`


3. You will then be prompted to input any required installer values. Note that all installer values can also be supplied as command line flags, to see the list of flags/options use the help flag for the option you need more information about, e.g. `python Installer.py install --help` or `python Installer.py install scenario3 --help`
        * At a minimum, you will be asked to provide a prefix for your stack, as well as an admin email address that will be used to manage Jazz
        * **DO NOT** run the installer on top of an existing installation without first destroying the existing installation (`python Installer.py uninstall`).


4. Once the installation is complete, you should see a log similar to this:
    ```
    Please use the following values for checking out Jazz
     ________________________________________________
    {
         "Jenkins ELB" : "{Jenkins Host Name}",
         "Jenkins Username" : "{Jenkins User Name}",
         "Jenkins Password" : "{Jenkins Password}",
         "Jazz Home" : "{Jazz Home Page}",
         "Jazz Admin Username" : "{Jazz Admin Email Address you provided}",
         "Jazz Admin Password" : "{Jazz Admin Password that was autogenerated for you}",
         ...
    }
    ```
    You can also run `cat stack_details.json` inside the `jazz-installer` directory to see the above information for using your Jazz install at any time.
 

5. Follow the post-install steps covered [here](https://github.com/tmobile/jazz-installer/wiki/Post-Install) before starting to use Jazz.

# Limitations
* Current version runs only on AWS Stack.
* From Jazz version > [**v1.12**](https://github.com/tmobile/jazz-installer/releases/tag/v1.12), installer deploys docker containers (related to internal Jazz components) to ECS Fargate service. Currently, you may run into disk space errors because of underlying issue with ECS Fargate (Has a disk space limit of 10GB as described [here](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-storage.html). AWS is working on related features according to their [roadmap](https://github.com/aws/containers-roadmap/projects/1). We'll implement changes that can potentially resolve these issues as soon as related features are available in AWS Fargate.

* Note: To resolve disk space issue in Jenkins, Go to Jenkins script console (JenkinsURL/script) and run the below code snippet
  ```
  def sout = new StringBuilder(), serr = new StringBuilder()
  def proc = 'rm -rf /var/jenkins_home/workspace/jazz_ui/jazz_ui '.execute()
  def list = ["build_modules","jazz_admin","jazz_assets","jazz_codeq","jazz_create-serverless-service","jazz_delete- serverless-service","jazz_deployments","jazz_email","jazz_environments","jazz_events","jazz_is-service-available","jazz_is-slack-channel-available","jazz_login","jazz_logout","jazz_logs","jazz_metrics","jazz_scm-webhook","jazz_services","jazz_slack-channel","jazz_test-lambda","jazz_usermanagement"]
  for (item in list) {
     proc = "rm -rf /var/jenkins_home/workspace/build-pack-api/$item".execute()
  }
  proc.consumeProcessOutput(sout, serr)
  proc.waitForOrKill(1000)
  if (serr) {
	println "error > $serr"
  } else {
    println "done > $sout"
  }
  ```
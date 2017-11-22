# Jazz Supported Installations

Jazz installer can be used to setup the Framework using the below approach:

* Installation with existing Jenkins and Bitbucket servers - Uses existing Jenkins and Bitbucket Servers (as provided) to build the stack.

## AWS Resources 

AWS Resources used by the Jazz Framework are as follows:

    AWS AMIs
    AWS::ApiGateway
    AWS::CloudFront
    AWS::Cognito
    AWS::DynamoDB
    AWS::IAM::Policy
    AWS::EC2::Instance
    AWS::ElasticLoadBalancing::LoadBalancer
    AWS::Lambda
    AWS::S3::Bucket
    AWS::Elasticsearch::Domain
    AWS::SES   
    

## Installation with Existing Jenkins and Bitbucket servers 

Building stack using existing jenkins/BitBucket instances and provide existing bitbucket/jenkins information to create the rest of the stack.

Note: 

* Please create a new or provide a Jenkins user and a Bitbucket user.
* Please make sure that you provide a jenkins user with 'admin' permission and the bitbucket user with 'create project' permisions.
* Login to the installer box; create jenkinskey.pem and bitbucketkey.pem with private keys of Jenkins and Bitbucket in /home/ec2-user

In case if you have had to run ./run.py manually, please ensure you have entered first the below prompt:

     Please provide the tag Name to Prefix your Stack(Eg:- jazz10 ): jazz700

Then follow the prompts:

	 Please provide Jenkins URL (Please ignore http and port number from URL):jazzTest-jenkinselb.us-east-1.elb.amazonaws.com
	 Please provide username for Jenkins: jenkinsusername
	 Please provide password for Jenkins: jenkinspassword
	 Please provide Jenkins Server PublicIp: XX.XXX.XXX.XXX
	 Please provide Jenkins SSH login name: ec2-user
	 Please provide Jenkins Server Security Group Name: sg-xxxxxx
	 Please provide Jenkins Server Subnet: subnet-xxxxx
	 Please provide Bitbucket URL (Please ignore http and port number from URL):: jazzTest-bitbucketelb.us-east-1.elb.amazonaws.com
	 Please provide username for Bitbucket:
	 Please provide password for Bitbucket:
	 Please provide bitbucket Server PublicIp: XX.XXX.XXX.XXX
	 Please provide bitbucket SSH login name: ec2-user
	 Please make sure that you have the ssh login user names of jenkins and bitbucket servers.
	 Please create jenkinskey.pem and bitbucketkey.pem with private keys of Jenkins and Bitbucket in /home/ec2-user
	 Press the <ENTER> key to continue...
	 Please provide valid email ID to login to Jazz Application: username@validemail.com

 No further steps are needed and the Installer Wizard will trigger the Installation of the Framework.

 Go to Installation Final Step-4.     


# Installation - status
  
  Note: Installation logs will be collected in stack_creation.out file. This file can be found in  ~/jazz-installer/.

     A. The installer will take around 20-30mins (for a AWS RHEL T2.micro instance) to complete.
     
       a. To ensure Installation completion, please execute the below statement

              tail -f stack_creation.out | grep 'Installation Completed!!!'

       b. On Installation completion - you should be able to see the below text as response to above command:
  
              Installation Completed!!!

       c. Then run below statement: to get the Jazz Stack details (Jenkins, Bitbucket, Jazz Web Application URLs)

            cat settings.txt in below directory:

             /home/ec2-user/jazz-installer/installscripts/terraform-unix-noinstances-jazz
       
     B. If the installation does not complete in 40 mins or so, please review the nohop.out for any error messages.


# Stack Creation Flow
Terraform will create the stack with the following AWS resources,

    AWS::Cognito
    Cognito_user_pool
    AWS::EC2::SecurityGroup
    Aws_security_group.bitbucketelb
    Aws_security_group.jenkins
    Aws_security_group.bitbucket
    Aws_security_group.jenkinselb
    AWS::S3::Bucket
    Aws_s3_bucket.cloudfrontlogs
    AWS::DynamoDB
    Aws_dynamodb_table.dynamodb-table-stg
    Aws_dynamodb_table.dynamodb-table-dev
    Aws_dynamodb_table.dynamodb-table-prod
    AWS::ApiGateway
    Aws_api_gateway_rest_api.jazz-dev
    Aws_api_gateway_rest_api.jazz-prod
    Aws_api_gateway_rest_api.jazz-stag
    AWS::Lambda
    Aws_iam_role.lambda_role
    AWS::S3::Bucket
    Aws_s3_bucket.oab-apis-deployment-dev
    Aws_s3_bucket.oab-apis-deployment-stg
    Aws_s3_bucket.oab-apis-deployment-prod
    Aws_s3_bucket.jazz-web
    AWS::CloudFront
    Aws_cloudfront_origin_access_identity.origin_access_identity
    Aws_cloudfront_distribution.jazz
    AWS::IAM::Policy
    Aws_iam_role_policy_attachment.apigatewayinvokefullAccess
    Aws_iam_role_policy_attachment.lambdafullaccess
    Aws_iam_role_policy_attachment.cloudwatchlogaccess
    AWS::ElasticLoadBalancing::LoadBalancer
    Aws_elb.bitbucketelb
    Aws_elb.jenkinselb
    AWS::Elasticsearch::Domain
    Aws_elasticsearch_domain
    Aws_elasticsearch_domain_policy.elasticsearchdomain_policy
    AWS::EC2::Instance
    Aws_instance.bitbucketserver
    Aws_instance.jenkinsserver
    AWS::ElasticLoadBalancing::LoadBalancer
    Aws_elb_attachment.jenkins
    Aws_elb_attachment.bitbucket
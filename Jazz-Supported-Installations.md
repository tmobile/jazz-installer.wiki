# Jazz Supported Installations

Jazz installer can be used to setup the Framework using the below approach:

* [Installation with existing Jenkins and Bitbucket servers](#installation-with-existing-jenkins-and-bitbucket-servers) - Uses existing Jenkins and Bitbucket Servers (as provided) to build the stack.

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
    

## Installation with Existing Jenkins and Bitbucket servers 

Building stack using existing jenkins/BitBucket instances and Provide existing bitbucket/jenkins information to create the rest of the stack.

Note: 

* Please create the following adminid/password on Jenkins Server before you proceed: jenkinsadmin/jenkinsadmin
* Please create the following adminid/password on Bitbucket Server before you proceed: jenkins1/jenkinsadmin
* For your convenience we have provided scripts to create Jenkins/Bitbucket servers if required.
Please follow the section,
        [Create Jenkins/Bitbucket servers](#create-jenkinsbitbucket-servers)

In case if you have had to to run ./run.py manually please ensure you have entered first the below two prompts

     Please provide the tag Name to Prefix your Stack(Eg:- jazz10 ): jazz700
     Do you need full stack including network(Y/N): n

Follow the prompts:

     Do you have existing Jenkins and Bitbucket Server(Y/N): y
     Please create the following adminid/password on Jenkins Server before you proceed: jenkinsadmin/jenkinsadmin
     Please create the following adminid/password on Bitbucket Server before you proceed: jenkins1/jenkinsadmin
     Press the <ENTER> key to continue...
     Please provide Jenkins Server ELB URL: jazz121-jenkinselb-249111302.us-east-1.elb.amazonaws.com
     Please provide Jenkins Server PublicIp: 54.88.1.198
     Please provide Bitbuckket  Server ELB URL: jazz121-bitbucketelb-1289508647.us-east-1.elb.amazonaws.com
     Please provide bitbucket Server PublicIp: 54.90.228.149

 No further steps are needed and the Installer Wizard will trigger the Installation of the Framework.

 Go to Installation Final Step-4.     


## Create Jenkins/Bitbucket servers

      cd ./jazz-installer/installscripts/terraform-unix-existinginstances-jazz/
    
* Change the text **"replace here"** with proper values in envprefix.tf

      variable "envPrefix" { type = "string" default = "replace here" }
      variable "tagsOwner" { type = "string" default = "replace here" }
      
* Change the VPC, Subnet and CIDR with proper values in variables.tf

      variable "vpc" {
      type = "string"
      default = "**vpc-e1b9b784**"   // us-east-1
      }
      variable "subnet" {
      type = "string"
      default = "**subnet-c5caafee**"         // us-east-1
      }
      variable "cidrblocks" {
      type = "string"
      default = "**172.31.0.0/16**"
      }
      
* Execute the following in ./jazz-installer/installscripts/terraform-unix-existinginstances-jazz/       
      
      nohup ./scripts/create.sh &
     
* Once the script is complete, please pick the values from **./jazz-installer/installscripts/terraform-unix-existinginstances-jazz/settings.txt**

# Installation - status
  
  Note: Installation logs will be collected in stack_creation.out file. This file can be found in  ~/jazz-installer/.

     A. The installer will take around 20-30mins (for a AWS RHEL T2.micro instance) to complete.
     
       a. To ensure Installation completion, please execute the below statement

              tail -f stack_creation.out | grep 'Installation Completed!!!'

       b. On Installation completion - you should be able to see the below text as response to above command:
  
              Installation Completed!!!

       c. Then run below statement: to get the Jazz Stack details (Jenkins, Bitbucket, Jazz Web Application URLs)

            cat settings.txt in below directory based on the scenario you chose.

                i.   [Full Stack Installation] - /home/ec2-user/jazz-installer/installscripts/terraform-unix-demo-jazz/
                ii.  [Installation with existing network] - /home/ec2-user/jazz-installer/installscripts/terraform-unix-demo-jazz/
                iii. [Installation with existing Jenkins and Bitbucket servers] - /home/ec2-user/jazz-installer/installscripts/terraform-unix-noinstances-jazz
       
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

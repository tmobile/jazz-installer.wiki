# Jazz Installation scenarios

Jazz installer can be used to setup the Framework using below 3 approaches

a) [Full Stack Installation](#scenario-1---building-full-stack-network-instances-and-the-rest-of-the-stack)- Building full stack (Network, Instances and the rest of the stack).

b) [Scenario 2](#scenario-2---building-stack-in-an-existing-network-provide-network-information-to-create-instances-and-the-rest-of-the-stack) - Building stack in an existing Network (provide Network information to create instances and the rest of the stack).

c) [Scenario 3](#scenario-3---building-stack-using-existing-jenkinsbitbucket-instancesprovide-existing-bitbucketjenkins-information-to-create-the-rest-of-the-stack) - Building stack using existing jenkins/BitBucket instances(provide existing bitbucket/jenkins information to create the rest of the stack).

## Full Stack Installation - (Network, Instances and the rest of the stack).
   Follow the prompts to Install the Framework: 
 
     Do you need full stack including network(Y/N): Y
     
   If Y is the option then - [scenario 1](https://github.com/tmobile/jazz-installer/wiki/Jazz-Installation-scenarios#scenario-1---building-full-stack-network-instances-and-the-rest-of-the-stack) Installion flow is executed.

   **The installer would take some time to install the the framework and once completed settings.txt would contain the Framework's related URLs (Jenkins, BitBucket, Jazz Web Application).**


 Note: 
 * If the CIDR already exists, the script will exit with the following message and indicates further installer steps are to be followed
 
     **cidrcheck command =  aws ec2 describe-subnets --filters Name=cidrBlock,Values=10.0.0.0/16 --output=text > ./cidrexists
     default CIDR 10.0.0.0/16 already exists. Please try creating the stack again by providing own subnet**

   **Then run the below command to proceed with installation. Which is that the installer will follow the Option 2 flow:**
     ./run.py
   
     
## Installation with the Network - provide Network information to create instances and the rest of the stack.

 Existing network Stack installation or Installer CIDR Already exists

 Building stack in an existing Network (provide Network information to create instances and the rest of the stack).
 
     
 If N is the option then - [scenario 2](https://github.com/tmobile/jazz-installer/wiki/Jazz-Installation-scenarios#scenario-2---building-stack-in-an-existing-network-provide-network-information-to-create-instances-and-the-rest-of-the-stack) Installion flow is executed.

You might have already entered the below prompt options;

     Please provide the tag Name to Prefix your Stack(Eg:- jazz10 ): jazz123
     Do you need full stack including network(Y/N): n

Then follow the prompts:

     Do you have existing Jenkins and Bitbucket Server(Y/N): n
     We will create Jenkins and Bitbucket Servers using the Network Stack you provided
     Please have vpc,subnet and cidr blocks handy
     Please provide VPC id: vpc-e1b9b784
     Please provide subnet id: subnet-c5caafee
     Please provide CIDR BLOCK: 172.31.0.0/16
     
## Installation with Existing Jenkins and Bitbucket servers 

Building stack using existing jenkins/BitBucket instances and Provide existing bitbucket/jenkins information to create the rest of the stack. Read more about [Scenario-3](https://github.com/tmobile/jazz-installer/wiki/Jazz-Installation-scenarios#scenario-3---building-stack-using-existing-jenkinsbitbucket-instancesprovide-existing-bitbucketjenkins-information-to-create-the-rest-of-the-stack)

Note: 

* Please create the following adminid/password on Jenkins Server before you proceed: jenkinsadmin/jenkinsadmin
* Please create the following adminid/password on Bitbucket Server before you proceed: jenkins1/jenkinsadmin
* For your convenience we have provided scripts to create Jenkins/Bitbucket servers to test the scenario using existing network.
Please follow the section,
        [Create Jenkins/Bitbucket servers for Scenario 3](https://github.com/tmobile/jazz-installer/wiki/Jazz-Installation-scenarios#create-jenkinsbitbucket-servers-for-scenario-3)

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


## Create Jenkins/Bitbucket servers for Scenario 3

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

# Overview
This page describes the steps required for installing Jazz framework. For more details on Jazz Serverless Development Framework, please refer [here](https://github.com/tmobile/jazz/wiki).

* [Prerequisites](#prerequisites) 
* [Resources created](#resources)
* [Supported Scenarios](#scenarios)
* [Install](#install)
* [Limitations](#limitations)

# Prerequisites
* **Installer box**: Installer box that brings up the Jazz stack.   

   * You can use a CentOS (7.x) instance as your installer box. To create a new CentOS instance please refer [here](https://github.com/tmobile/jazz-installer/wiki/Jazz-Installer).

* **Jenkins**: Installation will require a Jenkins instance for CI/CD.
   * You can use your existing instance where you will need to provide a jenkins user with 'admin' permission.
   * Post release v1.3, you can choose to run Jenkins in a container as part of the installation. 

* **Git SCM**: As part of the installation, you can choose Bitbucket or Gitlab as your SCM for platform and user repositories.

   *Bitbucket*: Installation will require a bitbucket user with 'Admin' permission to an existing Bitbucket instance.
         
        * Ensure the following addons are installed on the bitbucket server:

             * Atlassian Universal Plugin Manager Plugin
             * bitbucket-webhooks
             * Bob Swift Atlassian Add-ons - Bitbucket CLI Connector
             * Bitbucket Web Post Hooks Plugin

   *Gitlab*: Installation will run Gitlab CE in a container

* **AWS account**: Installation will deploy the platform components as well as create user services in AWS. 

Ensure you have the IAM keys with sufficient permissions to create the following AWS resources in us-east-1/us-west-2:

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

Note that not all AWS regions support all of these AWS resources yet, and if you pick a region that lacks support for one or more of these resource types the installer will fail. Refer to [the AWS offical region table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) for an up-to-date listing. The installer has been tested in the following regions:
* us-east-1
* us-west-2


# Resources
Terraform will create the stack with the following AWS resources:

   * AWS::Cognito
       * Cognito_user_pool
   * AWS::EC2::SecurityGroup
       * Aws_security_group.bitbucketelb
       * Aws_security_group.jenkins
       * Aws_security_group.bitbucket
       * Aws_security_group.jenkinselb
   * AWS::S3::Bucket
       * Aws_s3_bucket.cloudfrontlogs
   * AWS::DynamoDB
       * Aws_dynamodb_table.dynamodb-table-stg
       * Aws_dynamodb_table.dynamodb-table-dev
       * Aws_dynamodb_table.dynamodb-table-prod
   * AWS::ApiGateway
       * Aws_api_gateway_rest_api.jazz-dev
       * Aws_api_gateway_rest_api.jazz-prod
       * Aws_api_gateway_rest_api.jazz-stag
   * AWS::Lambda
       * Aws_iam_role.lambda_role
   * AWS::S3::Bucket
       * Aws_s3_bucket.oab-apis-deployment-dev
       * Aws_s3_bucket.oab-apis-deployment-stg
       * Aws_s3_bucket.oab-apis-deployment-prod
       * Aws_s3_bucket.jazz-web
   * AWS::CloudFront
       * Aws_cloudfront_origin_access_identity.origin_access_identity
       * Aws_cloudfront_distribution.jazz
   * AWS::IAM::Policy
       * Aws_iam_role_policy_attachment.apigatewayinvokefullAccess
       * Aws_iam_role_policy_attachment.lambdafullaccess
       * Aws_iam_role_policy_attachment.cloudwatchlogaccess
   * AWS::ElasticLoadBalancing::LoadBalancer
       * Aws_elb.bitbucketelb
       * Aws_elb.jenkinselb
   * AWS::Elasticsearch::Domain
       * Aws_elasticsearch_domain
       * Aws_elasticsearch_domain_policy.elasticsearchdomain_policy
   * AWS::EC2::Instance
       * Aws_instance.bitbucketserver
       * Aws_instance.jenkinsserver
   * AWS::ElasticLoadBalancing::LoadBalancer
       * Aws_elb_attachment.jenkins
       * Aws_elb_attachment.bitbucket

# Scenarios
* Building stack in AWS using existing Jenkins and BitBucket instances.
* Building stack in AWS using an existing BitBucket instance and a Jenkins container.
* Building stack in AWS using a Gitlab and Jenkins container.

# Install 
Before proceeding with the installation, make sure [prerequisites](#prerequisites) are met. 

1. SSH to the installer box that you setup [here](#prerequisites).
2. Run the below command to run the installation wizard.

a) Install **latest**: This can be unstable with pre-release bits in them. 

```
curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/master/installscripts/Installer.sh -o Installer.sh && chmod +x Installer.sh && ./Installer.sh -b master -v 1
 ```

b) Install **specific release**: Choose a release tag from [here](https://github.com/tmobile/jazz-installer/releases) and update the {release version} tag in the below script and run it:

```
curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/{release version}/installscripts/Installer.sh -o Installer.sh && chmod +x Installer.sh && ./Installer.sh -b {release version}
```

For example, to install v1.4.5, run the following command:
```
curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/v1.4.5/installscripts/Installer.sh -o Installer.sh && chmod +x Installer.sh && ./Installer.sh -b v1.4.5  
```

To install v1.4, run the following command:
```
curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/v1.4/installscripts/Installer.sh -o Installer.sh && chmod +x Installer.sh && ./Installer.sh v1.4    
```

For releases **older than v1.3**, you will need a RHEL based installer box. The install command is:
```
curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/{release version}/installscripts/terraforminstaller/rhel7Installer.sh -o rhel7Installer.sh && chmod +x rhel7Installer.sh && ./rhel7Installer.sh {release version} && cd ./jazz-installer/installscripts/wizard && ./run.py 
 ```

3. Follow the installer wizard prompts

   1. Provide the prefix for your stack (**Please use only lowercase alphabets & numbers for tag name. Some of the artifacts are named using this information and AWS has restrictions on how we use this tag. Please check AWS console if there are artifacts created with this name. If yes, please choose another name!**)

        Please provide the tag name to prefix your stack(Eg:- jazz10 ): myjazz

Check the status through [Installation status](https://github.com/tmobile/jazz-installer/wiki/Jazz-Supported-Installations#installation---status).

# Limitations
* Current version runs only on AWS Stack.
* The stack has been tested in AWS us-east-1 and us-west2 region. 


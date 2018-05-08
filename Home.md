# Overview
This page describes the steps required for installing the [Jazz framework](https://github.com/tmobile/jazz), using the [Jazz Installer](https://github.com/tmobile/jazz-installer). For more details on the Jazz Serverless Development Framework, please refer [here](https://github.com/tmobile/jazz/wiki).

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

    AWS::ApiGateway
    AWS::CloudFront
    AWS::Cognito
    AWS::Elasticsearch
    AWS::IAM::Policy
    AWS::Kinesis
    AWS::Lambda
    AWS::S3::Bucket

Note that not all AWS regions support all of these AWS resources yet, and if you pick a region that lacks support for one or more of these resource types the installer will fail. Refer to [the AWS offical region table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) for an up-to-date listing. The installer has been tested in the following regions:
* us-east-1
* us-west-2

# Resources
Terraform will create a stack with the following AWS resources:

   * AWS::ApiGateway
       * Aws_api_gateway_rest_api.jazz-dev
       * Aws_api_gateway_rest_api.jazz-prod
       * Aws_api_gateway_rest_api.jazz-stag
   * AWS::CloudFront
       * Aws_cloudfront_origin_access_identity.origin_access_identity
       * Aws_cloudfront_distribution.jazz
   * AWS::Cognito
       * Cognito_user_pool
   * AWS::DynamoDB
       * Aws_dynamodb_table.dynamodb-table-stg
       * Aws_dynamodb_table.dynamodb-table-dev
       * Aws_dynamodb_table.dynamodb-table-prod
   * AWS::Elasticsearch::Domain
       * Aws_elasticsearch_domain
       * Aws_elasticsearch_domain_policy.elasticsearchdomain_policy
   * AWS::Kinesis
       * AWS_Kinesis.events-hub-dev
       * AWS_Kinesis.events-hub-prod
       * AWS_Kinesis.events-hub-stg
   * AWS::Lambda
       * Aws_iam_role.lambda_role
   * AWS::S3::Bucket
       * Aws_s3_bucket.oab-apis-deployment-dev
       * Aws_s3_bucket.oab-apis-deployment-stg
       * Aws_s3_bucket.oab-apis-deployment-prod
       * Aws_s3_bucket.jazz-web

# Scenarios
* Building stack in AWS using existing Jenkins and BitBucket instances.
* Building stack in AWS using an existing BitBucket instance and a Jenkins container.
* Building stack in AWS using a Gitlab and Jenkins container.

# Install

### NOTE: For releases prior to 1.3, the subsequent instructions will not work and you will need to run the following command from a RHEL installer box instead:

```
curl -L https://raw.githubusercontent.com/tmobile/jazz-installer/{release version}/installscripts/terraforminstaller/rhel7Installer.sh -o rhel7Installer.sh && chmod +x rhel7Installer.sh && ./rhel7Installer.sh {release version} && cd ./jazz-installer/installscripts/wizard && ./run.py
 ```

Before proceeding with the installation, make sure [prerequisites](#prerequisites) are met.

1. If you are not already SSH'ed into to the installer box that you setup [here](#prerequisites), do so.
2. Clone the desired [`jazz-installer`](https://github.com/tmobile/jazz-installer) release branch. `master` is recommended.
   **NOTE:** If you used the provided CentOS setup script in a previous step, this has already been done for you, skip this step
    ```
    git clone -b master https://github.com/tmobile/jazz-installer.git
    ```
3. `cd` into the `jazz-installer` repo and run the installer wizard script:
    ```
    sh Installer.sh
    ```
    1. By default, the installer will install the `master` release of [Jazz](https://github.com/tmobile/jazz). If you would like to install a specific release, specify the `-b` flag:
    ```
    sh Installer.sh -b v1.4.6
    ```
4. Follow the installer wizard prompts.

   1. You will be asked to provide a prefix for your stack (**Please use only lowercase alphabets & numbers for tag name. Some of the artifacts are named using this information and AWS has restrictions on how we use this tag. DO NOT run the installer on top of an existing installation without first destroying the existing installation**)

        Please provide the tag name to prefix your stack(Eg:- jazz10 ): myjazz

Check the status through [Installation status](https://github.com/tmobile/jazz-installer/wiki/Jazz-Supported-Installations#installation---status).

# Limitations
* Current version runs only on AWS Stack.
* The only AWS regions supported for deployment are us-east-1 and us-west2 region.

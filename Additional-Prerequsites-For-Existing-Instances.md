* **Jenkins**: Installation will require a Jenkins instance for CI/CD.
   * If you plan to use an _**existing**_ instance you will need to provide a jenkins user with 'admin' permissions.
   * If you do not use an existing instance, a Jenkins instance will be created for you and you can skip this step.

* **Git SCM**: Installation will require a SCM instance for platform and user repositories.
   * If you plan to use an _**existing**_ SCM instance, only Bitbucket instances are supported. 
       *Bitbucket*: Installation will require a bitbucket user with 'Admin' permission to an existing Bitbucket instance.

           * Ensure the following addons are installed on the bitbucket server:

               * Atlassian Universal Plugin Manager Plugin
               * bitbucket-webhooks
               * Bob Swift Atlassian Add-ons - Bitbucket CLI Connector
               * Bitbucket Web Post Hooks Plugin
    * If you do not use an existing instance, a Gitlab CE instance will be created for you and you can skip this step.

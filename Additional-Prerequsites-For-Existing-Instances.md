* **Jenkins**: Installation will require a Jenkins instance for CI/CD.
   * If you plan to use an existing instance you will need to provide a jenkins user with 'admin' permissions.
   * if you do not use an existing instance, a Jenkins container will be stood up as part of the installation.

* **Git SCM**: As part of the installation, you can choose Bitbucket or Gitlab as your SCM for platform and user repositories.

   *Bitbucket*: Installation will require a bitbucket user with 'Admin' permission to an existing Bitbucket instance.

        * Ensure the following addons are installed on the bitbucket server:

             * Atlassian Universal Plugin Manager Plugin
             * bitbucket-webhooks
             * Bob Swift Atlassian Add-ons - Bitbucket CLI Connector
             * Bitbucket Web Post Hooks Plugin

   *Gitlab*: Installation will run Gitlab CE in a container

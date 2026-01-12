<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy a Web App with CodeDeploy

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codedeploy-updated)

**Author:** Kwame Ameyaw  
**Email:** kwameameyaw@aol.com

---

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_val-27)

---

## Introducing Today's Project!

In this project, I will demonstrate automated infrastructure provisioning with AWS CloudFormation, deployment automation using scripts, application deployment with AWS CodeDeploy, and rollback-based disaster recovery. I’m doing this project to learn deployment automation, infrastructure-as-code, and resiliency techniques used in production CI/CD pipelines.

### Key tools and concepts

Services I used were AWS CodeCommit, AWS CodeBuild, CodeDeploy, Amazon S3, Amazon EC2, AWS IAM, and AWS CodeArtifact. Key concepts I learned include CI/CD pipeline design, build artifact packaging, deployment lifecycle hooks, IAM role-based access, deployment configurations, rollback strategies, and end-to-end application deployment using AWS CodeDeploy.

### Project reflection

This project took me approximately two hours to complete. The most challenging part was correctly configuring IAM roles and permissions across CodeBuild, CodeDeploy, EC2, and CodeArtifact to ensure deployments ran without errors. It was most rewarding to see the full CI/CD pipeline work end-to-end, with successful deployments and automatic rollbacks validating the reliability of the setup.

This project is part five of a series of DevOps projects where I’m building a CI/CD pipeline. I’ll be working on the next project to further extend the pipeline with additional automation, monitoring, or production-grade best practices.

---

## Deployment Environment

To set up for CodeDeploy, I launched an EC2 instance and VPC because CodeDeploy deploys applications to EC2 instances within a networked environment, and proper VPC configuration ensures secure and controlled access.

Instead of launching these resources manually, I used AWS CloudFormation to provision my deployment environment. When I need to delete these resources, I can tear everything down safely by deleting the CloudFormation stack.

Other resources created in this template include a VPC, public subnet, internet gateway, route table, security group, IAM role and instance profile, and supporting networking resources. They’re also in the template because the EC2 instance needs a complete networking and security foundation to be reachable from the internet, securely managed by AWS services like CodeDeploy and deployed in a consistent, repeatable way using Infrastructure as Code.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_val-5)

---

## Deployment Scripts

Scripts are used by CodeDeploy to run predefined commands at specific stages of the deployment lifecycle. To set up CodeDeploy, I also wrote scripts to install application dependencies, configure the web server, and prepare the EC2 instance to route HTTP traffic to the deployed Java web application.

The 'install_dependencies' will automate dependency installation and web server configuration as part of the CodeDeploy deployment process.

The start_server.sh script will bring the application stack online by starting Tomcat to host the web application and Apache to handle incoming HTTP traffic, while enabling both services for persistence across system restarts.

The stop_server.sh script will safely stop the Apache HTTP Server and Tomcat services if they are currently running on the EC2 instance, ensuring that the application is gracefully shut down before a new deployment or rollback begins.

---

## appspec.yml

Then, I wrote an appspec.yml file to tell CodeDeploy how to deploy my application. The key sections in appspec.yml are the file mappings and lifecycle hooks that control install, start, and stop behavior.

I also updated buildspec.yml because CodeDeploy needs all the files referenced in appspec.yml to be in the build artifact.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_val-12)

---

## Setting Up CodeDeploy

A deployment group is a set of rules and target instances that define where and how the application is deployed, including deployment type, instance targets, and optional load balancer settings. A CodeDeploy application is the logical representation of the application to deploy, serving as a container for its deployment groups.

To set up a deployment group, you also need to create an IAM role to grant AWS CodeDeploy the permissions required to manage deployments, interact with EC2 instances, access deployment artifacts in S3, and write logs to CloudWatch.

Tags are helpful for identifying and organizing resources in AWS, such as instances, deployment groups, or environments. I used the tag role: webserver to specifically target EC2 instances that run the web server in my deployment group.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_val-18)

---

## Deployment configurations

Another key setting is the deployment configuration, which affects how the application is deployed to instances. I used CodeDeployDefault.AllAtOnce, so all target instances are updated simultaneously.

In order to connect CodeDeploy to the target instances, a CodeDeploy Agent is also set up to receive deployment instructions, download the application artifacts, and execute the deployment scripts on the instance.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_val-20)

---

## Success!

A CodeDeploy deployment is the actual process of deploying a specific revision of an application to the target instances. The difference from a deployment group is that the deployment group defines the targets and rules, while the deployment is the execution of those rules with a specific application version.

I had to configure a revision location, which means specifying where CodeDeploy can find the application files to deploy. My revision location was the S3 bucket containing the build artifact (WAR file), appspec.yml, and deployment scripts.

To check that the deployment was a success, I visited the web application URL on the target instance. I saw the application running correctly and serving the expected content, confirming the deployment completed successfully.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_val-27)

---

## Disaster Recovery

In a project extension, I decided to intentionally test failure handling by introducing an error. The intentional error I created was a misconfiguration in the deployment scripts. This caused the deployment to fail because CodeDeploy could not successfully execute the required lifecycle hook, triggering a deployment failure.

I also enabled rollbacks with this deployment, which means CodeDeploy automatically reverts the application to the last successful version when a deployment fails, helping maintain application availability and stability.

When my deployment failed, the automatic rollback restored the application to the last known good version because rollbacks were enabled in the deployment group. To actually recover from the failure, I’d have to fix the underlying issue in the application or deployment scripts and redeploy a corrected revision. In production environments, this approach minimizes downtime and ensures users continue to access a stable version of the application while issues are resolved.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codedeploy-updated_rollback-validation-upload)

---

---

# Overview

Role-Based Authorization in Jenkins allows administrators to assign different levels of permissions to users based on their roles.
Using the Role-Based Authorization Strategy Plugin, you can control who can view, configure, build, or manage Jenkins resources such as jobs, pipelines, and agents.

This document explains how to implement role-based authorization in a Jenkins environment where users are managed locally.

### 1. Prerequisites

Before beginning, ensure:

- Jenkins is installed and accessible.

- You have Administrator privileges on the Jenkins instance.

- Jenkins is using the Jenkins’ own user database for user management (default setup).

### 2. Enable Local User Management

- Navigate to **Manage Jenkins**, Click on **Configure Global Security**.

- Under **Security Realm**, select **Jenkins’ own user database**.

- Check Allow users to sign up (optional if you want users to self-register).

- Click **Save**.

- You can also manually create users via **Manage Jenkins**, Click **Manage Users** and Choose **Create User**.

### 3. Install the Role-Based Authorization Strategy Plugin

- Go to **Manage Jenkins**, Click on **Plugins** and Choose **Available Plugins**.

- Search for **Role-based Authorization Strategy**.

- Check the box and click **Install without restart**.

- Restart Jenkins if prompted.

### 4. Enable Role-Based Authorization

- Go to **Manage Jenkins**, Click On **Global Security**.

- Under **Authorization**, select **Role-Based Strategy**.

- Click **Save** to apply changes.

- The Jenkins instance now uses role-based authorization.

### 5. Create and Configure Roles

- Go to **Manage Jenkins**, **Click Manage and Assign Roles** and Choose **Manage Roles**.


Here, you can define roles under three categories:

- Global roles — control access across Jenkins.

- Project roles — control access to specific jobs or pipelines.

- Agent roles — control access to specific build agents (nodes).

In this setup, we are using three global roles — **admin**, **developer**, and **devops**. Each role has a specific set of permissions that determine the level of access a user has within Jenkins.

### Admin Role

The admin role has complete control over the Jenkins instance.

- It includes the **Overall/Administer** permission, allowing full system access such as managing plugins, configurations, nodes, credentials, and user roles.
- Users assigned this role can perform any operation in Jenkins without restriction.

### Developer Role
The developer role is designed for users who need to work on projects and jobs but should not modify Jenkins system settings.
It has the **Overall/Read** permission to view Jenkins and several job-related permissions, including:

- The ability to create and trigger builds **(Job/Build)**.

- View and read jobs **(Job/Read, Job/Discover)**.

- Access to SCM (Source Code Management) features for tagging and reading repositories **(SCM/Tag, SCM/Read)**.

- Permission to delete or replay builds **(Run/Delete, Run/Replay)**.

- Access to view dashboards and job status pages **(View/Read)**.

In summary, developers can view, build, and monitor Jenkins jobs but cannot configure the system or modify credentials.

### DevOps Role
The devops role provides extended capabilities compared to the developer role.
It is intended for users responsible for managing pipelines, credentials, and build operations.
This role includes:

- **Overall/Read** permission for general Jenkins visibility.

- Full Credentials permissions **(Create, Delete, Update)** to manage secrets and access tokens used by pipelines.

- Job-related permissions such as **Build, Configure, Create, Delete, and Read**, enabling DevOps users to create and manage pipeline jobs.

- Access to SCM tagging and reading functions.

- The ability to delete and replay job runs **(Run/Delete, Run/Replay)**.

- **Metrics/View permission** to access system and job-level metrics for monitoring purposes.

This role allows DevOps engineers to manage CI/CD pipelines end-to-end, including configuration, credentials, and build execution, while still preventing them from performing full administrative actions on Jenkins itself.

### 6. Assign Roles to Local Users

Once roles are defined, assign them to users.

- Go to **Manage Jenkins**, Click **Manage and Assign Roles** and Choose **Assign Roles**

- Choose the **Global Roles** Category 

- Enter the username exactly as it appears under **Manage Users**.

- Check the boxes for the role you want to assign to that user.

- Click **Save**.

### 7. Conclusion

With this configuration, Jenkins access is effectively controlled through clearly defined global roles, ensuring that every user operates within the boundaries of their assigned permissions. By establishing roles such as **admin**, **developer**, and **devops**, the system enforces a structured access hierarchy, where administrators have complete control, developers have the freedom to build and monitor jobs, and DevOps engineers can configure and manage pipelines without compromising the overall system integrity.

This role-based structure not only simplifies user management but also significantly enhances security and operational governance within the CI/CD environment. Each user’s permissions are explicitly tied to their responsibilities, reducing the risk of unauthorized configuration changes, credential misuse, or accidental job deletions. As a result, the Jenkins instance becomes more resilient, easier to audit, and aligned with the principle of least privilege, which is a key best practice in secure system administration.

Moreover, by managing all users locally and relying solely on global roles, administrators maintain complete visibility and control over user access without needing external authentication systems. This approach ensures consistency across the Jenkins environment, promotes accountability, and streamlines day-to-day operations for teams working collaboratively on continuous integration and deployment tasks.

In essence, this configuration not only secures the Jenkins instance but also establishes a sustainable framework for scalable, compliant, and well-governed CI/CD workflows, enabling teams to focus on delivery while maintaining confidence in the safety and stability of their automation infrastructure.

Below is a Pictorial summary of the various Roles and Permissions assigned to each user:

<img width="1321" height="534" alt="image" src="https://github.com/user-attachments/assets/ecec975c-5285-4962-ba19-575d3468f2b4" />

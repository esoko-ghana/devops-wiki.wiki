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

- Navigate to Manage Jenkins, Click on Configure Global Security.

- Under Security Realm, select Jenkins’ own user database.

- Check Allow users to sign up (optional if you want users to self-register).

- Click Save.

- You can also manually create users via Manage Jenkins, Click Manage Users and Choose Create User.

### 3. Install the Role-Based Authorization Strategy Plugin

- Go to Manage Jenkins, Click on Plugins and Choose Available Plugins.

- Search for Role-based Authorization Strategy.

- Check the box and click Install without restart.

- Restart Jenkins if prompted.

### 4. Enable Role-Based Authorization

- Go to Manage Jenkins → Click On Global Security.

- Under Authorization, select Role-Based Strategy.

- Click Save to apply changes.

- Your Jenkins instance now uses role-based authorization.

### 5. Create and Configure Roles

- Go to Manage Jenkins, Click Manage and Assign Roles and Choose Manage Roles.


Here, you can define roles under three categories:

- Global roles — control access across Jenkins.

- Project roles — control access to specific jobs or pipelines.

- Agent roles — control access to specific build agents (nodes).

In this setup, we are using three global roles — admin, developer, and devops. Each role has a specific set of permissions that determine the level of access a user has within Jenkins.

### Admin Role

The admin role has complete control over the Jenkins instance.

- It includes the Overall/Administer permission, allowing full system access such as managing plugins, configurations, nodes, credentials, and user roles.
- Users assigned this role can perform any operation in Jenkins without restriction.

### Developer Role
The developer role is designed for users who need to work on projects and jobs but should not modify Jenkins system settings.
It has the Overall/Read permission to view Jenkins and several job-related permissions, including:

- The ability to create and trigger builds (Job/Build).

- View and read jobs (Job/Read, Job/Discover).

- Access to SCM (Source Code Management) features for tagging and reading repositories (SCM/Tag, SCM/Read).

- Permission to delete or replay builds (Run/Delete, Run/Replay).

- Access to view dashboards and job status pages (View/Read).

In summary, developers can view, build, and monitor Jenkins jobs but cannot configure the system or modify credentials.

### DevOps Role
The devops role provides extended capabilities compared to the developer role.
It is intended for users responsible for managing pipelines, credentials, and build operations.
This role includes:

- Overall/Read permission for general Jenkins visibility.

- Full Credentials permissions (Create, Delete, Update) to manage secrets and access tokens used by pipelines.

- Job-related permissions such as Build, Configure, Create, Delete, and Read, enabling DevOps users to create and manage pipeline jobs.

- Access to SCM tagging and reading functions.

- The ability to delete and replay job runs (Run/Delete, Run/Replay).

- Metrics/View permission to access system and job-level metrics for monitoring purposes.

This role allows DevOps engineers to manage CI/CD pipelines end-to-end, including configuration, credentials, and build execution, while still preventing them from performing full administrative actions on Jenkins itself.

# EasyCloudify Serverless App Deployment (Laravel)

This repository demonstrates how to deploy a **Laravel application** using **EasyCloudify Serverless App Deployments**.

EasyCloudify is a fully managed serverless platform that allows you to deploy, scale, and manage applications directly from GitHub without managing servers or infrastructure.

---

## Get Started

Follow this guide to deploy your application in minutes using the EasyCloudify Cloud Panel.

> Note: Deploying applications may result in charges based on your EasyCloudify plan and resource usage.

---

## Requirements

- An **EasyCloudify account**
  https://easycloudify.com/
- Access to the **EasyCloudify Cloud Panel**
  https://easycloudify.com/cloudpanel
- A **GitHub repository** containing your application

---

## Deploy the App

### Option 1: Deploy from GitHub (Recommended)

1. Log in to the **EasyCloudify Cloud Panel**
   https://easycloudify.com/cloudpanel
2. Navigate to **Serverless Apps**
   https://easycloudify.com/cloudpanel/serverless
3. Click **Create Serverless App**.
4. Select **GitHub** as your source provider (authorize access if prompted).
5. Choose:
    - Repository
    - Branch (recommended: `main`)
    - Enable **Auto-Deploy** for automatic redeployments
6. Click **Next**.

---

## Configure the App (Optional)

You may optionally configure:

- Environment variables
- HTTP routes
- Build and runtime settings
- Connected services (databases, storage, etc.)

You can also skip this step and configure everything later.

---

## Launch the App

1. Provide an **application name**.
2. Select a **deployment region** (EasyCloudify automatically optimizes routing for global access).
3. Review plan and scaling settings.
4. Click **Launch App**.

You will see a **"Building..."** status while your app is deployed.
You can monitor progress in the **Deployments** or **Logs** section.

Once complete, click **Live App** to open your running application.

---

## Update Your App (Zero Downtime)

With **Auto-Deploy enabled**, every push triggers a new deployment.

Example:

1. Edit code within the repository.
2. Commit and push changes to `main`.
3. EasyCloudify automatically builds and deploys the update.
4. Refresh your browser to see changes live.

All deployments are performed with **zero downtime**.

---

## Manage Your App

From the **EasyCloudify Cloud Panel**, you can:

- View build and runtime logs
- Roll back to previous deployments
- Scale apps automatically or manually
- Manage environment variables
- Monitor performance and usage

Access your app dashboard at:
https://easycloudify.com/cloudpanel/serverless

---

## Delete the App

When you no longer need the application:

1. Open the **EasyCloudify Cloud Panel**.
2. Navigate to **Serverless Apps**.
3. Select your application.
4. Open **Settings**.
5. Click **Destroy App**.

> Note: If the app is not deleted, usage charges may continue to apply.

---

## Learn More

- EasyCloudify Platform: https://easycloudify.com/
- Cloud Panel: https://easycloudify.com/cloudpanel
- Serverless Apps: https://easycloudify.com/cloudpanel/serverless

---

### Powered by EasyCloudify

Deploy faster. Scale automatically. Stay in control.

## Reflect Deployment Guide

### **Prerequisites**

To begin, you will need:
* A name for your Teams app. For example, "Reflect"
* An Azure subscription where you can create the following kinds of resources:
  * [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/functions-overview)
  * [App service](https://docs.microsoft.com/en-us/azure/app-service/overview)
  * App service plan
  * [Bot channels registration](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-quickstart-registration?view=azure-bot-service-3.0)
  * [Storage account](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal)
  * [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
* A copy of the [Reflect app GitHub repo](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect)


### **Step 1: Register Azure AD applications**

Register Azure AD application in your tenant’s directory for the messaging extension.
1. Log in to the Azure Portal for your subscription, and go to the “App registrations” page at https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps.

2. Click on "New registration” and create an Azure AD application.
    1. Name: The name of your Teams app. For example, "Reflect".
    2. Supported account types: Select "Account in this organizational directory only."
    3. Leave the "Redirect URI" field blank.

![Register an application](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/1-Register%20an%20application.png)

3. Click on the "Register" button

4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the following IDs; we will need them later.
    1. Application (client) ID
    2. Directory (tenant) ID

![App overview page](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/2-App%20overview%20page.png)

5. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose when the secret will expire. Click "Add".

![Certificates and secrets section](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/3-Certificates%20and%20secrets.png)

6. Once the client secret is created, copy its Value; we will need it later.

At this point you have 3 unique values:
* Application (client) ID for the bot
* Client secret for the bot
* Directory (tenant) ID

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.


### Step 2. Deploy to your Azure subsription

1. Click on the "Deploy to Azure" button below.

[![Deploy to Azure](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/4-Deploy%20to%20Azure%20button.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-company-communicator-app%2Fmaster%2FDeployment%2Fazuredeploy.json)

2. When prompted, log in to your Azure subscription.

3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters. Please ensure that you don't use underscore (_) or spaces in any of the field values otherwise the deployment may fail. Additionally, if your Azure subscription is in a different tenant than your Teams app, please change the tenantID field to the tenant in which you are deploying this Teams app.

4. Select a subscription and resource group.
    * We recommend creating a new resource group.
    * The resource group location MUST be in a datacenter that supports: Application Insights; Service Bus; Azure Functions; App Service; Storage Accounts. For an up-to-date list, click here, and select a region where all of the following services are available:
      * Storage Accounts
      * Application Insights
      * Azure Functions
      * Service Bus
      * App Service

5. Enter a "Base Resource Name", which the template uses to generate names for the other resources.
    * The app service name [Base Resource Name] must be available. For example, if you select reflect as the base name, the name reflect must be available (not taken); otherwise, the deployment will fail with a Conflict error.
    * Remember the base resource name that you selected. We will need it later.

6. Fill in the various IDs in the template:
    * **Bot Client ID**: The application (client) ID of the Microsoft Teams bot app (from above)
    * **Bot Client Secret**: The client secret of the Microsoft Teams bot app (from above)
    * **Tenant Id**: The tenant ID (from above)
  Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.

7. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.

8. Agree to the Azure terms and conditions by clicking on the check box "I agree to the terms and conditions stated above" located at the bottom of the page.

9. Click on "Purchase" to start the deployment.

10. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take up to an hour for the deployment to finish.
    * If the deployment fails, see [this](https://github.com/OfficeDev/microsoft-teams-company-communicator-app/wiki/Troubleshooting#1-code-deployment-failure) section of the Troubleshooting guide.

11. Once the deployment has finished, go to the deployment's "Outputs" tab, and note down the values. We will need them later.
    * botId: This is the Microsoft Application ID for the Reflect app. For the following steps, it will be referred to as %botId%.
    * appDomain: This is the base domain for the Reflect app. For the following steps, it will be referred to as %appDomain%.

**IMPORTANT**: If you plan to use a custom domain name instead of relying on Azure Front Door, read the instructions [here](https://github.com/OfficeDev/microsoft-teams-company-communicator-app/wiki/Custom-domain-option) before continuing any further.

### Step 3: Create the Teams app packages

1. Make sure you have cloned the app repository locally.

2. Open the Manifest\manifest.json file in a text editor.

3. Change the placeholder fields in the manifest to values appropriate for your organization.
    * developer.name ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
    * developer.websiteUrl
    * developer.privacyUrl
    * developer.termsOfUseUrl

4. Change the <botId> placeholder in the botId setting to be the %botId% value. This is the same GUID that you entered in the template under "Bot Client ID".

5. Create a ZIP package with the manifest.json,color.png, and outline.png. The two image files are the icons for your app in Teams.
    * Make sure that the 3 files are the top level of the ZIP package, with no nested folders. 

![Zip file listed in directory](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/5-Zip%20file%20in%20directory.png)

### Step 4: Run the apps in Microsoft Teams

1. If your tenant has sideloading apps enabled, you can install your app to a team by following the instructions below.
    * Upload package to a team using the Apps tab: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-using-the-apps-tab
    * Upload package to a team using the Store: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-or-conversation-using-the-store
2. You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install: https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams
3. Install the app to a team.


## **Wiki Table of Contents** ##
[Home](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki)

[Architecture & Solution Overview](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Architecture-&-Solution-Overview)

[Scenario walk-thrus](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Scenario-walk-thrus)

[Deploying the Reflect messaging extension](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Reflect-Deployment-Guide)

[Extending the functionality of Reflect](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Extending-Reflect)
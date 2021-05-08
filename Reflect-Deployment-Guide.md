### UPDATE: ###
*May 7, 2021*
### Reflect is now part of Microsoft Teams for Education! Learn more at https://aka.ms/reflect ###

As promised earlier this year, Reflect is now available to all Teams for Education customers. It is ready to use today as soon as it is added to your class team.   As a new fully-hosted, production-level solution, Reflect will be simple to enable for your organization and easier for your tenant users to access in Teams. Reflect has also benefitted greatly from your feedback. Reflect now offers localization and additional reporting features in Insights. 

---------------


### **Prerequisites**

To begin, you will need:
* Admin access to the tenant where you want to deploy Reflect
* A text editor tool (e.g. VS Code) to edit JSON files
* Experience working in Visual Studio and familiarity with developing and deploying data solutions on Azure (ideally, experience deploying packages and apps)
* A name for your Teams app. For example, "Reflect"
* An Azure subscription where you can create the following kinds of resources:
  * [Azure Function](https://docs.microsoft.com/en-us/azure/azure-functions/functions-overview)
  * [App service](https://docs.microsoft.com/en-us/azure/app-service/overview)
  * App service plan
  * [Bot channels registration](https://docs.microsoft.com/en-us/azure/bot-service/bot-service-quickstart-registration?view=azure-bot-service-3.0)
  * [Storage account](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal)
  * [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
* A copy of the [Reflect app GitHub repo](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect)

### **Video walk-through of the deployment process available here:** 
[https://youtu.be/qawolLEf0Ts](https://youtu.be/qawolLEf0Ts)



### **Summary of steps to deploy Reflect:**
1. Create a new Azure AD application.
1. Create a new custom template for the deployment using the ARM template provided in the Deployment folder in the Reflect GitHub repo. The ARM template will automatically create the necessary resource groups and resources for the Reflect service and then deploy the source code for Reflect in Azure.
1. Use the Azure admin portal to enable the newly created Reflect bot to be available inside of Teams.   
1. Update the Reflect manifest file and install the Reflect application to Teams.  


### **Step 1: Register Azure AD application**

The first step is to create an app registration for the bot.  This will generate an Application ID and an App Secret that we will use later when building the template.  Follow the steps below to register an Azure AD application in your tenant’s directory for the messaging extension.

1. Log in to the Azure Portal for your subscription, and go to the “App registrations” page at https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps.

2. Select "New registration” and provide a name for the app (any lowercase text string with no spaces is okay) and select the appropriate option for your tenant environment (Single, Multitenant, Multitenant + Microsoft account, or Microsoft account only) and then click "Register".

    1. Name: The name of your Teams app. For example, "Reflect".
    2. Supported account types: Select "Accounts in any organizational directory."
    3. Leave the "Redirect URI" field blank.

_(Note: If you aren't sure which tenant option to select, choose the second option in the list for a multitenant app.)_

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/2.2%20-%20Register%20an%20application.png)

3. Click on the "Register" button

4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need them later.

![App overview page](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/2-App%20overview%20page.png)

5. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose a timeframe for when the secret will expire. Click "Add".

![Certificates and secrets section](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/3-Certificates%20and%20secrets.png)

6. Once the client secret is created, copy its Value; we will need it later.

At this point you have 2 unique values:
* Application (client) ID for the bot
* Client secret for the bot

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.


### Step 2: Deploy a new app template

1. Sign into the Azure Portal, select + Create a resource, and then type “Template”.

![Create template resource](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/6-create%20template%20resource.png)

2. Select option **“Template deployment (deploy using custom templates)”** and then create.

![Custom templates](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/7-custom%20templates.png)

3. Click on **“Build your own template”** in the editor.

![Build your own template](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/8-build%20your%20own%20template.png)

4. From the [GitHub repo for Reflect](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect) go to the Deployment folder and click on the file titled "ReflectARMTemplate.json".  Copy all the text in the .json file and paste it into the json editor in Azure for your new custom template. (Note: you are replacing all of the default text in the default template with the text you copied from GitHub).
5. Click on **“Save”**.
6. From the generated properties and values from the template, edit values as needed like: Subscription, provide a new resource group name, and web app service name. 
7. Copy and paste the **Application ID** and **App Secret** generated in Step 1 into the fields labeled **Bot ID** and **Bot Client Secret**.
* Application ID --> Bot ID
* App Secret --> Bot Client Secret

_Notes:_
* _Although, the "Custom deployment" form indicates that only the Subscription and Bot Client Secret fields are required, it is necessary to enter values for all the fields displayed in Parameters section of the "Custom deployment" form._
* _Unlike in the example image below, Azure does not allow spaces in the Web App Service field._ 

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/2.7%20Custom%20deployment%20fields.png)

8. If the validation was successful, then click on the “Create” button below.
9. Let the deployment run and it will create all necessary resources under the specified resource group.


### Step 3: Add the bot to the Teams Channel

1. Go to the resource group you just created. On the right we see the resources that are being created.

2. In the Resource groups screen click on the Web App Bot resource listed in the section labeled "Essentials"

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/4.1%20-%20in%20Resource%20Groups%20select%20Web%20App%20Bot%20resource.png)

3. After clicking on the **Web App Bot** in the Resource Groups screen, you'll be taken to an overview of the Web App Bot. From here click on **"Channels"** in the left side menu.

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/4.1a%20-%20Click%20on%20Channels%20in%20the%20Bot%20Management%20section.png)

4. From the **“Channels”** screen, click on Teams to add teams as channel for the Reflect bot.

![Channels](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/9-channels.png)

5. In the Configure Microsoft Teams window select the option labeled **"Microsoft Teams Commercial"** and click Save

![Configure Microsoft Teams](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/10-configure%20ms%20teams.png)

_**CAUTION: Once the ARM template deployment is complete, it's important to confirm that the setting for "Supported account types" matches what was set when you created the template.  To do this, in the Azure portal navigate to the Reflect app registration you created in Step 1 and make sure that **Supported account types** matches your organizational requirements (either Single tenant or Multitenant).**_

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/4.5%20Supported%20account%20types.png)

### Step 4: Update the Reflect manifest file for your tenant and then install it in Teams. 

1. Download a copy of the Manifest folder from the Reflect GitHub repo here: [https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/tree/main/Manifest](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/tree/main/Manifest)

2. Use a text editor or VS Code to open the Reflect manifest file (filename: manifest.json) and replace the **id** field on line 5 with any unique GUID.  (Note: you can generate a new GUID for this field using any online GUID generator (e.g. [https://www.guidgenerator.com/](https://www.guidgenerator.com/)).  Also replace the **botId** field on lines 31 and 41 with the **Application ID** that we saved in Step 1.
    * Note: Be sure to remove the braces (i.e. curly brackets) when pasting in the GUID value in line 5 and also for the botId field in lines 31 and 41.  The GUID value between the quotes should only contain numbers, letters, and dashes.


3. Change the placeholder fields in the manifest to values appropriate for your organization.
    * developer.name ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
    * developer.websiteUrl
    * developer.privacyUrl
    * developer.termsOfUseUrl

4. Create a ZIP package with the manifest.json,color.png, and outline.png. The two image files are the icons for your app in Teams.
    * Make sure that the 3 files are the top level of the ZIP package, with no nested folders. 

![Zip file listed in directory](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/5-Zip%20file%20in%20directory.png)

### Step 5: Run the apps in Microsoft Teams

1. If your tenant has sideloading apps enabled, you can install your app to a team by following the instructions below.
    * Upload package to a team using the Apps tab: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-using-the-apps-tab
    * Upload package to a team using the Store: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-or-conversation-using-the-store
2. You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install: https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams
3. Install the app to a team.



### Step 6: Making Reflect a "pinned" app for all tenant users
The steps above result in Reflect being _available_ to users in your tenant but they will still need to manually install it themselves if they want to use it in their Teams chats.  To ensure that Reflect is **installed and visible** for all your users, use the Microsoft Teams Admin Center to manage the app setup policy for Reflect so that it appears as a "pinned" app in Teams for all your users.  

Details on managing app setup policies in Teams can be found here: https://docs.microsoft.com/en-us/MicrosoftTeams/teams-app-setup-policies


## **Wiki Table of Contents** ##
[Home](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki)

[Architecture & Solution Overview](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Architecture-&-Solution-Overview)

[Scenario walk-thrus](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Scenario-walk-thrus)

[Deploying the Reflect messaging extension](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Reflect-Deployment-Guide)

[Extending the functionality of Reflect](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Extending-Reflect)
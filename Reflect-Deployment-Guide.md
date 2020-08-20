### **Prerequisites**

To begin, you will need:
* Admin access to the tenant where you want to deploy Reflect
* Visual Studio 2019 Enterprise with "ASP.NET and web development" and "Azure development" packaged installed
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


### **Step 1: Register Azure AD applications**

Register Azure AD application in your tenant’s directory for the messaging extension.
1. Log in to the Azure Portal for your subscription, and go to the “App registrations” page at https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps.

2. Click on "New registration” and create an Azure AD application.
    1. Name: The name of your Teams app. For example, "Reflect".
    2. Supported account types: Select "Account in this organizational directory only."
    3. Leave the "Redirect URI" field blank.

![Register an application](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/1-Register%20an%20application.png)

3. Click on the "Register" button

4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the following IDs; we will need them later.
    1. Application (client) ID
    2. Directory (tenant) ID

![App overview page](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/2-App%20overview%20page.png)

5. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose when the secret will expire. Click "Add".

![Certificates and secrets section](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/3-Certificates%20and%20secrets.png)

6. Once the client secret is created, copy its Value; we will need it later.

At this point you have 3 unique values:
* Application (client) ID for the bot
* Client secret for the bot
* Directory (tenant) ID

We recommend that you copy these values into a text file, using an application like Notepad. We will need these values later.

### Step 2: Create an app registration

Let's create an app registration for the bot.  This step will generate an Application ID and an App Secret that we will use in the next step when building the template.  
1. Go to Azure portal home and search for “app registrations”.
2. Select “new registration” and provide a name for the app (any lowercase text string is okay) and select the appropriate option for your tenant environment (Single, Multitenant, Multitenant + Microsoft account, or Microsoft account only) and then click "Register".

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/2.2%20-%20Register%20an%20application.png)

3. Now go to app registrations and select the created app.
4. On the left panel, click on “certificate & secrets”.
5. Click on new secret and provide a name and select a plan for it (Save this id and secret separately in notepad).
6. Now we have bot id and bot secret which can be used later.


### Step 3: Deploy a new app template

1. Sign into the Azure Portal, select + Create a resource, and then type “Template”.

![Create template resource](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/6-create%20template%20resource.png)

2. Select option **“Template deployment (deploy using custom templates)”** and then create.

![Custom templates](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/7-custom%20templates.png)

3. Click on **“Build your own template”** in the editor.

![Build your own template](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/8-build%20your%20own%20template.png)

4. From the Git-repo: go to the deployment folder and copy the text in the .json file and paste it in the editor in Azure (replacing the default text).
5. Click on **“Save”**.
6. From the generated properties and values from the template. Edit values as needed like: Subscription, provide a new resource group name and provide the same value in **Storage Accounts_reflectdatabase_name** with no caps. Example: "reflectapp" (no quotes).
7. Copy and paste the Application ID and App Secret generated in Step 2 into the fields labeled Bot ID and Bot Client Secret.
8. If the validation was successful, then click on the “Create” button below.
9. Let the deployment run and it will create all necessary resources under the specified resource group.


### Step 4: Add the bot to the Teams Channel

1. Go to the resource group you just created. On the right we see the resources that are being created.

2. In the Resource groups screen click on the Web App Bot resource listed in the section labeled "Essentials"

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/4.1%20-%20in%20Resource%20Groups%20select%20Web%20App%20Bot%20resource.png)

3. After clicking on the **Web App Bot** in the Resource Groups screen, you'll be taken to an overview of the Web App Bot. From here click on **"Channels"** in the left side menu.

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/4.1a%20-%20Click%20on%20Channels%20in%20the%20Bot%20Management%20section.png)

4. From the **“Channels”** screen, click on Teams to add teams as channel for the Reflect bot.

![Channels](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/9-channels.png)

5. In the Configure Microsoft Teams window select the option labeled **"Microsoft Teams Commercial"** and click Save

![Configure Microsoft Teams](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/10-configure%20ms%20teams.png)


### Step 5: Clone the Reflect GitHub repo to your local machine

1. Open Visual Studio 2019 and select Team Explorer from the View menu.

![Team Explorer in Visual Studio 2019](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/12-VS-team-explorer.png)

2. In the Team Explorer window select Manage Connections (appears as a green icon in the top menu bar)

![Manage Connections](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/13-VS-manage-connections.png)

3. Select Clone and enter the URL for the Reflect GitHub repo (https://github.com/OfficeDev/Microsoft-Teams-App-Reflect.git) as the repo to be cloned and choose the location where you want the local repo to be saved.

![Clone Reflect GitHub repo locally](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/14-VS-clone-github-repo.png)

4. Select Clone.

5. From the Solution Explorer tab search for appsettings.json file and fill in the values for "Baseuri", "MicrosoftAppId", "MicrosoftAppPassword", ""InstrumentationKey", "StorageAccountConnectionString".

![](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/5.5%20-%20Editing%20the%20JSON%20file.png)

Entering fields in in appsettings.json file:

* Baseuri: URL in the app service (Go to resource group created earlier, click on app service resource created). 
* MicrosoftAppId: Microsoft App **ID** _(this is available in bot service)_.
* MicrosoftAppPassword: **key available inside the manage bot id** _(this is available in bot service)_.
* InstrumentationKey: **Application Insights Instrumentation key** _(this is available in bot service)_.
* StorageAccountConnectionString: Go to resource group created on the right, for the resources created.

![Resource group](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/11-resource%20group.png)


Click the storage account link resource in your resource group and on the left panel select access key. Copy the connection string there (key 1). Use that connection string here.

Below values can be used in your appsettings. So, please use these below mentioned values.
"ReflectionPartitionKey": "ReflectionDataEntity",
"RecurssionPartitionKey": "RecurssionData",
"QuestionPartitionKey": "QuestionsData",

Don’t worry about UsersEndPoint 😊


### Step 6: Manually deploy to Azure

1. Once this appsettings file is updated. In the solution explorer, double click on the project “Reflection.sln”. If not found, it is available under the source folder.
2. Right click on the Reflection.sln and select publish.
3. In the Publish dialog, select Azure.
4. Choose Azure App Service (Windows) and select the Next button.
5. Sign in with your Azure account, if necessary. Create a new Azure App Service.
6. In the Create Azure App Service (Windows) dialog, the App Name, Resource Group, and App Service Plan entry fields are populated. You can keep these names or change them.
7. Complete the necessary app setting values. Provide the subscription and the resource name.
8. When ready, click on “Create”.
9. Build the solution. Right click on the solution and select build.
10. Then click on publish available in the top. Once it is published, manual deployment has succeeded.

Once the above steps are done, now we need to update the manifest and install it in the Teams. 

Updating the manifest file: 
- Replace the bot id with variable in manifest and provide new GUID in the id. This is mentioned again in the next steps.


### Step 7: Creating and editing the Teams app packages using Visual Studio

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

![Zip file listed in directory](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/blob/main/images/5-Zip%20file%20in%20directory.png)

### Step 8: Run the apps in Microsoft Teams

1. If your tenant has sideloading apps enabled, you can install your app to a team by following the instructions below.
    * Upload package to a team using the Apps tab: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-using-the-apps-tab
    * Upload package to a team using the Store: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-or-conversation-using-the-store
2. You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install: https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams
3. Install the app to a team.



### Step 9: Making Reflect a "pinned" app for all tenant users
The steps above result in Reflect being _available_ to users in your tenant but they will still need to manually install it themselves if they want to use it in their Teams chats.  To ensure that Reflect is **installed and visible** for all your users, use the Microsoft Teams Admin Center to manage the app setup policy for Reflect so that it appears as a "pinned" app in Teams for all your users.  

Details on managing app setup policies in Teams can be found here: https://docs.microsoft.com/en-us/MicrosoftTeams/teams-app-setup-policies


## **Wiki Table of Contents** ##
[Home](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki)

[Architecture & Solution Overview](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Architecture-&-Solution-Overview)

[Scenario walk-thrus](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Scenario-walk-thrus)

[Deploying the Reflect messaging extension](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Reflect-Deployment-Guide)

[Extending the functionality of Reflect](https://github.com/OfficeDev/Microsoft-Teams-App-Reflect/wiki/Extending-Reflect)
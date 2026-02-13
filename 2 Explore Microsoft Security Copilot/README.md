Lab scenario
The organization you work for wants to increase the efficiency and capabilities for its security operations analysts, and to improve security outcomes. In support of that objective, the office of the CISO determined that deploying Microsoft Security 
Copilot is a key step towards that objective. As a Security administrator for your organization, you're tasked with setting up Copilot.

In this exercise, you go through the first run experience of Microsoft Security Copilot to provision Copilot with one security compute unit (SCU).

Task 1: Provision Microsoft Security Copilot
For this exercise, you're logged in as Avery Howard and you have the global administrator role in Microsoft Entra. You'll work in both the Azure portal and Microsoft Security Copilot.

Before users can start using Copilot, admins need to provision and allocate capacity. To provision capacity:

You must have an Azure subscription.
You need to be an Azure owner or Azure contributor, at a resource group level, as a minimum.
In this task, you walk through the process of ensuring you have the appropriate role permissions. This starts by enabling access management for Azure resources.

Once you're assigned the User Access Administrator role in Azure, you can assign a user the necessary access to provision SCUs for Copilot. For the purpose of this exercise only, which is to show you the steps involved, you will be assigning yourself the necessary access. The steps that follow will guide you through the process.

Ensure you have the User Access Administrator role assigned to your account.

Open the simulated environment by selecting this link: https://app.highlights.guide/start/6d7270b9-7187-456a-ac16-97bc227d5c27?token=045faae1-1078-4eac-bf56-e12472eddaf9&link=1&azure-portal=true.

You'll start by enabling Access management for Azure resources. To access this setting:

From the Azure portal, select Microsoft Entra ID.
From the left navigation panel, expand Manage.
From the left navigation panel, scroll down and select Properties.
Enable the toggle switch for Access management for Azure resources, then select Save.
Now that you can view all resources and assign access in any subscription or management group in the directory, assign yourself the Owner role for the Azure subscription.

From the blue banner on the top of the page, select Microsoft Azure to return to the landing page of the Azure portal.
Select Subscriptions then select the subscription listed Woodgrove - GTP Demos (Exernal/Sponsored).
Select Access control (IAM).
Select Add, then Add role assignment.
From the Role tab, select Privileged administrator roles.
Select Owner, then select Next.
Select + Select members.
Avery Howard is the first name on this list, select the + to the right of the name. Avery Howard is now listed under selected members. Select the Select button, then select Next.
Select Allow user to assign all roles except privileged administrator roles, Owner, UAA, RBAC (Recommended).
Select Review + assign, then select Review + assign one last time.
As an owner to the Azure subscription, you'll now be able to provision capacity within Copilot.

<img width="1516" height="822" alt="image" src="https://github.com/user-attachments/assets/61ae4ddf-308d-42eb-9c0a-fb92a738635c" />
<img width="1519" height="825" alt="image" src="https://github.com/user-attachments/assets/51e2a8be-adf9-4af0-a665-894fb32e3990" />
<img width="1515" height="825" alt="image" src="https://github.com/user-attachments/assets/8e278f9d-73fc-4e79-8f85-dc503ec5bd16" />
<img width="1519" height="827" alt="image" src="https://github.com/user-attachments/assets/9c5ede68-ee42-4b4a-8385-5e55d24d009d" />
<img width="1514" height="825" alt="image" src="https://github.com/user-attachments/assets/7bcdc84a-721e-4bf8-bd2d-ab7445d39266" />
<img width="1515" height="821" alt="image" src="https://github.com/user-attachments/assets/03be6ba7-93a5-4b4e-84da-9c7886450f71" />
<img width="1518" height="827" alt="image" src="https://github.com/user-attachments/assets/1b555f49-066e-4d85-b686-0db92f55c97b" />
<img width="1518" height="832" alt="image" src="https://github.com/user-attachments/assets/a509edb9-c39e-4c43-8c93-be52a1f612ee" />
<img width="1515" height="825" alt="image" src="https://github.com/user-attachments/assets/f689a6ab-7215-4776-bdee-75b1d0a2924d" />
<img width="1519" height="821" alt="image" src="https://github.com/user-attachments/assets/61913560-008c-4064-a5f2-fafb120e45e3" />
<img width="1517" height="838" alt="image" src="https://github.com/user-attachments/assets/9d03cb9d-65ab-4bfc-9c46-c9a99cd39869" />
<img width="1515" height="825" alt="image" src="https://github.com/user-attachments/assets/7f89b30a-479e-40fc-8892-eb4a51f75e77" />
<img width="1519" height="825" alt="image" src="https://github.com/user-attachments/assets/f5b2c030-57b9-42fe-83cf-9e51a37c818b" />

Sub-task 1: Provision capacity
In this task, you go through the steps of provisioning capacity for your organization. There are two options for provisioning capacity:

Provision capacity within Security Copilot (recommended)
Provision capacity through Azure
For this exercise, you provision capacity through Security Copilot. When you first open Security Copilot, a wizard guides you through the steps in setting up capacity for your organization.

Open the simulated environment by selecting this link: https://app.highlights.guide/start/6d7270b9-7187-456a-ac16-97bc227d5c27?token=045faae1-1078-4eac-bf56-e12472eddaf9&azure-portal=true.

Follow the steps in the Wizard, select Get started.

On this page, you set up your security capacity. For any of the fields listed below, you can select the information icon for more information.

Azure subscription: From the drop-down, select Woodgrove - GTP Demos (External/Sponsored).
Resource group: From the drop-down, select RG-1.
Capacity name: Enter a capacity name.
Prompt evaluation location [Geo]: From the drop-down, select your region.
You can choose whether you want to select the option, "If this location has too much traffic, allow Copilot to evaluate prompts anywhere in the world (recommended for optimal performance).
Capacity region is set based on location selected.
Security compute: This field is automatically populated with the minimum required SCU units, which is 1. Leave field with the value of 1.
Select the box, "I acknowledge that I have read, understood, and agree to the Terms and Conditions.
Select Continue on the bottom right corner of the page.
The wizard displays information about where your customer data will be stored. The region displayed is based on the region you selected in the Prompt evaluation field. Select Continue.

You can select options to help improve Copilot. You can select the toggle based on your preferences. Select Continue.

As part of the initial setup, Copilot provides contributor access to everyone by default and includes Global administrators and Security administrators as Copilot owners. In your production environment, you can change who has access to Copilot, once you've completed the initial setup. Select Continue.

You're all set! Select Finish.

<img width="1514" height="822" alt="image" src="https://github.com/user-attachments/assets/39e9827c-dbc7-4dbb-8bb4-9b5d87658c43" />
<img width="1515" height="822" alt="image" src="https://github.com/user-attachments/assets/68cb792e-01a3-4b12-a13a-73438c51c9f0" />
<img width="1516" height="823" alt="image" src="https://github.com/user-attachments/assets/5f9592a2-8d87-452c-b645-22d7cb82d56b" />
<img width="1516" height="818" alt="image" src="https://github.com/user-attachments/assets/2e7ed4a1-e80a-45d5-a634-3520a9639dbd" />
<img width="1516" height="823" alt="image" src="https://github.com/user-attachments/assets/15f68beb-6aec-4837-b5d5-c6fbbbc63e21" />
<img width="1518" height="821" alt="image" src="https://github.com/user-attachments/assets/b37ac27b-9eeb-44e7-99f3-60d3664d1634" />
<img width="1514" height="823" alt="image" src="https://github.com/user-attachments/assets/796ed665-08b7-4a0d-b242-c165aef19721" />
<img width="1515" height="820" alt="image" src="https://github.com/user-attachments/assets/bd385182-aa4e-4a5b-aea8-f7fa5fabcb26" />
<img width="1515" height="819" alt="image" src="https://github.com/user-attachments/assets/6aa7dd8e-673d-4b5d-a8d0-7db1374525da" />

Task 2: Explore the Microsoft Security Copilot standalone experience
The security administrator for your organization provisioned Copilot. Since you're the senior analyst on the team, the administrator added you as a Copilot owner and asked you to familiarize yourself with the solution.

In this exercise, you explore all the key landmarks in the landing page of the standalone experience of Microsoft Security Copilot.

You're logged in as Avery Howard and have the Copilot owner role. You'll work in the standalone experience of Microsoft Security Copilot.

Sub-task 1: Explore the menu options
In this task, you start your exploration in the home menu.

Open the simulated environment by selecting this link: https://app.highlights.guide/start/7608581a-ee3a-4fe0-be03-309a58b78c60?token=045faae1-1078-4eac-bf56-e12472eddaf9&azure-portal=true.

Select the Menu icon home menu icon, which is sometimes referred to as the hamburger icon.

Select My sessions and note the available options.

Select recent to view the most recent sessions
Select filter and note the available options, then close the filer.
Select the home menu icon to open the home menu.
Select Promptbook library.

Select My promptbooks. A subsequent task dives deeper into promptbooks.
Select Woodgrove.
Select Microsoft.
Select filter to view the available options, then select the X to close.
Select the home menu icon to open the home menu.
From the Home menu, select Owner settings. These settings are available to you as a Copilot owner. A Copilot contributor does not have access to these menu options.

Select the drop-down for who can upload files to view the available options.
Return to the Home menu and explore the Plugin options:

Select the Plugin settings for Who can add and manage their own custom plugins to view the available options.
Select drop-down for Who can add and manage custom plugins for everyone in the organization to view the available options. Note, this option is greyed out if Who can add and manage their own custom plugins is set to owners only.
Select the information icon next to "Allow Security Copilot to access data from your Microsoft 365 Services." This setting must be enabled if you want to use the Microsoft Purview plugin. You'll work with this setting in a later exercise.
Select Role assignment.

Select Add members, then close.
Expand owner.
Expand contributor.
Select the home menu icon to open the home menu.
Select Usage monitoring.

Select the date filter to view available options.
Select the home menu icon to open the home menu.
Select Settings.

Select preferences. Scroll down to view available options.
Select data and privacy.
Select About.
Select the X to close the preferences window.
Select where it says Woodgrove at the bottom left of the home menu.

When you select this option, you see your tenants. This is referred to as the tenant switcher. In this case, Woodgrove is the only available tenant.
Select the Home to return to the landing page.

<img width="1515" height="823" alt="image" src="https://github.com/user-attachments/assets/bb4c95b0-6a81-4dbf-a42e-fde975ef7f39" />
<img width="1515" height="822" alt="image" src="https://github.com/user-attachments/assets/410411ad-fb54-4ad2-8ce9-e08d935eb6e6" />
<img width="1514" height="818" alt="image" src="https://github.com/user-attachments/assets/a4615dee-30f3-4fb4-b371-a66f548c1e1b" />
<img width="1515" height="820" alt="image" src="https://github.com/user-attachments/assets/9678c821-51ba-4f6f-a839-4a9793fe1c65" />
<img width="1516" height="822" alt="image" src="https://github.com/user-attachments/assets/96fd9ad6-666e-4e45-8363-d081864f9c77" />
<img width="1516" height="820" alt="image" src="https://github.com/user-attachments/assets/27df2953-97c8-4550-ae86-185cea9fcf24" />
<img width="1514" height="820" alt="image" src="https://github.com/user-attachments/assets/91508bcc-6407-4dc8-8a50-6f22bb56c12d" />
<img width="1502" height="821" alt="image" src="https://github.com/user-attachments/assets/5805ec50-47f0-4764-a7e5-c73bf91af9bd" />
<img width="1517" height="819" alt="image" src="https://github.com/user-attachments/assets/5213c7ae-e4e4-4474-b924-a74d3548e4c1" />
<img width="1516" height="818" alt="image" src="https://github.com/user-attachments/assets/7effc9f9-e8f2-4af4-b937-fec01f70f99f" />
<img width="1518" height="820" alt="image" src="https://github.com/user-attachments/assets/d9c6a2b0-5789-42b3-b972-0091dc57e437" />
<img width="1516" height="824" alt="image" src="https://github.com/user-attachments/assets/304d1ba5-2fb3-471e-9ae5-690ba7a3c693" />
<img width="1515" height="820" alt="image" src="https://github.com/user-attachments/assets/f1217267-93aa-4cc4-be47-a918b6ff2b1a" />
<img width="1515" height="823" alt="image" src="https://github.com/user-attachments/assets/79b21515-1ba0-4944-b209-57cd417910aa" />

Sub-task 2: Explore access to recent sessions
In the center of the landing page, there are cards representing your most recent sessions.

The largest card is your last session. Selecting the title of any session card takes you to that session.
Select View all sessions to go to the My sessions page.
Select Microsoft Copilot for Security, next to the home menu icon, to return to the landing page.



























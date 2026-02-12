Task 2: Apply Microsoft Defender for Office 365 preset security policies
In this task, you'll assign preset security policies for Exchange Online Protection (EOP) and Microsoft Defender for Office 365 in the Microsoft 365 security portal.

On WIN1 virtual machine as Admin with the password: Pa55w.rd.

Start the Microsoft Edge browser.

In the Microsoft Edge browser, go to the Microsoft Defender XDR portal at <https://security.microsoft.com>.

In the Sign in dialog box, copy, and paste in the tenant Email account for the admin username provided by your lab hosting provider admin@WWLx886851.onmicrosoft.com and then select Next.

In the Enter password dialog box, copy, and paste in the admin's tenant password provided by your lab hosting provider =]mz9(QCcd2%gT18pG0#HS:u9~+0D3zX and then select Sign in.

If you receive a message "The operation could not be completed. Please try again later. If the problem persists, contact Microsoft support." just click OK to continue.

If shown, close the Microsoft Defender XDR quick tour pop-up window. Hint: Later in this lab, you'll need to wait until the Defender workspace is provisioned, you can take this time to navigate through the guided tours to learn more about Microsoft Defender XDR.

From the navigation menu, expand the Email & Collaboration section, and select Policies & rules.

On the Policy & rules dashboard, select Threat policies.

On the Threat policies dashboard, select Preset Security Policies.

If you receive the message "Client Error - Error when getting bip rule" select OK to continue. The error is due to the hydration status of your tenant at Office 365 which is not enabled by default.

If you receive the message "Client Error - An error occurred when retrieving preset security policies. Please try again later." select OK to continue. Refresh your browser using Ctrl+F5.

On the Learn about preset security policies pop-out page, select Close.

Under Standard protection, select Manage protection settings. Hint: If you see this option grayed out, refresh your browser using Ctrl+F5.

In the Apply Exchange Online Protection section, select Specific recipients and under Domains start writing your tenant's domain name, select it, and then select Next.

Hint: Your tenant's domain name is the same name that you have for your admin account, it might be something like WWLx######.onmicrosoft.com. Notice that this configuration applies policies for anti-spam, outbound spam filter, anti-malware, anti-phishing.

In the Apply Defender for Office 365 protection section, apply the same configuration as the previous step and select Next. Notice that this configuration applies policies for anti-phishing, Safe Attachments, Safe Links.

In the Impersonation protection section, select Next four times (4x) to continue.

In the Policy mode section, make sure the Turn on the policy when finished radio button is selected, and then select Next.

Read the content under Review and confirm your changes and select Confirm to apply the changes and then select Done to finish.

If you receive the message "The URI 'https://outlook.office365.com/psws/service.svc/AntiPhishPolicy' is not valid for PUT operation. The URI must point to a single resource for PUT operations." just select OK and then select Cancel to return to the main page. You will see that Standard protection is on option enabled.

Under Strict protection, select Manage protection settings. Hint: Strict protection is found under "Email & Collaboration - Policies & rules - Threat policies - Preset security policies".

In the Apply Exchange Online Protection, select Specific recipients and under Groups start writing Leadership, select it, and then select Next. Notice that this configuration applies policies for anti-spam, outbound spam filter, anti-malware, anti-phishing.

In the Apply Defender for Office 365 protection section, apply the same configuration as the previous step and select Next. Notice that this configuration applies policies for anti-phishing, Safe Attachments, Safe Links.

In the Impersonation protection section, select Next four times (4x) to continue.

In the Policy mode section, make sure the Turn on the policy when finished radio button is selected, and then select Next.

Read the content under Review and confirm your changes and select Confirm to apply the changes and then select Done to finish.

If you receive the message "The URI 'https://outlook.office365.com/psws/service.svc/AntiPhishPolicy' is not valid for PUT operation. The URI must point to a single resource for PUT operations." just select OK and then select Cancel to return to the main page. You will see the Strict protection is on option enabled.

<img width="1912" height="963" alt="image" src="https://github.com/user-attachments/assets/99939e9b-3d9c-44d7-8d33-c66dbd8d8d3e" />
<img width="1532" height="846" alt="image" src="https://github.com/user-attachments/assets/32ada74c-7e29-4917-a3ae-d7eddf4c307f" />
<img width="1531" height="845" alt="image" src="https://github.com/user-attachments/assets/06043d5d-0552-4ca8-9705-28821c1eebe7" />
<img width="1523" height="840" alt="image" src="https://github.com/user-attachments/assets/6cda4588-7087-4411-b5b1-48829508a3cc" />
<img width="1529" height="844" alt="image" src="https://github.com/user-attachments/assets/92c05e1b-a8f4-44fc-9257-1ba66ab428dd" />
<img width="1530" height="841" alt="image" src="https://github.com/user-attachments/assets/fabbaa97-2cdd-43a5-a59d-2a473b2126f0" />
<img width="1533" height="840" alt="image" src="https://github.com/user-attachments/assets/3f2a3fb4-7c2f-4e8a-b3a5-e9358c6f1100" />
<img width="1530" height="841" alt="image" src="https://github.com/user-attachments/assets/b9ad9c26-e0a1-4f85-823a-46f87dc7d370" />
<img width="1527" height="842" alt="image" src="https://github.com/user-attachments/assets/68336718-2ff4-423c-bf58-a9888c96d616" />
<img width="1525" height="844" alt="image" src="https://github.com/user-attachments/assets/b513eb78-daf2-4cbc-9c0d-1d9897dbe866" />
<img width="1532" height="841" alt="image" src="https://github.com/user-attachments/assets/8032d977-6be0-4858-ad21-bbbb3483eab0" />
<img width="1528" height="842" alt="image" src="https://github.com/user-attachments/assets/702ffd24-628b-409b-9393-f7ef6c0f2452" />
<img width="1536" height="840" alt="image" src="https://github.com/user-attachments/assets/b9c61194-a7e3-4638-9b01-7d78dd04bcc6" />
<img width="1530" height="844" alt="image" src="https://github.com/user-attachments/assets/210c9c65-1201-4f2d-a57b-c9eb862fe51c" />
<img width="1530" height="841" alt="image" src="https://github.com/user-attachments/assets/a7579a07-1091-4e0f-b3ad-d28adda195d6" />
<img width="1527" height="842" alt="image" src="https://github.com/user-attachments/assets/ac52c1f8-e766-4ba4-b9fc-d9fb4469132c" />
<img width="1534" height="844" alt="image" src="https://github.com/user-attachments/assets/048306fa-bd70-4d34-a2f7-bd0b14fe0ef3" />

Task 3: Preparing the Microsoft Defender XDR workspace
At the Microsoft Defender portal Home screen, scroll down the navigation menu items to the Assets section, and select Devices.

The process to deploy the Defender XDR workspace should start and you should see messages saying loading and Initializing briefly displayed at the top of the page, and then you're going to see an image of a coffee mug and a message that reads: Hang on! We're preparing new spaces for your data and connecting them. It takes approximately 5 minutes to finish. Leave the page open and make sure it finishes since it's required for the next Lab.

Disregard pop-up error messages saying Some of your data cannot be retrieved. If the message "Hang on! We're preparing new spaces for your data and connecting them" does not appear, or the "Settings > Microsoft Defender XDR > Account" page opens, but you see the message Failed to load data storage location. Please try again later, select "Alert service settings" from the "General" menu.

When the new workspace initialization completes successfully, the Home portal page will display a Get your SIEM and XDR in one place banner. And, in Settings, the Microsoft Defender XDR General settings for Account, Email notifications, Preview Features, Alert service settings, Permissions and roles and Streaming API are now turned on.

<img width="1532" height="842" alt="image" src="https://github.com/user-attachments/assets/8def86c9-edd3-4d8d-acb1-b772ee97a8b4" />
<img width="1524" height="837" alt="image" src="https://github.com/user-attachments/assets/ca4fba6a-51f0-4c12-8c65-060dae9a928b" />
<img width="1532" height="845" alt="image" src="https://github.com/user-attachments/assets/71934d93-0d3a-4a4a-bb9a-b77b76b0dae7" />
<img width="1531" height="840" alt="image" src="https://github.com/user-attachments/assets/9e820054-8a25-4de3-a7b9-dca2d181c995" />










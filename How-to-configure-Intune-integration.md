**Please use official documentation**
https://learn.microsoft.com/en-us/graph/auth-register-app-v2


**Documentation below is outdated**

--------
## Register a new app to use Graph API


To register an app to use Graph API:

* Sign into the [Azure Portal](https://portal.azure.com/) using administrative credentials.
* As appropriate, you may use:
    * The tenant admin account.
    * A tenant user account with the **Users can register applications** setting enabled.
* From the menu, choose **Azure Active Directory > App Registrations**.

![](https://user-images.githubusercontent.com/622315/89224004-fd505d80-d594-11ea-84a0-9e94a6819d11.png)


* Either choose **New application registration** to create a new application or choose an existing application. (If you choose an existing application, skip the next step.)
* On the **Create** blade, specify the following:
    * A **Name** for the application (displayed when users sign in).
    * Set the **Application type** to  **Native**  and **Redirect URI** to **urn:ietf:wg:oauth:2.0:oob**.
![](https://user-images.githubusercontent.com/622315/89224117-2a047500-d595-11ea-892f-2ee491412638.png)


* From the application blade:
    * Note the **Application (client) ID** and **Directory (tenant) ID** values.

![](https://user-images.githubusercontent.com/622315/89224173-443e5300-d595-11ea-8ecc-6523ac136bc4.png)

    * Choose **API permissions -> Add permission**.
    * Choose **Microsoft Graph > Application permissions**. Permission scopes available to your application will be shown.

![](https://user-images.githubusercontent.com/622315/89224233-5a4c1380-d595-11ea-9f97-bdbf24075ac5.png)

Choose the permissions required for your app by placing a checkmark to the left of the following names: 

* **Read and write Microsoft Intune Device Configuration and Policies** (DeviceManagementConfiguration.ReadWrite.All)
* **Read and write Microsoft Intune apps** (DeviceManagementApps.ReadWrite.All)
* **Read and write Microsoft Intune devices** (DeviceManagementManagedDevices.ReadWrite.All)
* **Perform user-impacting remote actions on Microsoft Intune devices** (DeviceManagementManagedDevices.PrivilegedOperations.All)
* **Read and write Microsoft Intune configuration** (DeviceManagementServiceConfig.ReadWrite.All)

When finished, press the **Add permissions** button to save you changes.

Go to the **Certificates & Secrets** menu item and add a new client secret. Copy secret value - it will be needed to set up the integration on the MyServe portal.


## Setup Intune integration in the Myserve account


To get access to Intune features in the Myserve account:

1. Sign into The Myserve ([myserve.ca](https://myserve.ca), [myserve.co](https://myserve.co)) using administrative credentials.
2. From the menu, choose **Settings > MDM Configuration**.
3. In the MDM Integrations block choose **Microsoft Intune** and press the **Add** button.

![](https://user-images.githubusercontent.com/622315/89224400-a8611700-d595-11ea-9787-5e0fba4ccf0d.png)

* Enter **Application ID**, **Client Secret**, and **Tenant** value picked from the **Azure Portal**.
                                                          
![](https://user-images.githubusercontent.com/622315/89224475-c9c20300-d595-11ea-8a1b-6824ce144b84.png)

* Press the **Add** button.


Create a Device Manager
-----------------------

Open your **AirWatch Administration Console**
Go to **Accounts > Administrators > List View**
Press **Add** button and then **Add Admin**

  

![](https://user-images.githubusercontent.com/622315/89226611-794ca480-d599-11ea-9601-b2edfe396184.png)  

  

**Fill all required fields** in the **Add / Edit Admin** window:

  

![](https://user-images.githubusercontent.com/622315/89226624-7e115880-d599-11ea-961b-02a646b08186.png)  

  

Click on the **Roles** tab, and select the **Device Manager** role. Then press the **Save** button.

  

![](https://user-images.githubusercontent.com/622315/89226630-810c4900-d599-11ea-812d-586e88b02082.png)  

  

Turn on REST API
----------------

Navigate to **Groups & Settings > All Settings > Advanced > API > REST API** settings.

Select **Override** for **Current Settings**.

Select **Enabled** to **Enable API Access**.

Add New Service with **Admin** account type if it doesn’t exist.

Copy **API KEY** from the API Key text box.

Then click **Save**.

  

![](https://user-images.githubusercontent.com/622315/89226637-849fd000-d599-11ea-83c9-dee9b1cffba6.png)  

  

Enter credentials in MyServe
----------------------------

Sign in to your MyServe account (https://myserve.ca or https://myserve.co).

From the menu, choose **Settings > MDM Configuration**.

In the MDM Integrations block choose **VMware AirWatch**, and then press **Add** button.

  

![](https://user-images.githubusercontent.com/622315/89226643-879ac080-d599-11ea-9a83-3c1ef11abac5.png)  

  

Paste **API Key** copied from AirWatch Management Console, enter **Domain Name**, Device Manager's **Username** and **Password**.

  

Press **Add** button and then **Synchronize** button inside the **Manual Synchronization** panel.
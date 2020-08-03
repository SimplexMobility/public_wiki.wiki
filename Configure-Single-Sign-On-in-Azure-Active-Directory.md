Sign in to the Azure portal using your Azure Active Directory administrator account.

  

## 1\. Create an application

  

Go to **Azure Active Directory > Enterprise Applications > New application** and click **Non-gallery application** tile in the app gallery.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/03e48770-7776-4214-9873-14f4ef6fe1a2)  

  

After entering a **Name** for the application, click **Add** to create it.

  

## 2\. Configure users access

  

Open **Properties** section and set **User assignment required?** and **Visible to users?** sliders to **No**.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/128bcb8d-8683-420c-9f21-fbd373998866)  

  

Click **Save**.

  

## 3\. Configure single sign-on options

  

**Select a single sign-on mode**

  

Open the **Single sign-on** section. Click the SAML slide. **Single Sign-On with SAML** configuration page opens.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/3420e1d8-77c8-46d2-8dea-322770c908ac)  

  

### 3.1 Configure domain and URL
----------------------------

Click the pencil icon on the **Basic SAML Configuration card**.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/0727c410-3647-41ea-a49a-911df0e4fcbb)  

  

Fill in **Identifier (Entity ID)** field with a value that is unique across all applications in your tenant, for example 'myserve.co'.

Fill in the **Reply URL** field with a **Consume URL** found at MyServe integration settings (see step 4). URL should look like `https://SUBDOMAIN.myserve.ca/sso/saml/consume` (or `myserve.CO`).

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/e0f85db5-812e-42e0-ab74-c393947a432f)  

  

Click **Save**.

  

### 3.2 Configure user attributes


Click the pencil icon on a **User Attributes & Claims** card.

Edit **Name identifier value** by clicking pencil icon. For **Source attribute** select `user.email` from the dropdown and click **Save**.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/4f5db747-5f9b-4a8c-8559-d5993e0474a1)  

  

### 3.3 Review certificate settings and URLs

Note **Thumbprint, Login URL, Azure AD Identifier**, download **Certificate (Base 64)** for later use.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/29701a0d-7a1e-4319-b895-bf9877b25bcc)  

  

## 4\. Configure MyServe to use Azure Active Directory


Go to your MyServe account at myserve.co or myserve.ca and open **Settings > Integrations** page.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/dba584ff-de33-4cd6-b279-dbeb003fb39b)  

  

Click **Single Sign-On (SAML)** link to open the SAML integration settings page.

  

  

  

  

Fill in all the fields:

  

*   **Identifier** with **Identifier (Entity ID)** you got from the step 3.1.
    
*   **Issuer URL (metadata)** with **Azure AD Identifier** you got from the step 3.3.
    
*   **SAML 2.0 HTTP Endpoint** with **Login URL** you got from the step 3.3.
    
*   **X.509 Certificate** with the plain content of the certificate file downloaded from step 3.3. To get the content of the file open it in any text editor and copy-paste the entire text to the input.
    
*   **Fingerprint (SHA-1)** with **Thumbprint** you got from the step 3.3.

Note **Consume URL** and use it as a **Reply URL** needed at step 3.1.

Click **Update Saml** button to save settings.

  

## 5\. Test single sign-on

Go back to Azure AD application Single sign-on settings (see step 3). At the bottom of the page click **Test**.

 
![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/72e58e52-4f12-474e-b92f-abb6592a21fb)  

  

Click **Sign in as a current user**. You must have an existing MyServe user with the same email address as your current Azure user to perform this check.

  

![](https://www.evernote.com/shard/s507/sh/85e75cd6-1999-40a7-9b9b-e09440c9c3b9/e3545d012d3e35b3b138f22e50c008e8/res/93d93643-4304-42c5-8e63-891a1fe9b3bf)  

  

If everything set up properly you'll be redirected to the Azure SSO page and then to the homepage of the MyServe user.

If you see any error, then please check out the **Resolving errors** section on that page.

  

## 6\. Test single sign-on in your browser:

Go to your MyServe account at https://myserve.ca or https://myserve.co and open **Settings > Integrations** page.

Click **Single Sign-On (SAML)** link to open the SAML integration settings page.

Get **Init URL** from the bottom of the page. Open it in the new incognito tab of your browser. You will be redirected to the SSO login page.
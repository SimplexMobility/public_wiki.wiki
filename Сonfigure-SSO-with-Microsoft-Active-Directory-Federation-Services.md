Note: ADFS 2.0 on Windows Server 2008 r2 or ADFS 3.0 on Windows Server 2012 / 2012 r2)

SAML 2.0 single sign-on (SSO) supports integration with [Microsoft Active Directory Federation Services](https://technet.microsoft.com/en-us/library/hh831502.aspx) (ADFS) 3.0.

Requirements

*   A fully installed and configured ADFS service.
    
*   A server running Microsoft Server 2008r2 or 2012/2012r2
    
*   An SSL certificate to sign your ADFS login page and the thumbprint of that certificate
    

In this example we are using ADFS 2.0 on Windows Server 2008 R2. On Windows Server 2012 the steps will be the same except for the installation, because you install AD FS role via the server manager, not via the installation package as on Windows 2008 server r2.

Step 1. AD FS Management
------------------------

Login in to your AD FS server and launch the ADFS Management Console via the shortcut in Control Panel\\Administrative Tools.

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/758d5f8c-cab4-4b7b-bdc1-900e9b61d1f0)  

Step 2. Check AD FS settings
----------------------------

Right-click on Service and select Edit Federation Service Properties...

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/0bb7d76e-b7d2-4fe8-91e8-e6576bcbafbd)  

Confirm that the General settings match your DNS entries and certificate names. Make a note with the Federation Service Identifier, since that is used in the MyServe SAML 2.0 configuration settings.

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/25d1152a-6252-4ffb-b195-6740eedd5185)  

Step 3. Token-Signing certificate
---------------------------------

1.  Browse to the certificates.
    
2.  Right-click on the certificate and select View Certificate.
    
3.  Go to the Details tab.
    
4.  Find the Thumbprint field and copy the contents of this field to the Windows clipboard.
    

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/ba4f91f4-0601-4d39-a45b-44eb82e5eb3d)  

Step 4. MyServe Settings
------------------------

Go to your MyServe account at myserve.co or myserve.ca and open Settings > SSO SAML page.

Click Add Configuration > Blank Configuration link to create new blank configuration.

Fill in all the fields:

*   **IdP Entity ID** with **Federation Service Identifier**.
*   **IdP Endpoint URL** with **Login URL**.
*   **IdP Certificate's Fingerprint** with **Thumbprint** you got from the step 3.
   

![image](https://user-images.githubusercontent.com/264436/174086165-359c9657-60fa-4330-99ed-67ae796c66ad.png) 

Step 5. ADFS Relying Party Configuration
----------------------------------------

Go to the ADFS Management console and select Relying Party Trusts, right-click on it and select Add Relying Party Trust…

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/a3e32cff-8723-422e-8ef1-bfd0055aecab)  

Select Next On the Welcome Screen of the wizard, and on the Select Data Source step, select the last option: Enter data about the relying party manually.

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/57eeaa7c-a02b-491d-a5e2-c918d650c4c7)  

On the next screen, enter a Display name that you will recognize in the future. 

Next, select AD FS profile:

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/2badb58f-415f-4a32-b841-4369f067440d)  

Leave the default values:

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/ead227f4-0e51-4915-afec-af99ed910ef7)  

On the next screen, check the box labeled: Enable support for the SAML 2.0 WebSSO protocol.

Click Next. Add Relying party trust identifier: [https://riocan.myserve.ca/sso/saml/metadata](https://riocan.myserve.ca/sso/saml/metadata)

Choose Permit all users to access this relying party.

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/08bb339b-21af-4fdc-b394-6e0a0db9dab6)  

On the next step, just click Next.

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/bc1c9f5e-e4a1-4d68-b038-5467ab9432cc)  

On the final screen, check the box Open the Edit Claim Rules dialog and use the Close button to exit.

![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/071e3796-b4a5-45ee-a751-b66cec80741b)  

Step 6. Creating Claims Rules
-----------------------------

1.  Add the first rule
    
    ![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/22e27ba9-e9e5-4b23-b435-462033e95949)
    
2.  Select Send LDAP Attributes as Claims
    
    ![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/e65b38c6-ca9e-4889-98bc-6f501624016d)
    
3.  On the next screen, specify your Claim Rule, for Example "E-mail", using Active Directory as your attribute store, and do the following:
    

*   From the LDAP Attribute column, select E-Mail Addresses
    
*   From the Outgoing Claim Type, enter “email”
    
    ![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/b9318ea7-18c6-47e0-b60a-0eb058e0c6b8)
    
*   Click on Finish or OK to save the new rule
    

5.  After that, add the second rule and select Transform an Incoming Claim as the template
    
    ![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/6bd49365-2087-44ac-921d-07b69ffc6b4a)
    

*   Give your Claim Rule a title, for example, Transform Account Name
    
*   Select Windows account name as the Incoming Claim Type
    
*   Under Outgoing Claim Type, select Name ID
    
*   Under Outgoing Name ID Format, select Transient Identifier
    
*   Leave the default rule Pass through all claim values
    
      
    
    ![](https://www.evernote.com/shard/s507/sh/3feed355-959f-4765-bc80-66f49e017e49/7f28d2d24cf2be39/res/cfafc7ad-fbba-444d-85e7-ccb1c43ef566)
    

7.  Finally, click on OK to create the claim rule, and then OK again to finish creating rules.
    

*   Step 7. Logging
    

Go to your SSO login page: [https://riocan.myserve.ca/sso/saml/init](https://riocan.myserve.ca/sso/saml/init) and enter your credentials.
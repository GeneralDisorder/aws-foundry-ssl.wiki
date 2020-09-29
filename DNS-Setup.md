### On This Page
- [Changing Record Sets](#changing-record-sets)
  * [Amazon (Route 53)](#if-amazon-route-53-is-your-domain-registrar-please-note-the-following-and-continue-to-the-ssh-key-pair-instructions-page)
  * [Google](#google)
  * [NameCheap](#namecheap)
- [Generating Your API Key & Secret](#generating-your-api-key--secret)
  * [Amazon (Route53)](#amazon-route53)
  * [GoDaddy](#godaddy)
  * [Google](#google-1)
  * [NameCheap](#namecheap-1)


# Changing Record Sets
If you are using Google or NameCheap, you will need to manually add records to your DNS before generating your API Key & Secret. These are the manual steps which I referenced earlier. If you are using GoDaddy, move on to [Generating Your API Key & Secret](#godaddy)

## If Amazon (Route 53) is your domain registrar, please note the following and continue to the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) Instructions page.
If find yourself recreating your server, Route 53 sometimes will not properly tear down your DNS records when you delete the stack. Here is how to manually delete the records. If you're creating the server for the first time, move on to the SSH Key Pair Instructions.

1. Login to AWS.
2. Navigate to the Route 53 dashboard by searching **Route 53** in the **Services** dropdown.
3. On the left-hand side click **Hosted zones**.
4. You should see an entry with your domain name (e.g. example.com). Click the highlighted blue text of your domain name.
5. Depending on whether or not you want a webserver, you will want to delete different records (rows).<br />
DO NOT delete the ones labeled where **Type** is **NS** or **SOA**

    **If you have pre-existing content on your domain:**
    1. Locate the **Record Name** column and only delete the row with your subdomain (e.g. foundry.example.com). This will be an **A** record under the **Type** column.

    **If you used the template to create a website on your domain:**
    1. Locate the **Record Name** column and look for a row with your domain (e.g. example.com). There should be more than one. Only delete the one where **Type** is **A**.
    2. Locate the **Record Name** column and look for a row with  your subdomain (e.g. foundry.example.com). This will also be labelled as **A** under the **Type** column.


## Google
1. Login to Google if you haven't already
2. Visit https://domains.google.com/registrar/ to edit your records
3. Click "Manage" for your domain<br />
![Manage Records](https://i.imgur.com/tNxi2YM.png)
4. Click "DNS" <br />
![DNS](https://i.imgur.com/KdRWX94.png)
5. Add a Synthetic Record. Choose Dynamic DNS in the drop down, and enter your subdomain in the field. <br />
This subdomain will become the URL used to access foundry. In this example, the final URL would be **foundry.example.com**<br />
Copy this value into a text file and label it "Subdomain" for easy reference later.<br/>
![subdomain record](https://i.imgur.com/VT0Rxqq.png)
6. Add a Synthetic Record. Choose Dynamic DNS in the drop down, and enter **@** in the field. <br />
If you are already hosting content on your domain, you can skip this step.<br />
![@ record](https://i.imgur.com/ONh7SSH.png)
7. Add a custom resource record exactly like the image below. Change **example.com** to your own domain name.<br />
If you are already hosting content on your domain, you can skip this step.<br />
![www record](https://i.imgur.com/R6m6XZs.png)
8. Keep this page open and move on to the [API Key & Secret Instructions](#google-1) below.

## NameCheap
1. Login to NameCheap if you haven't already
2. From the Account drop menu in the top right, click "Dashboard" <br />
![Account](https://i.imgur.com/efBCqlI.png)
3. Click the house icon for your domain and choose "Advanced DNS"
![DNS](https://i.imgur.com/eo1yUCZ.png)

Depending on your planned setup, you will need to set the records differently. Read both option A and B to determine which scenario you are in, and follow the steps below
### **A.** You are creating a webserver (content domain and subdomain).<br />E.g. you would like for this server to make you a home page at **example.com**.
Follow these steps if you are starting from scratch and have just purchased your domain.

4. In the Host Record Section, create a CNAME record where "host" is www (highlighted in green)<br />
You can leave the values at 0.0.0.0<br /> 
![Final DNS Webserver](https://i.imgur.com/BMywR5N.png)<br />
5. Scroll down to the Dynamic DNS Section and add an A record for your subdomain (highlighted in blue)
6. Copy this value into a text file and label it "Subdomain" for easy reference later
7. Keep this page open and move to [API Key & Secret Instructions](#namecheap-1) below.

### **B.** You are **only** creating a subdomain for foundry and not a webserver<br /> E.g. you already have content on your domain hosted elsewhere.

4. Scroll down to the Dynamic DNS Section, and add an A record for your subdomain only<br /> 
You can leave the values at 0.0.0.0 <br /> 
![Final DNS Subdomain](https://i.imgur.com/DSZHhld.png)
5. Keep this page open and move to [API Key & Secret Instructions](#namecheap-1) below.

# Generating Your API Key & Secret
If at any point you change your API Key and Secret **after** deploying the server. Your server will no longer work as intended. This API Key and Secret allows AWS to communicate with your domain registrar to update its DNS settings automatically. **DO NOT TOUCH THESE AFTER DEPLOYMENT**.

## Amazon (Route53)
Route53 does not require an API Key or Secret. The template will take care of this, you can continue to the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) Instructions

## GoDaddy
1. Log in to GoDaddy if you haven't already.
2. Visit https://developer.godaddy.com/keys to generate an API key and secret. 
3. Click "Create New API Key". <br />
![Create New API Key](https://i.imgur.com/CX4ysM0.png)
4. **Switch the toggle to Production.** <br />
ote is intended for testing environments and API calls WILL NOT WORK if you choose this.
5. (Optional) Give the key a descriptive name. <br />
![Production](https://i.imgur.com/ghv9iFO.png)
6. Click Next.  
7. Copy the API key and secret somewhere safe, and do not share these keys with anyone.  <br /> 
**Note:** you will not be able to retrieve the secret again from GoDaddy once you close the page.
8. Continue to the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) Instructions.  

## Google
You must have manually created the records first before continuing with this section.

1. Navigate to the DNS management console
2. Expand the records to show the username and password for the Dynamic DNS records you created.
![Expanded DNS Records](https://i.imgur.com/4jLZ312.png)
3. Copy the Username and Password somewhere safe, and do not share these keys with anyone. <br />
**Note**: If you change the username and password after setting up foundry, your 
4. Continue to the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) Instructions. 

## NameCheap
1. Navigate to the Dynamic DNS management console
2. Scroll down to Dynamic DNS
3. Copy the "Dynamic DNS Password" somewhere safe, and do not share the key with anyone. <br />
![DDNS Password Namecheap](https://i.imgur.com/QqpMLQx.png)
4. Continue to the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) Instructions. 

[Back to Top](#On-This-Page)

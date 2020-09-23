### On This Page
- [Changing Record Sets](#changing-record-sets)
  * [Google](#google)
  * [NameCheap](#namecheap)
- [Generating Your API Key & Secret](#generating-your-api-key-&-secret)
  * [Amazon (Route53)](#amazon-route53)
  * [GoDaddy](#godaddy)
  * [Google](#google-1)
  * [NameCheap](#namecheap-1)

## If Amazon (Route53) is your domain registrar, you can skip this step and continue to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions page.

# Changing Record Sets
If you are using Google or NameCheap, you will need to manually add records to your DNS before generating your API Key & Secret. These are the manual steps which I referenced earlier. If you aren't using either, move on to [Generating Your API Key & Secret](#generating-your-api-key-&-secret)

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
2. From the Account drop menu in the top right, click "Domain List" <br />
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
## Amazon (Route53)
Route53 does not require an API Key or Secret. The template will take care of this, you can continue to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions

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
8. Continue to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions.  

## Google
You must have manually created the records first before continuing with this section.

1. Navigate to the DNS management console
2. Expand the records to show the username and password for the Dynamic DNS records you created.
![Expanded DNS Records](https://i.imgur.com/4jLZ312.png)
3. Copy the Username and Password somewhere safe, and do not share these keys with anyone. <br />
**Note**: If you change the username and password after setting up foundry, your 
4. Continue to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions. 

## NameCheap
1. Navigate to the Dynamic DNS management console
2. Scroll down to Dynamic DNS
3. Copy the "Dynamic DNS Password" somewhere safe, and do not share the key with anyone. <br />
![DDNS Password Namecheap](https://i.imgur.com/QqpMLQx.png)
4. Continue to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions. 

[Back to Top](# On This Page)

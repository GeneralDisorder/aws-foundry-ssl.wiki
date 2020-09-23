# Setup Prerequisites
You will need a few things handy to setup the AWS instance. I have additional information on some of the items below.
- Domain Registrar Credentials
- AWS Account
- Purchased Domain

# Purchasing Your Domain
 
I have provided support for 4 domain registrars at this time: Amazon, GoDaddy, NameCheap, and Google. 

If you don't currently own a domain, my top recommendation is GoDaddy and Amazon (Route53) strictly for ease of purchase and setup. Please note, NameCheap and Google will require **extra manual setup steps** since their API's do not currently offer the tools needed for complete automation. 

# Generating Your API Key & Secret
## Amazon (Route53)
Route53 does not require an API Key or Secret. The template will take care of this, you can continue to the CloudFormation Instructions

## GoDaddy
1. Log in to GoDaddy if you haven't already.
2. Visit https://developer.godaddy.com/keys to generate an API key and secret. 
3. Click "Create New API Key".
4. **Switch the toggle to Production.** <br />
ote is intended for testing environments and API calls WILL NOT WORK if you choose this.
5. (Optional) Give the key a descriptive name. You won't be able to change this afterwards. 
6. Click Next.  
7. Copy the API key and secret somewhere safe, and do not share these keys with anyone. 
<br />**Note:** you will not be able to retrieve the secret again from GoDaddy once you close the page.
8. Continue to the [AWS](#AWS) Instructions.   

## Google

## NameCheap
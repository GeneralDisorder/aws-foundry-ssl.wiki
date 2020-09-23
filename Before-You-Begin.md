# Setup Prerequisites
You will need a few things handy to setup the AWS instance. I have additional information on some of the items below.
- [Purchased Domain](#purchasing-your-domain)
- [AWS Account](#creating-an-aws-account)

# Purchasing Your Domain
 
I have provided support for 4 domain registrars at this time: Amazon, GoDaddy, NameCheap, and Google. 

If you don't currently own a domain, my top recommendation is Amazon (Route53) followed by GoDaddy strictly for ease of purchase and setup. Please note, NameCheap and Google will require **extra manual setup steps** since their API's do not currently offer the tools needed for complete automation. 

You will know the domain registration is complete when you receive a confirmation email.

- [Amazon (Route53)](#amazon--route53-)
- [GoDaddy](#godaddy)
- [Google](#google)
- [NameCheap](#namecheap)

## Amazon (Route53)
**Things to Note**
- Route53 charges a continuous cost for hosting on their site
- https://aws.amazon.com/route53/pricing/

**Instructions**
1. Login to [AWS](https://aws.amazon.com). Sign up for an account if you don't already have one.
2. From the AWS Management Console, search "Route 53" and select Route 53 from the results.
3. On the left-hand side, locate and click "Registered domains".
4. Click the the blue button "Register Domain".
5. Search for the domain you would like to purchase. <br />
Note: when searching for your domain, notice that you can change the top level domain (e.g. .com .org .ca) using the dropdown on the right of the search box.
6. When you have found an available domain name, click "Add to Cart" 
7. Click Continue and fill out your contact details for the domain registration
8. Read and accept the ToS and finish up the purchase

## GoDaddy
**Things to Note**
- Read GoDaddy pricing carefully, the promotional cost for the **first year** is ONLY if you buy 2+ year ownership

1. Login to [GoDaddy](https://godaddy.com). Sign up for an account if you don't already have one
2. From the home page, search for the domain you would like to purchase
3. When you have found an available domain name, click "Add to Cart"
4. Click "Checkout Now" in the top right corner
5. (Optional) Select "No Thanks" for Domain Ownership Protection. You will not need it for this deployment
6. Uncheck "Start your website for FREE" 
7. Click "Continue to Cart" <br />
Note: You do not need to "create an email address that matches your domain"
8. Fill out the form for the domain registration and finish up the purchase


## Google

## NameCheap

# Creating an AWS Account
Not much to it here! If you don't already have one, make an AWS account to host foundry.

If you're making a new account, you will have access to "free tier" for a year. Read up on them here https://aws.amazon.com/free.
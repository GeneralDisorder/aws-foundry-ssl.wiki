## Changing Regions
1. Log in to AWS, and in the top right-hand corner of the home page you should see a location. <br />
![Regions](https://i.imgur.com/D5ybA4L.jpg)
2. Click the dropdown. There are currently only 9 regions supported with this deployment so you need to select one of the following values
   - US East (N. Virginia) us-east-1
   - US East (Ohio) us-east-2
   - US West (N. California) us-west-1
   - US West (Oregon) us-west-2
   - Europe (Stockholm) eu-north-1*
   - Europe (Ireland) eu-west-1
   - Europe (Frankfurt) eu-central-1
   - South America (São Paulo) sa-east-1
   - Asia Pacific (Sydney) ap-southeast-2

   \* **eu-north-1: Make sure you select t3.micro in the deployment parameters or the stack creation will fail**<br/>Europe (Stockholm) eu-north-1 does not support t2.micro and thus, aws offers t3.micro for free tier usage.

3. Pick whichever you are closest to, but even if you are not super close to any of these regions it should still run perfectly fine. If there is demand for a specific region I can always add it later.

## Creating Key Pairs
The only manual step on the AWS side will be creating an SSH keypair. If you already have a keypair created you can skip to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions.
1. Login to AWS
2. From the AWS Management Console, search and select “EC2” from the “AWS Services” dropdown. <br />
![EC2](https://i.imgur.com/MVJCpvp.jpg)
2. On the left-hand side, locate and click the “Key Pairs” option.<br />
![Key Pairs](https://i.imgur.com/pdO2bcu.jpg)
3. In the upper right-hand corner of the “Key Pairs” menu click “Create key pair”.
4. Enter a name for the keypair.
5. Select pem or ppk <br />
If you don’t know what these are, choose pem as it can always be converted to ppk later very easily.
6. The keypair file should automatically download. Keep this file safe, and do not share it to anyone.

Continue on to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions.
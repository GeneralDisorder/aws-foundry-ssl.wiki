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
The only manual step on the AWS side will be creating an SSH keypair, if you already have a keypair created you can skip to the [CloudFormation](https://github.com/cat-box/aws-foundry-ssl/wiki/CloudFormation-Template-Deployment) Instructions.
1. Login to AWS, and then access the EC2 Dashboard. Search “EC2” from the home page and select EC2 from the results <br />
![EC2](https://i.imgur.com/MVJCpvp.jpg)
2. On the left-hand side locate and click the “Key Pairs” option.<br />
![Key Pairs](https://i.imgur.com/pdO2bcu.jpg)
3. In the upper right-hand corner of the “Key Pairs” menu click “Create key pair”.
4. Enter a name for the keypair.
5. Select pem or ppk (if you don’t know what these are you probably should choose pem as it can
always be converted to ppk later very easily.)
6. The keypair file should automatically download. Keep this file safe, and do not share it to anyone.

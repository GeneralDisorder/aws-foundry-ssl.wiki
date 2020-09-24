### On This Page
- [EC2 Instance IP](#ec2-instance-ip)
- [SFTP Client Setup](#sftp-client-setup)
  * [WinSCP](#winscp)
  * [Installation](#installation)
  * [Setup](#setup)
    + [(.pem) Key Pair Only](#-pem--key-pair-only)
    + [(.ppk) Key Pair](#-ppk--key-pair)
  * [Connecting](#connecting)
  * [FileZilla](#filezilla)

If you would like to transfer files between the foundry server and your computer, you will want to set up WinSCP or FileZilla. This provides an interface for file transfer without having to use command line.

# EC2 Instance IP
First, you will need to have your EC2 instance's IP handy. If you are using EIP, you will only have to do this once for the initial setup. If not, each time you would like to move files, you will have to get this value again.
1. Login to AWS.
2. Navigate to the EC2 dashboard by searching “EC2” in the “Services” dropdown.
3. On the left-hand side click “Instances”.
4. You should see a Running instance with the name “ FoundryServer”. To the right of this name you will find a column titled “Public IPv4 address”. Copy this value.

# SFTP Client Setup
I have provided instructions for both WinSCP and Filezilla. Either one will work. If you are new to SFTP programs, I recommend WinSCP for its user-friendly interface.

# WinSCP
## Installation
1. Download [WinSCP Installer](https://winscp.net/eng/download.php)
2. Run the Installer and leave everything on default
3. Launch WinSCP when finished

## Setup
1. Click **Advanced...** <br />
![Advanced](https://i.imgur.com/UcEFjpa.jpg)
2. In the left menu, click **Authentication** <br />
If you saved your AWS Key Pair in .ppk format, you can skip to the [next section](#(.ppk)-key-pair)

### (.pem) Key Pair Only
3. Click **Tools** <br />
![Tools](https://i.imgur.com/9UXAjWS.jpg)
4. Click **Generate New Key Pair with PuTTYgen...** <br />
![Generate New Key Pair with PuTTYgen...](https://i.imgur.com/kWpyrGS.jpg)
5. Click **Load** <br />
![Load Keys](https://i.imgur.com/egF5QC7.jpg)
6. In the bottom right corner, change to **All Files (*.*)** <br />
![All Files (*.*)](https://i.imgur.com/rd6BIOd.jpg)
7. Open the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) you generated from AWS and used during setup
8. If it successfully imported the key, click **OK** <br />
![Success Message](https://i.imgur.com/rMKlvWf.jpg)
9. (Optional) Enter a passphrase for the key
10. Click **Save Private Key** <br />
If you chose not to enter a passphrase, WinSCP will give a warning. Click **Yes**
11. Choose a place to save the key. I recommend keeping it together with your .pem file from Amazon
12. You now have a .ppk key pair! Close PuTTY Key Generator and return to WinSCP. 

### (.ppk) Key Pair
1. If there isn't already a path set, click the ellipses (**...**) to open the [SSH Key Pair](https://github.com/cat-box/aws-foundry-ssl/wiki/SSH-Key-Pair) you generated from AWS and used during setup
You'll notice that there's a path to the newly generated key now. If at any point in the future you move the key, make sure you update its location in WinSCP as well. <br />
![Key Path](https://i.imgur.com/lpoPNYW.jpg)
2. Click **OK**
3. Enter the following in the fields
```
File Protocol: SFTP
Host name: Enter the EC2 Instance IP
Port number: 22
User name: ec2-user
Password: Optional password from the private key generated from PuTTY Key Generator
```
4. Click **Save**
5. Enter `FoundryEC2` into the **Site name**. You can choose whether or not to save your password here. If you choose not to, you will have to enter the password each time you connect using WinSCP. <br />
![Save Session](https://i.imgur.com/rtwVDay.jpg)
6. Click **OK**. 

## Connecting
1. On the left, you will see your saved **FoundryEC2** session. 
2. Click on it, and click **Login**. <br />
![Login](https://i.imgur.com/Eo3xWH8.jpg)
3. Click **Yes**. <br />
![Warning](https://i.imgur.com/wFDRI2v.png)
4. Enter your passphrase if you chose one.
5. We're in! On the left, you will see your personal files from your computer. The right side will have the server's files.


# FileZilla
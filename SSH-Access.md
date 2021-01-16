# :warning: Advanced Users Only :warning:
If you are using this section, I expect that you are at the very least somewhat familiar with linux and it's basic components.

- [Port 22](#port-22)
- [Windows](#windows)
  * [Installation](#installation)
  * [Convert .pem to .ppk](#convert-pem-to-ppk)
  * [Setup](#setup)
- [Mac](#mac)

## Port 22
You will have to first open port 22 in the AWS security group. Please refer to [Opening Port 22](https://github.com/cat-box/aws-foundry-ssl/wiki/Transferring-Files#opening-port-22) for how to do so.

## EC2 Instance IP
You will also need your server's IP address. If you're unsure of how to find this, please refer to [EC2 Instance IP](https://github.com/cat-box/aws-foundry-ssl/wiki/Transferring-Files#ec2-instance-ip).

## Windows
The easiest way to SSH into your server via Windows is to use PuTTY. This is recommended by AWS and is my personal preference on Windows machines.

### Installation
1. Download the [PuTTY Installer](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). <br/>
More than likely you will want the 64-bit MSI installer, but if you are running a 32bit system, please install that one instead.
2. Run the Installer and leave everything on default.
3. Launch PuTTY when finished.

### Convert .pem to .ppk
You will need to convert your AWS key pair to .ppk format since PuTTY doesn't natively support .pem format. Good thing for us, PuTTY also includes a key converter tool.

1. Launch PuTTYgen
2. Click **Load**<br />
![Load Keys](https://i.imgur.com/egF5QC7.jpg)
3. In the bottom right corner, change to **All Files (\*.\*)**<br />
![All Files (\*.\*)](https://i.imgur.com/rd6BIOd.jpg)
4. Open the SSH Key Pair you generated from AWS and used during setup
5. You will see a PuTTYgen Notice if it successfully imported the key, click **OK**<br />
![Success Message](https://i.imgur.com/rMKlvWf.jpg)
6. Click **Save Private Key**<br />
7. It will warn you that a passphrase has not been assigned, click **Yes**
8. Choose a place to save the key. I recommend keeping it together with your .pem file from Amazon

You now have a .ppk key pair!

### Setup
1. Launch PuTTY
2. On the left, navigate to the **Auth** menu via Connection -> SSH -> Auth <br />
![Auth Settings](https://i.imgur.com/JJO14cu.png)
3. Click **Browse** and select the converted .ppk key<br />
![Browse AWS Key Pair](https://i.imgur.com/Toq72DC.png)
4. Navigate back to the **Session** menu
5. Enter the following in the fields
    ```
    Host Name (or IP address): ec2-user@<ec2 ip address here>           e.g. ec2-user@12.345.678.910
    Port: 22
    Connection type: SSH
    Saved Sessions: Foundry AWS
    ```
6. Click **Save**<br />
You will now be able to load your changed settings in without having to manually click through the steps above.
7. Click **Open** to connect to the ec2 instance.
8. Click **Yes**<br />
![Add Host Key](https://i.imgur.com/NgCR1Ej.png)

You should now be connected via SSH.

## Mac
Mac OS is a unix based system and already natively supports SSH.

1. Determine where your aws key pair file is and have it handy
2. Open the terminal application
3. Type the following into the terminal `ssh -i <path to aws key pair file here> ec2-user@<ip address here>`<br />
The resulting command should look similar to so: `ssh -i ~/awskeypair.pem ec2-user@12.345.678.910`
4. Type `yes` if prompted and hit the enter/return key
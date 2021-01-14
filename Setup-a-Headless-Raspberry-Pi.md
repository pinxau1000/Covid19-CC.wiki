This guide was made using a [Raspberry Pi 4 Model B](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) with [Raspbian Buster](https://www.raspberrypi.org/downloads/raspbian/) on a Windows 10 machine.

A headless Raspberry PI means that the keyboard and mouse are not used in order to configure the Raspberry.

## Contents:
- [Flashing the SD Card and Configs Before First Boot](#flashing-the-sd-card-and-configs-before-first-boot)
- [The First Boot](#the-first-boot)
- [Further Configuration of the SSH](#updated-further-configuration-of-the-ssh)
- [Configuration of the VNC](#configuration-of-the-vnc)

## Flashing the SD Card and Configs Before First Boot
1. Download the latest image of the desired OS. We will use raspbian in this tutorial. [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)
2. Flash the SD Card with the downloaded image. We use [Rufus](https://rufus.ie/) to do so.
   - Select the Device (SD Card), the Boot Selection (Image or Zip File) and press START.
3. __[OPTIONAL]__ Enable the SSH on the first boot by creating a file named "ssh" on the boot partition (the one that you just mounted on step 2). The file should not have any extension. More about it on [https://www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/).
4. __[OPTIONAL]__ Enable Wireless on first boot by creating a file "wpa_supplicant.conf" and opening it with a text editor. Write down the SSID and Password of your Wireless Access Point. If needed use this tool [https://www.wireshark.org/tools/wpa-psk.html](https://www.wireshark.org/tools/wpa-psk.html) from Wireshark to generate the encripted PSK. Use wikipedia [https://en.wikipedia.org/wiki/ISO_3166-1#Officially_assigned_code_elements](https://en.wikipedia.org/wiki/ISO_3166-1#Officially_assigned_code_elements) to find your 2 digits contry code and add it to the file.
``` shell
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert country code here>

network={
    ssid="testing"
    psk="testingPassword"
}
```
or
``` shell
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert country code here>

network={
    ssid="testing"
    #psk="testingPassword"
    psk=131e1e221f6e06e3911a2d11ff2fac9182665c004de85300f9cac208a6a80531
}
```
If you want to use more than one AP configuration see [this section](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) from Raspberry.

_If your Raspberry Pi doesn't have a wireless interface just plug it to the router using a ethernet cable._

5. Done now just insert the SD Card on the raspberry and turn it on!

## The First Boot
1. Find the Raspberry Pi local IP address. There are many ways to do this, you could go to your router page and see the IP4 of the connected devices or use a network mapping tool like [Nmap](https://nmap.org/) to see that.
2. After discover the Raspberry local IP you will need to establish a SSH connection to your raspberry. You can use a software like [PuTTY](https://www.putty.org/) or just use the windows command window CMD.
   - For PuTTY just type the Raspberry IP, select SSH and press Open.
   - On the CMD just type the command `ssh pi@<Raspberry Local IP>`
     - _If the SSH command is not recognized see if the OpenSSH Client is installed._
       - Go to `Settings → Apps → Apps & features → Optional features → Add feature` and click on OpenSSH Client
       - Or just type `start ms-settings:optionalfeature` on the CMD Window
       - Or even Windows+R and enter `ms-settings:optionalfeature`

3. Next you will be asked to enter the user and the password. The user is `pi` and the password is `raspberry`

4. You should now be connected via SSH to your Raspberry PI. Type the command `sudo raspi-config` and change the password and hostname of it. The hostname should be changed so that you can use it to establish a SSH connection in the future, to do so go to `Network Options → Hostname` and enter the desired Hostname.

You can also type `sudo nano /etc/hostname` edit the hostname and save it at the default location.

5. You may want to update and upgrade
``` shell
sudo apt-get update
sudo apt-get upgrade
```

## __[Updated]__ Further Configuration of the SSH
1. Generate the key pair on windows using the OpenSSH Client. Type `ssh-keygen` on the windows CMD.
2. You should be able to add the key pair using the commands `ssh-agent` and `ssh-add` but this didn't work so... Just give the name `id_rsa` (default) to the file and save it in the `C:\Users\<WINDOWS USERNAME>\.ssh` (default).
3. Copy the Public Key to the Raspberry.
   - Using a FTP Client:
     - Download a SFTP client like [FileZilla](https://filezilla-project.org/) or [WinSCP](https://winscp.net/). These software are a must have since they both have a user friendly GUI.
     - Drag and Drop the `id_rsa.pub` from your computer (`C:\Users\<WINDOWS USERNAME>\.ssh\id_rsa.pub`) to the Raspberry Pi `/home/pi/.ssh/`.
   - Or use the CMD:
     - Check if your raspberry pi has the folder `.ssh` exists under `~/.ssh/` with the command `ls ~/.ssh`. If the output is `ls: cannot access '/home/pi/.sss': No such file or directory` create the folder with `mkdir /.ssh`.
     - If you don't have anothers keys yet just just copy the key direcly to `~/.ssh/authorized_keys` using `scp .ssh/id_rsa.pub pi@porkupi:~/.ssh/authorized_keys`
     - If you have more keys already added just copy the key to the raspberry typing the command `scp <source> <destination>`, i.e. `scp .ssh/id_rsa.pub pi@porkupi:/home/pi/.ssh/id_rsa.pub`.
4. Add the public key to the `authorized_keys` (not needed if you copy the key direcly to this file in the step before).
   - Using Windows CMD type `ssh-copy-id pi@<hostname>`.
   - If the command above is not available login to your Raspberry Pi via SSH and concatenate the public key to the `authorized_keys` file with the command `cat /home/pi/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`.
5. Reboot your Raspberry and try to establish a SSH Session without credentials.
   - If you are using the PuTTY:
     - Open PuTTYgen click on `Load` select the file you just downloaded and then `Save private key` to generate a RSA key compatible with PuTTY.
     - Open PuTTY, go to `Connections → Data` then fill the Auto-login username field inserting your Raspberry Pi username. Go to `Connections → SSH → Auth` then under `Private key file for authentication` insert the path for the file that you PuTTYgen generated. Then on `Session` insert the `Host Name (or IP address)` of the Raspberry Pi and select the connection type `SSH`. On `Saved Sessions` insert a name to save this configuration and hit the `Save` button.
     - Try to connect. If everything went was planned there is no need to use the credentials.
     - If you wish to open a session with only one click create a PuTTY shortcut and on the `target` append ` -load <Session Name>`, it should look like this `"C:\Program Files\PuTTY\putty.exe" -load MyRaspberry`.
   - If you are using the CMD:
     - Typing `ssh pi@<hostname>` will auto connect.
     - Create a shortcut of the CMD.exe at an easy to access location. Right Mouse Button → New → Shortcut and type `C:\Windows\system32\cmd.exe /k ssh pi@<hostname>`. This way double click will auto connect to rapsberry pi.

## __[OUTDATED]__ Further configuration of the SSH
In order to access to the raspberry without the need to type the username and password we can set SSH keys.
The public SSH key must be the shared with the devices and the private should be kept in your machine.
There are many ways to create a RSA Key Pair, prehaps you can use PuTTYgen to generate this pair. I find to be easiest to create the pair on the raspberry and then downloading the private keys to my machine. The correct way is to generate this keys on your machine and then uploading them to the Raspberry, to do that go to __[Updated] Further configuration of the SSH__ section.

1. Login to your Raspberry Pi and type the command `ls ~/.ssh`.If you have the `id_rsa.pub` and/or the `id_dsa.pub` file you should go direcly to step 3.
2. If you don't have a Key Pair you should generate it using `ssh-keygen`.
3. Append the public key to the `authorized_keys` file using the command `ssh-copy-id <USERNAME>@<IP-ADDRESS>` (i.e. `ssh-copy-id pi@192.168.1.X`). If the `ssh-copy-id` can't be used you can use the following command to do the same `cat ~/.ssh/id_rsa.pub | ssh <USERNAME>@<IP-ADDRESS> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'`.
4. Now we need to copy the private key to our machine. I find easy to open the CMD on windows and type the command `scp <source> <destination>`, i.e. `scp pi@192.168.1.X:/home/pi/.ssh/id_rsa C:\Users\<WINDOWS USERNAME>\Downloads\`. This command will download the source file to the destination folder. Keep in mind the the IP `192.168.1.X` can be replaced by the `hostname`.
5. Try to establish a SSH session without creadentials.
   - Using PuTTY:
     - Open PuTTYgen click on `Load` select the file you just downloaded and then `Save private key` to generate a RSA key compatible with PuTTY.
     - Open PuTTY, go to `Connections → Data` then fill the Auto-login username field inserting your Raspberry Pi username. Go to `Connections → SSH → Auth` then under `Private key file for authentication` insert the path for the file that you PuTTYgen generated. Then on `Session` insert the `Host Name (or IP address)` of the Raspberry Pi and select the connection type `SSH`. On `Saved Sessions` insert a name to save this configuration and hit the `Save` button.
     - Try to connect. If everything went was planned there is no need to use the credentials.
     - If you wish to open a session with only one click create a PuTTY shortcut and on the `target` append ` -load <Session Name>`, it should look like this `"C:\Program Files\PuTTY\putty.exe" -load MyRaspberry`.  
   - Using CMD:
     - Just copy paste the key file in the the folder `C:\Users\<WINDOWS USERNAME>\.ssh`.
     - Open CMD and start a SSH session `ssh <user>@<hostname>`.
6. For improved security delete the `id_rsa` file. Also you may want to look at this file `/etc/ssh/sshd_config` and disable/enable some settings mainly:
``` shell
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM no
```

## Instaling Desktop (If needed)
If you install Raspbian Buster Lite without Desktop and you want to use VNC you will need to install the desktop software.
This topic is a quick guide without going to detail or another options based on [this guide](https://www.raspberrypi.org/forums/viewtopic.php?t=133691).

1. Install Xorg `sudo apt-get install --no-install-recommends xserver-xorg`
2. Instal Xinit `sudo apt-get install --no-install-recommends xinit`
3. Install Raspberry Pi Desktop (RPD) GUI `sudo apt-get install raspberrypi-ui-mods`
## Configuration of the VNC (LAN connection)
1. Install VNC in raspberry.
``` shell
sudo apt update
sudo apt install realvnc-vnc-server
```
or if you plan to use raspi to VNC other machine...
``` shell
sudo apt update
sudo apt install realvnc-vnc-server realvnc-vnc-viewer
```
2. Enable VNC using `sudo raspi-config` then go to `Interfacing Options → VNC → Yes`.
3. Install [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) on you machine.
4. Open VNC Viewer and insert the Raspberry Pi Hostname.
5. With you get a black screen with the message `Cannot current show the desktop` go to the Raspberry Configs with `sudo raspi-config` and change the resolution to a not default one(I changed to a highter one) `Advanced Options → Resolution`. Also change the boot mode to `Desktop` or `Desktop Autologin` on `sudo raspi-config` and `Boot Options → Desktop / CLI`.

## Further Configuration of the VNC (Cloud & Direct Connection)
1. [Create a RealVNC account](https://manage.realvnc.com/) if you don't have one already.
2. Open VNC Viewer and login to your VNC account.
3. On VNC Viewer connect to raspberry pi using your local ip or the hostname of the raspiberry just like you did in the topic before.
4. Once on raspberry open the terminal `CTRL + ALT + T` and type the command `vnclicensewiz`.
5. Follow the steps and login to you account.
6. On VNC Viewer now should be a tab with your team's name and your devices bellow it.
7. You now should be able to establish a connection with your raspberry pi across diferent local networks.

## Commands
`sudo raspi-config`

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get dist-upgrade`

`sudo apt-get clean`

`man <command>`

`cat <file_path_1> [file_path_2] [file_path_N]`

`cat > <new_file>` `CTRL+D` to end typing

`cat <file_path_1> > <new_file>`

`cat <file_path_1> >> <new_file>`

`ls <path> <options>`

`chmod`

`chown`

`curl ifconfig.me` shows public ip

`mkdir`

`rm`

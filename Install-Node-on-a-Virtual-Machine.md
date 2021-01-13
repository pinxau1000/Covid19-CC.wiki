In this tutorial a virtual machine running [Debian](https://www.debian.org/) is created in order to run [Node.JS](https://nodejs.org/) on a separate environment. If you will run [Node.JS](https://nodejs.org/) on your base system skip this tutorial.

## Gather the Required Elements 
You have can create a virtual machine using the way you like the most. We will use Vagrant to do so.
1. Download and Install [Vagrant](https://www.vagrantup.com/)
2. Download and Install a virtualization software. You should choose one from the [providers that Vagrant supports](https://www.vagrantup.com/docs/providers). We will use [VirtualBox](https://www.virtualbox.org/).

## Create a Virtual Machine 
1. Open a terminal on the folder that you want to share between the virtual machine and the host machine. All items in this folder will be synced between virtual machine and host machine by default.
2. Choose a virtual system (Box) from the [ones available](https://app.vagrantup.com/boxes/search) to install on your virtual machine. We suggest to use a [official system](https://app.vagrantup.com/bento) from the HashiCorp. We will install [Debian 10.7](https://app.vagrantup.com/bento/boxes/debian-10.7).
3. Run the command `vagrant init bento/debian-10.7` to install the Debian 10.7 on you virtual machine. You can install other boxes by specifying it on the `init` command or in the `Vagrantfile`, see the box documentation for more details.
4. If you want to enable the access of host to access the virtual machine with a specific IP then edit `Vagrantfile` and uncomment or add the following `
  config.vm.network "private_network", ip: "192.168.33.10"`. Note that this line should be placed between `Vagrant.configure("2") do |config|
` and `end`. You can use other IP by replacing "192.168.33.10" by "YOUR_IP".
5. Start the virtual machine with the command `vagrant up`.
6. Start a SSH session with the command `vagrant ssh`.
7. To exit and shutdown the machine run `exit` and `vagrant halt`.

## Install [Node.JS](https://nodejs.org/)
1. To install [Node.JS](https://nodejs.org/) on Debian run the following commands as `root`. Use `sudo`, `su`, or login as `root` to ensure the proper installation.
```
sudo su
curl -sL https://deb.nodesource.com/setup_lts.x | bash -
apt-get install -y nodejs
```
Run ```exit``` to exit root.

2. Verify the installation with `node -v && npm -v`

### Done :ok_hand:


### Install Vagrant, VirtualBox, and USB extension
Make sure you have the latest version of [Vagrant](https://www.vagrantup.com/downloads.html) and
[VirtualBox 5.x](https://www.virtualbox.org/wiki/Downloads) installed.

In addition you will need the VirtualBox extension pack to provide USB device passthrough support for flashing.  [Download the appropriate extension pack](https://www.virtualbox.org/wiki/Downloads) for your version of VirtualBox.  

On Windows double click the downloaded .vbox-extpack file to install.  You will also want to install the [STLink USB driver](http://www.st.com/web/en/catalog/tools/PF260219) if you are using the STLink programmer. 

On Linux or Mac OSX install it using the VBoxManage command by navigating to the location of the
downloaded file and running:

    VBoxManage extpack install <ext pack filename>

For example if the file is called Oracle_VM_VirtualBox_Extension_Pack-5.0.0-101573.vbox-extpack then run:

    VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-5.0.0-101573.vbox-extpack

Finally if you are running a Linux operating system you will want to add your user to the `vboxusers` group
so that the virtual machine can access your USB devices.  Run the following command:

    sudo usermod -a -G vboxusers $USER

Then **log out and log back in** to make sure the group change takes effect.

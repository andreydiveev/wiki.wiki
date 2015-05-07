Java

    # sudo apt-get install default-jre
    # sudo apt-get install default-jdk

If necessary
 
    # sudo apt-get install openjdk-7-jre
    # sudo apt-get install openjdk-7-jre

Numlock

    sudo apt-get install numlockx
    sudo gedit /etc/lightdm/lightdm.conf

Paste to bottom

    greeter-setup-script=/usr/bin/numlockx on

VMware EasyInstaller 

http://stackoverflow.com/questions/10740243/ubuntu-intallation-is-stuck-at-vmware-tools-installation

    sudo mv /etc/issue.backup /etc/issue
    sudo mv /etc/rc.local.backup /etc/rc.local
    sudo mv /opt/vmware-tools-installer/lightdm.conf /etc/init
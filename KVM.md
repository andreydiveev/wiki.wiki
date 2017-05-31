Install KVM 

    # aptitude install qemu-kvm libvirt-bin

Qemu XML directory

    # ls -la /etc/libvirt/qemu/

Fix MAC-address issue after storage migrating

    # rm /etc/udev/rules.d/70-persistent-net.rules

KVM to VMware

    # qemu-img convert /dev/vg0/myvm -O vmdk myvm.vmdk    

**VMware to KVM**

    # tar -tf myvm.ova
    # tar xvf myvm.ova
    # file myvm*
    # qemu-img -h |tail -n1
    # qemu-img convert -O qcow2 myvm.vmdk myvm.qcow2

QEMU. Supported formats

    # qemu-img -h | tail -n1

tcpdump

    # apt-get install tcpdump

Setup bridge for VM

    <interface type='bridge'>
      <mac address='52:54:00:43:01:68'/>
      <source bridge='vmbr0'/>
      <model type='virtio'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>

Install (Debain 7)

    # aptitude install qemu-kvm libvirt-bin

LVM info (Logical Volume Manager)

    # lvs

Creating file system (e.g. for /home/)

    # mkfs.ext4 /dev/vg0/home

VM migration to another host:

    Create the logical volume on the target. It should be the same size as the source volume.
    Run nc -l 1234 | dd of=/dev/<vgname>/<lvname> on the target host. This tells netcat to listen on the network port and pipe everything to the logical volume.
    Shutdown the source machine cleanly to write everything to disk.
    Run dd if=/dev/<vgname>/<lvname> | nc <targetip> 1234 on the source host. This tells netcat to pipe everything over the network to the target host.
    Go fetch a cup of coffee. This takes a few minutes depending on your volume size and network speed.
    Copy the xml definitions from /etc/libvirt/qemu/ from the source to the target.
    Edit the storage portion of the xml file and any other necessary bits such as network bridge name if they are different.
    Reload libvirt on the target to read the xml. An /etc/init.d/libvirt-bin reload should do the trick (or systemctl restart libvirtd for distributions that use systemd)
    Start-up the machine on the target host.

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
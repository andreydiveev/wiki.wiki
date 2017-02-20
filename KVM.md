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
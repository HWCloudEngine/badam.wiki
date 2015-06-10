1. Install openswan, if your os is ubuntu, you can do the follow cmd:
    ```shell 
    sudo apt-get install openswan
    ```

2. Make the host ip forword enable, change the value as the follows in /etc/sysctl.conf:
    ```config
    # Uncomment the next two lines to enable Spoof protection (reverse-path filter)
    # Turn on Source Address Verification in all interfaces to
    # prevent some spoofing attacks
    net.ipv4.conf.default.rp_filter=0
    net.ipv4.conf.all.rp_filter=0

    # Uncomment the next line to enable packet forwarding for IPv4
    net.ipv4.ip_forward=1
    ```
3. 从[这里](https://github.com/Hybrid-Cloud/badam/tree/master/hybrid_cloud_config/vcloud)下载文件vmwareapi.filters，copy到目录`/etc/nova/rootwrap.d/`:
    
    ```shell
    cp  vmwareapi.filters  /etc/nova/rootwrap.d/
    ```
1. Install openswan, if your os is ubuntu, you can do the follow cmd:
    ```shell 
    sudo apt-get install openswan
    ```

2. Make the host ip forword enable, change the value as the follows in /etc/sysctl.conf:
    ```config
    [vcenter]
    vcenter_host_ip=162.3.110.101    # vcenter server ip
    vcenter_host_username=root
    vcenter_host_password=********
    ```
2. 从[这里](https://github.com/Hybrid-Cloud/badam/tree/master/hybrid_cloud_config/vcloud)下载文件vmwareapi.filters，copy到目录`/etc/nova/rootwrap.d/`:
    
    ```shell
    cp  vmwareapi.filters  /etc/nova/rootwrap.d/
    ```
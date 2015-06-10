Step1: 配置被级联层vcloud
---
1. 配置nova.conf（对于FS产品，需要修改json）。
    1）修改compute_driver
	```config 
    compute_driver = vcloudapi.VMwareVcloudDriver
    ```
    
    2) Add section `[vcloud]` as follow:
    ```config
    [vcloud]
	vcloud_node_name=vcloud_node_01 #随便起个名字
	vcloud_host_ip=162.3.110.90    # 前述vcloud ip
	vcloud_host_username=user_01   # 前述用户名
	vcloud_host_password=iampassword # 前述密码
	vcloud_org=vorg_hybrid_cloud     # 前述vOrg名字
	vcloud_vdc=vdc_01      #v前述vDC名字
	vcloud_conversion_dir=/opt/HUAWEI/image
	
    vcloud_ovs_ethport=eth1          #compute node trunk port
    vcloud_dvs_name=dvSwitch          #orgvdc network pool linked dvswitch
	
	# the rule to name vcloud VMs, 
	# valid options: openstack_vm_id, openstack_vm_name, cascaded_openstack_rule
	vcloud_vm_naming_rule = cascaded_openstack_rule
	
	# map nova flavor name to vcloud vm specification id.
	vcloud_flavor_map = m1.tiny:1, m1.small:2, m1.medium:3, m1.large:4, m1.xlarge:5
	```
	
	3) Add section `[vcenter]` as follow:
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
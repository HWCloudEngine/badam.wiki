How to Deploy vCloud Driver
=========

Step1: Prepare vCloud vDC
---
vcenter和vcloud详细安装过程见文档：[Hybrid Cloud Environment Setup Guide.doc](https://github.com/Hybrid-Cloud/badam/blob/master/docs/03.version_docs/01.guids/Hybrid%20Cloud%20Environment%20Setup%20Guide.doc)。

主要步骤如下:

1. 安装vcenter。ip: `162.3.110.101`， username: `root`， password: `*****`
2. 配置vcenter网络，dvswitch等。
3. 安装vlcoud。ip: `162.3.110.90`
4. 登录vcloud控制页面， `https://162.3.110.90/cloud/`
5. 创建一个user `user_01`, 密码`iampassword`
6. 创建一个虚拟组织 `vorg_hybrid_cloud`
7. 在上述组织中创建一个vDC `vdc_01`
8. 创建vcloud网络

如何通过创建的用户登录并管理组织：
步骤
1
在浏览器中，键入组织的 URL，并按 Enter。
例如，键入 https://cloud.example.com/cloud/org/myOrg。
2
键入用户名和密码，并单击登录。

Step2： 在被级联层安装依赖
---
1. 从 github [点我](https://github.com/Hybrid-Cloud/badam/tree/master/hybrid_cloud_deps/vcloud) 上下载vcloud依赖包
2. 根据 [readme](https://github.com/Hybrid-Cloud/badam/blob/master/hybrid_cloud_deps/vcloud/readme) 安装依赖包。


Step3: 安装vlcoud driver到被级联层(如果打了fs_patches_of_hybrid_cloud\cherry_for_B038\nova_cascaded补丁，就已经安装driver，就不用执行以下步骤了。)
补丁获取路径：https://github.com/Hybrid-Cloud/badam/tree/master/fs_patches_of_hybrid_cloud/cherry_for_B038
---
1. 从 [github](todo) 下载代码
2. **安装nova driver:**  拷贝nova driver文件夹`/nova/virt/vcloudapi`到目录`/usr/lib64/python2.6/site-packages/nova/virt`下
3. **安装cinder driver:** 拷贝cinder driver文件夹`/cinder/volume/drivers/vcloud`到目录`usr/lib64/python2.6/site-packages/cinder/volume/drivers`下

Step4: 配置被级联层vcloud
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

3. 从[这里](https://github.com/Hybrid-Cloud/badam/tree/master/hybrid_cloud_config/vcloud/vmx)下载所有base-*.vmx文件，copy到镜像转换目录 `/opt/HUAWEI/image`（/etc/nova-compute.conf中vcloud_conversion_dir字段配置）下
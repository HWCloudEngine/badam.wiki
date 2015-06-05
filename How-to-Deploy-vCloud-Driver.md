How to Deploy vCloud Driver
=========

Step1: Prepare vCloud vDC
---
1. 安装vlcoud。 记录ip`162.3.110.90`
2. 登录vcloud控制页面， `https://162.3.110.90/cloud/`
3. 创建一个user `user_01`, 密码`iampassword`
3. 创建一个虚拟组织 `vorg_hybrid_cloud`
4. 在上述组织中创建一个vDC `vdc_01`
5. 创建网络(todo: wangjun)： 
  1)


Step2： 在级联层安装依赖
---
1. 从 github [点我](https://github.com/Hybrid-Cloud/badam/tree/master/hybrid_cloud_deps/vcloud) 上下载vcloud依赖包
2. 根据 [readme](https://github.com/Hybrid-Cloud/badam/blob/master/hybrid_cloud_deps/vcloud/readme) 安装依赖包。


Step3: 安装vlcoud driver到级联层
---
1. 从 [github](todo) 下载代码
2. **安装nova driver:**  拷贝nova driver文件夹`/nova/virt/vcloudapi`到目录`/usr/lib64/python2.6/site-packages/nova/virt`下
3. **安装cinder driver:** 拷贝cinder driver文件夹`/cinder/volume/drivers/vcloud`到目录`usr/lib64/python2.6/site-packages/cinder/volume/drivers`下

Step3: 配置级联层vcloud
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
	
    vcloud_ovs_ethport=eth1          #compute node trunk port
    vcloud_dvs_name=dvSwitch          #orgvdc network pool linked dvswitch
	
	# the rule to name vcloud VMs, 
	# valid options: openstack_vm_id, openstack_vm_name, cascaded_openstack_rule
	vcloud_vm_naming_rule = cascaded_openstack_rule
	
	# map nova flavor name to vcloud vm specification id.
	vcloud_flavor_map = m1.tiny:1, m1.small:2, m1.medium:3, m1.large:4, m1.xlarge:5
	```

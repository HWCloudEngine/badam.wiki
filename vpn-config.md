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

3. Add ipsec config dir to /etc/ipsec.conf file:
  ```config
  # Add connections here
  include /etc/ipsec.d/ipsec.*.conf
  ```
  
   Change the protostack to 'netkey' in /etc/ipsec.conf file:
   ```config
   # which IPsec stack to use. auto will try netkey, then klips then mast
   protostack=netkey
   ```

   Add conn config to /etc/ipsec.d/ipsec.local.config file:
  ```config
  conn aws-tunnel
        type=tunnel
        authby=secret
        # left subnet ip
        left=192.168.0.1
        # left subnet cidr
        leftsubnet=192.168.0.0/16
        # left nat ip
        leftid=7.7.7.7
        leftnexthop=%defaultroute
        # right subnet ip
        right=172.31.31.1
        # right nat ip
        rightid=6.6.6.6
        # right subnet cidr
        rightsubnet=172.31.32.0/20
        rightnexthop=%defaultroute
        pfs=yes
        auto=add
  ```

4. Add PSK pair in /etc/ipsec.secrets file:
   ```config
   7.7.7.7 6.6.6.6: PSK "AdsKDDssdfasdfasdfasdfasdf"
   ```

5. Restart ipsec, run the cmd:
  ```shell 
  service ipsec restart
  ```

6. when you finish the config of the vpn1 and vpn2, you can start the connection, run the below cmds in vpn1 (replace the 'aws-tunnel' to actual you defined in ipsec.local.conf)
  ```shell 
  ipsec auto --up aws-tunnel
  ```
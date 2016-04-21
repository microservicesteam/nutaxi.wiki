This just enumerating the steps so far, later on I might write an actual guide:

Goal:
* Have a five-node-riak setup running
Sub-goals:
* Riak nodes are reachable from multiple hosts (local, and from anywhere through http)

TL;DR: http://docs.basho.com/riak/2.1.3/installing/amazon-web-services/

Riak does not run on windows and since vmbox eats all them RAM we go for amazon aws cloud service:
* Zoli promised to write a detailed guide how to shoot up an amazon aws instance so lets start from the fact that you have one.
* Go enable the ports on the ec2 instance: In your console go NETWORK & SECURITY/ Security groups/ choose your named group/Edit/ add Custom TCP Rule/tcp/0-65000/my ip
* Copy / install riak on the instance:
  * You can find riak kv distros at http://docs.basho.com/riak/latest/downloads/
  * EC2 is a Red Hat enterprise edition (CentOs) so you grab http://s3.amazonaws.com/downloads.basho.com/riak/2.1/2.1.3/rhel/7/riak-2.1.3-1.el7.centos.x86_64.rpm
  * You can use ssh or winscp to copy or just download from bash
  * command for install rpm -Uvh filename
* To reach riak node remotely you need to add this to your riak config file (located at etc/riak/riak.conf) : "listener.http.external = x.x.x.x:8098" where x.x.x.x = your private ec2 instance ip (can be found on your instance description)

* To add port to iptables:
  * sudo iptables -I INPUT 1 -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --dport 8098 -m state --state New -j ACCEPT
  * sudo iptables -I OUTPUT 1 -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --dport 8098 -m state --state New -j ACCEPT
 * sudo /sbin/service iptables save

* To install nodejs->npm->http-server:
  * sudo yum install epel-release
  * sudo yum install nodejs npm --enablerepo=epel
  * sudo npm install http-server
 * then you can just command "hs" and it will create a static server serving the current directory (recursively)

How to set up the cluster (there is no app.config in riak 2.x an up): https://docs.basho.com/riak/kv/2.0.2/using/running-a-cluster/
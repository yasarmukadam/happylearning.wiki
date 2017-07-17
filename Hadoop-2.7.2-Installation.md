# Connect To the DataCenter with Public Key or Private in case of windows through Putty.

ssh -i Downloads/file.pem ubuntu@public_dns_address

# Copy public key on to the DataCenter main server

sudo apt-get update && sudo apt-get dist-upgrade -y && sudo reboot

scp -i /home/cloudage/jinga.pem ~/jinga.pem ubuntu@ec2-52-66-138-12.ap-south-1.compute.amazonaws.com:~/.ssh
pscp -i  jinga.ppk jinga.pem ubuntu@public_ip:/home/ubuntu/.ssh

sudo -i -- will change the default user ubuntu to root
passwd
exit

# Create a Hadoop user for accessing HDFS

sudo addgroup ubuntu
sudo adduser --ingroup ubuntu ubuntu
sudo adduser ubuntu sudo
sudo su ubuntu

# Install Java 8

sudo apt-get install -y python-software-properties debconf-utils
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt-get update
echo "oracle-java8-installer shared/accepted-oracle-license-v1-1 select true" | sudo debconf-set-selections
sudo apt-get install -y oracle-java8-installer

# Install Hadoop

wget http://apache.mirrors.tds.net/hadoop/common/hadoop-2.7.2/hadoop-2.7.2.tar.gz -P ~/Downloads
sudo tar zxvf ~/Downloads/hadoop-* -C /usr/local
sudo mv /usr/local/hadoop-* /usr/local/hadoop

# Set Enviornment Variable

readlink -f $(which java)

cat >>$HOME/.bashrc <<EOL
# -- HADOOP ENVIRONMENT VARIABLES START -- #
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
export HADOOP_HOME=/usr/local/hadoop
export PATH=\$PATH:\$HADOOP_HOME/bin
export PATH=\$PATH:\$HADOOP_HOME/sbin
export PATH=\$PATH:/usr/local/hadoop/bin/
export HADOOP_MAPRED_HOME=\$HADOOP_HOME
export HADOOP_COMMON_HOME=\$HADOOP_HOME
export HADOOP_HDFS_HOME=\$HADOOP_HOME
export YARN_HOME=\$HADOOP_HOME
export HADOOP_CONF_DIR=/usr/local/hadoop/etc/hadoop
export PDSH_RCMD_TYPE=ssh
# -- HADOOP ENVIRONMENT VARIABLES END -- #
EOL

 exec bash

sudo chown -R ubuntu:ubuntu /usr/local/hadoop
                                   
#Update hadoop-env.sh

sudo su -c 'echo export JAVA_HOME=/usr/lib/jvm/java-8-oracle >> /usr/local/hadoop/etc/hadoop/hadoop-env.sh'

sudo su -c 'echo export HADOOP_LOG_DIR=/var/log/hadoop/ >> /usr/local/hadoop/etc/hadoop/hadoop-env.sh'

sudo mkdir /var/log/hadoop/

sudo chown ubuntu:ubuntu -R /var/log/hadoop

# Disable SELINUX 
sudo apt-get install selinux-utils

setenforce 0

cat /etc/selinux/config

SELINUX=disabled
SELINUXTYPE=targeted
SETLOCALDEFS=0


#Disable IPV6 

cat /proc/sys/net/ipv6/conf/all/disable_ipv6

sudo sysctl -p

sudo su -c 'cat >>/etc/sysctl.conf <<EOL
net.ipv6.conf.all.disable_ipv6 =1
net.ipv6.conf.default.disable_ipv6 =1
net.ipv6.conf.lo.disable_ipv6 =1
EOL'

#Disable FireWall iptables

sudo iptables -L -n -v 

sudo iptables-save > firewall.rules 

The Uncomplicated Firewall or ufw is the configuration tool for iptables that comes by default on Ubuntu

sudo ufw status verbose 

sudo ufw status verbose

#Disabling Transparent Hugepage Compaction

#Red Hat/CentOS: /sys/kernel/mm/redhat_transparent_hugepage/defrag

#Ubuntu/Debian, OEL, SLES: /sys/kernel/mm/transparent_hugepage/defrag

cat /sys/kernel/mm/transparent_hugepage/defrag

sudo su -c 'cat >>/etc/rc.local <<EOL
if test -f /sys/kernel/mm/transparent_hugepage/enabled; then
  echo never > /sys/kernel/mm/transparent_hugepage/enabled
fi
if test -f /sys/kernel/mm/transparent_hugepage/defrag; then
   echo never > /sys/kernel/mm/transparent_hugepage/defrag 
fi
exit 0
EOL'

sudo -i

source /etc/rc.local

# Set Swappiness

sudo sysctl -a | grep vm.swappiness

sudo su -c 'cat >>/etc/sysctl.conf <<EOL
'vm.swappiness=0'
EOL'

sudo sysctl -p

# Configure NTP 

timedatectl status
timedatectl list-timezones
timedatectl list-timezones | grep Asia/Kolkata
sudo timedatectl set-timezone Asia/Kolkata
timedatectl status
sudo ntpq -p
sudo apt-get install ntp
timedatectl status

sudo nano /etc/ntp.conf

# Root Reserved Space

mkfs.ext4 -m 0 /dev/xvda1 ( filesystem is not suppose to be mounted)

sudo file -sL /dev/xvda1

lsblk

sudo tune2fs -m 0 /dev/xvda1

Most frequently asked Question whether a JBOD configuration, RAID configuration, or LVM configuration is required. The entire Hadoop ecosystem was created with a JBOD configuration in mind. HDFS is an immutable filesystem that was designed for large file sizes with long sequential reads. This goal plays well with stand-alone SATA drives, as they get the best performance with sequential reads.
In summary, whereas RAID is typically used to add redundancy to an existing system, HDFS already has that built in.
In fact, using a RAID system with Hadoop can negatively affect performance.
For the same reasons, configuring your Hadoop drives under LVM is neither necessary nor recommended.

##Configure SSH Password less logins 

sudo su -c touch /home/ubuntu/.ssh/config; echo -e \ "Host *\n StrictHostKeyChecking no\n  UserKnownHostsFile=/dev/null" \ > ~/.ssh/config

echo -e  'y\n'| ssh-keygen -t rsa -P "" -f $HOME/.ssh/id_rsa

cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys

sudo service ssh restart

ssh localhost

OR

#Configure SSH Password less logins 

touch ~/.ssh/config

#
Host nn
  HostName ip-172-31-10-128.ap-south-1.compute.internal
  User ubuntu
  IdentityFile ~/.ssh/s3emr.pem
#
Host rm
  HostName ip-172-31-10-150.ap-south-1.compute.internal
  User ubuntu
  IdentityFile ~/.ssh/s3emr.pem
#
Host dn
  HostName ip-172-31-10-46.ap-south-1.compute.internal
  User ubuntu
  IdentityFile ~/.ssh/s3emr.pem
 ssh nn
 scp ~/.ssh/config nn:~/.ssh
 scp ~/.ssh/config dn:~/.ssh
 scp ~/.ssh/config rm:~/.ssh
ssh nn 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/id_rsa.pub
ssh rm 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/id_rsa.pub
ssh dn 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/id_rsa.pub
ssh dn
exit

#CREATE SNAPSHOT AT THIS POINT.

sudo nano /etc/hosts and include these lines:FQDN
127.0.0.1 localhost
172.31.30.102  ip-172-31-30-102.ap-south-1.compute.internal nn
172.31.23.4  	ip-172-31-23-4.ap-south-1.compute.internal rm
172.31.23.3  ip-172-31-23-3.ap-south-1.compute.internal dn

# Configure pdsh
sudo apt-get install pdsh -y
sudo nano /etc/genders
export PDSH_RCMD_TYPE=ssh
pdsh -a uptime

#Setting Up Secondary Name Node
create the masters file in HADOOP_CONF_DIR
	
hostname -f  > /usr/local/hadoop/etc/hadoop/masters

nano /usr/local/hadoop/etc/hadoop/slaves

#Update core-site.xml
sudo sed -i '/<configuration>/,/<\/configuration>/d' /usr/local/hadoop/etc/hadoop/core-site.xml

sudo su -c 'cat >> /usr/local/hadoop/etc/hadoop/core-site.xml <<EOL
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://nn:9000</value>
  </property>
</configuration>

EOL'

#Update hdfs-site.xml on name node 

mkdir -p /usr/local/hadoop/data/hdfs/namenode

sudo sed -i '/<configuration>/,/<\/configuration>/d' /usr/local/hadoop/etc/hadoop/hdfs-site.xml

sudo su -c 'cat >>/usr/local/hadoop/etc/hadoop/hdfs-site.xml <<EOL
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>3</value>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>file:///usr/local/hadoop/data/hdfs/namenode</value>
  </property>
</configuration>
EOL'

ssh dn

#Update hdfs-site.xml on datanode

sudo sed -i '/<configuration>/,/<\/configuration>/d' /usr/local/hadoop/etc/hadoop/hdfs-site.xml

sudo su -c 'cat >>/usr/local/hadoop/etc/hadoop/hdfs-site.xml <<EOL
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>3</value>
  </property>
  <property>
    <name>dfs.datanode.name.dir</name>
    <value>file:///usr/local/hadoop/data/hdfs/datanode</value>
  </property>
</configuration>
EOL'

mkdir -p /usr/local/hadoop/data/hdfs/datanode

exit 

#Update yarn-site.xml

	sudo sed -i '/<configuration>/,/<\/configuration>/d' /usr/local/hadoop/etc/hadoop/yarn-site.xml

sudo su -c 'cat >>/usr/local/hadoop/etc/hadoop/yarn-site.xml <<EOL


<configuration>
<!-- Site specific YARN configuration properties -->
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.resourcemanager.hostname</name>
    <value>rm</value>
  </property>
</configuration>
EOL'

#Update mapred-site.xml

cp  /usr/local/hadoop/etc/hadoop/mapred-site.xml.template /usr/local/hadoop/etc/hadoop/mapred-site.xml

sudo sed -i '/<configuration>/,/<\/configuration>/d' /usr/local/hadoop/etc/hadoop/mapred-site.xml

sudo su -c 'cat >>/usr/local/hadoop/etc/hadoop/mapred-site.xml <<EOL
<configuration>
  <property>
    <name>mapreduce.jobtracker.address</name>
    <value>rm:54311</value>
  </property>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
EOL'

sudo chown -R ubuntu:ubuntu $HADOOP_HOME

#SCP all the files to ...dn...rm...

cd /usr/local/hadoop/etc/hadoop && scp core-site.xml mapred-site.xml yarn-site.xml slaves 1dn:/usr/local/hadoop/etc/hadoop && scp core-site.xml mapred-site.xml yarn-site.xml slaves 2dn:/usr/local/hadoop/etc/hadoop

ssh dn for hdfs-site.xml

exit to nn

#Format Namenode

hdfs namenode -format

LOOK FOR ERROR Message namenode has been successfully formatted.

start-dfs.sh

$HADOOP_HOME/sbin/mr-jobhistory-daemon.sh start historyserver

ssh rm

start-yarn.sh

pdsh -a jps
pdsh -w dn jps
pdsh -w rm jps
pdsh -w nn jps
pdsh -a (press enter)
pdsh>> ls
hdfs dfs -mkdir /user
hdfs dfs -mkdir /user/ubuntu
hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar teragen 500000 random-data
hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar terasort random-data sorted-data
hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-*-tests.jar TestDFSIO -write -nrFiles 10 -fileSize 5MB
hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-*-tests.jar TestDFSIO -read -nrFiles 10 -fileSize 5MB

NameNode 
http://nn_host:port/ 
Default HTTP port is 50070. 
ResourceManager 
http://rm_host:port/ 
Default HTTP port is 8088. 
MapReduce JobHistory Server 
http://jhs_host:port/ 
Default HTTP port is 19888. 


SecondaryNameNode 
http://snn_host:port/ 
Default HTTP port is 50090
DataNode
http://dn_host:port/ 
Default HTTP port is 50075. 

http://jhs_host:port/ 
Default HTTP port is 19888. 

hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.7.2.jar pi 10 100000

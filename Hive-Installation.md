wget http://www.eu.apache.org/dist/hive/hive-1.2.1/apache-hive-1.2.1-bin.tar.gz
  
tar -zxf apache-hive-1.2.2-bin.tar.gz

sudo mv apache-hive-1.2.2-bin /usr/local/hive


nano ~/.bashrc
export HIVE_HOME=/usr/local/hive
export PATH=$PATH:$HIVE_HOME/bin

exec bash

cd $HIVE_HOME/conf

cp hive-env.sh.template hive-env.sh

nano $HIVE_HOME/conf/hive-env.sh

export HADOOP_HOME=/usr/local/hadoop

hadoop fs -mkdir /user/hive/warehouse

$ hive

hadoop fs -chmod   -R 777 /tmp

$ hive
APACHE SQOOP

wget http://mirror.fibergrid.in/apache/sqoop/1.4.6/sqoop-1.4.6.bin__hadoop-2.0.4-alpha.tar.gz

wget http://archive.apache.org/dist/sqoop/1.4.4/sqoop-1.4.4.bin__hadoop-1.0.0.tar.gz

tar -zxvf sqoop-1.4.4.bin__hadoop-1.0.0.tar.gz

sudo mv sqoop-1.4.4.bin__hadoop-1.0.0 /usr/local/sqoop/

nano ~/.bashrc

export SQOOP_PREFIX="/usr/local/sqoop/"
export SQOOP_CONF_DIR="$SQOOP_PREFIX/conf"
export SQOOP_CLASSPATH="$SQOOP_CONF_DIR"
export PATH="$SQOOP_PREFIX/bin:$PATH"

exec bash

cd $SQOOP_PREFIX/conf
mv sqoop-env-template.sh sqoop-env.sh
nano sqoop-env.sh
export HADOOP_COMMON_HOME=/usr/local/hadoop 
export HADOOP_MAPRED_HOME=/usr/local/hadoop
export ZOOKEPER_HOME=$ZOOKEEPER_HOME
export HBASE_HOME=$HBASE_HOME
export HIVE_HOME=$HIVE_HOME


wget http://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.39.tar.gz

tar -zxf mysql-connector-java-5.1.39.tar.gz

cp mysql-connector-java-5.1.39/mysql-connector-java-5.1.39-bin.jar /usr/local/sqoop/lib/

cd $SQOOP_PREFIX/bin

sqoop-version

sqoop import --connect jdbc:mysql://localhost/jinga_db --table user_data -m 1 --target-dir /tables/userdata/
sqoop import --connect jdbc:mysql://localhost/jinga_db --table user_data -m 1  --target-dir /tables/userdata2/ --as-sequencefile                          

sqoop import --connect jdbc:mysql://localhost/jinga_db --table user_data -m 1 --target-dir /tables/userdata3/ --as-avrodatafile              

sqoop import --connect jdbc:mysql://localhost/jinga_db --table user_data -m 1 --target-dir /tables/userdata/US/ --where "country = 'US'"       
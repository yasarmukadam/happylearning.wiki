Step1: First we need data set (xyz.log)
wget https://s3-ap-southeast-2.amazonaws.com/datasetz/eventlog.log
Step2: Then we will upload this log file on AWS instance (linux) from our computer
                 For windows : (open cmd) 
pscp -i a.ppk serverlog.log ubuntu@52.18.223.48:/home/ubuntu/
For linux : (terminal)
scp -i a.pem serverlog.log ubuntu@52.18.223.48:/home/ubuntu/
Step3:  Now we are going to copy this file from local to HDFS
  Command:   hadoop fs -copyFromLocal /home/ubuntu/eventlog.log /user/ubuntu/serverlog.log
To check file on hadoop:     hadoop fs -ls /user/ubuntu/
Step4: We will create schema in Hive for DataSet (Server Logs)	
Hive Query:	Hive> 	      Create database server;
	 	Hive>	       Show databases;
   		Hive>	       Use server;
                   Hive>  	       create table serverdata (time STRING, ip STRING, country STRING, status STRING) 	
			ROW FORMAT DELIMITED FIELDS TERMINATED BY '|' LOCATION '/user/ubuntu/';
                                   Hive>	         select * from serverdata limit 10;
		Hive>	        SELECT * FROM serverdata where country = "IN" LIMIT 5;
                                      Hive>                     select * from serverdata where country = "GB" ;
                                    Hive>                    select * from serverdata where country = "IN" AND status = "ERROR";
                                       Hive>                   select * from serverdata where country = "FR" AND status = "SUCCESS";
                                      Hive>                     SELECT ip, time FROM Serverdata; 
                                     Hive>                      SELECT DISTINCT  ip, time from serverdata;
                                      Hive>                     SELECT DISTINCT  ip from serverdata;
                                     Hive>                     SELECT DISTINCT * FROM serverdata;


create table doc(text string) row format delimited fields terminated by '\n' stored as textfile; 
load data inpath '/user/ubuntu/serverlog.log' overwrite into table doc;

SELECT word, COUNT(*) FROM doc LATERAL VIEW explode(split(text, ' ')) lTable as word GROUP BY word;  

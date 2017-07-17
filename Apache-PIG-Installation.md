wget http://www-eu.apache.org/dist/pig/pig-0.16.0/pig-0.16.0.tar.gz

 tar -zxvf pig-0.16.0.tar.gz  

sudo mv pig-0.16.0 /usr/local/pig

export PIG_HOME=/usr/local/pig/
export PATH=$PATH:$PIG_HOME/bin
Running Pig

Local Mode 
$pig -x local

Mapreduce Mode 
$ pig -x mapreduce        or   just  
$  pig


lines = LOAD '/user/hive/warehouse/server.db/doc/serverlog.log' AS (line:chararray);
words = FOREACH lines GENERATE FLATTEN(TOKENIZE(line)) as word;
grouped = GROUP words BY word;
wordcount = FOREACH grouped GENERATE group, COUNT(words);
DUMP wordcount
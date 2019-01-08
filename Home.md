yarn application -list | grep "crawler-.*beta" | awk '{print $1}' | xargs -i yarn application -kill {}



yarn application -list | grep "crawler-OperatorParser-beta" | awk '{print $1}' | xargs -i yarn application -kill {}
 
nohup ./crawler-interactive-operatorParser.sh > op.log 2>&1 &

yarn application -list | grep "crawler-storage-beta" | awk '{print $1}' | xargs -i yarn application -kill {}


yarn application -list | grep "crawler-ecommerceParse-online" | awk '{print $1}' | xargs -i yarn application -kill {}

yarn application -list | grep "crawler-OperatorReport-beta" | awk '{print $1}' | xargs -i yarn application -kill {}
nohup ./crawler-interactive-operatorReport.sh > or.log 2>&1 &

crawler-report_nutchPException-online,/home/dev/xjd/beta/crawler-report_nutchPException-online.sh
yarn application -list | grep "crawler-CreditDataParser-beta" | awk '{print $1}' | xargs -i yarn application -kill {}

nohup ./crawler-interactive-CreditParser.sh > cdt.log 2>&1 &


yarn application -list | grep "crawler-OperatorParser-online" | awk '{print $1}' | xargs -i yarn application -kill {}

yarn application -list | grep "crawler-OperatorReport-online" | awk '{print $1}' | xargs -i yarn application -kill {}
crawler-OperatorReport-beta
nohup ./crawler-interactive-operatorReport.sh

yarn application -list | grep "crawler-monitoreport2-online" | awk '{print $1}' | xargs -i yarn application -kill {}


nutchParser-topic_1

crawler-qm-beta

 ./monitor.sh beta jobs.list monition.log 100s
yarn application -list | grep "crawler-qm-beta" | awk '{print $1}' | xargs -i yarn application -kill {}


yarn application -list | grep "crawler-GJJParser-online" | awk '{print $1}' | xargs -i yarn application -kill {}


yarn application -list | grep "topic_2" | awk '{print $1}' | xargs -i yarn application -kill {}


yarn application -list | grep "crawler-GJJParser-beta" | awk '{print $1}' | xargs -i yarn application -kill {}
nohup ./crawler-interactive-GJJParser.sh> gjj.log 2>&1 &

nohup ./crawler-interactive-JDParser.sh > jd.log 2>&1 &

yarn application -list | grep "crawler-JDParser-online" | awk '{print $1}' | xargs -i yarn application -kill {}
yarn application -list | grep "crawler-CreditDataParser-beta" | awk '{print $1}' | xargs -i yarn application -kill {}

yarn application -list | grep "crawler-GJJParser" | awk '{print $1}' | xargs -i yarn application -kill {}


yarn application -list | grep "crawler-GJJReport-beta" | awk '{print $1}' | xargs -i yarn application -kill {}


yarn application -list | grep "crawler-GJJReport-online" | awk '{print $1}' | xargs -i yarn application -kill {}

mvn clean scala:compile compile package 
nohup ./crawler-interactive-GJJParser2.sh> gjj.log 2>&1 &

nohup ./crawler-interactive-JDParser2.sh > jd.log 2>&1 &

yarn application -list | grep "crawler-JDParser-" | awk '{print $1}' | xargs -i yarn application -kill {}

http://fdw1.fengjr.inc:8088/cluster/app/application_1544130398037_130737

 kinit -k -t  /home/dev/xjd/beta/hdfs1.keytab hdfs@hadoop_edw
 
  kinit -k -t  /data/key/hdfs.keytab hdfs@hadoop_edw

ps -ef |grep 6789 |grep -v 'grep' | awk '{print $2}' | xargs kill -9

dfs.namenode.delegation.token.max-lifetime = 40min
dfs.namenode.delegation.key.update-interval = 20min
dfs.namenode.delegation.token.renew-interval = 20min

create 'risk:crawler_51kn_credit_report_info_cache', { METADATA => {'SPLIT_POLICY' => 'org.apache.hadoop.hbase.regionserver.ConstantSizeRegionSplitPolicy'}},
{NAME =>  'd', IS_MOB => true, MOB_THRESHOLD => 102400, COMPRESSION => 'SNAPPY'}

curl
kafka-console-consumer  --bootstrap-server 10.10.202.19:9092,10.10.202.21:9092 --topic crawler_store   --zookeeper fdw5.fengjr.inc:2181/kafka2 --from-beginning

kafka-topics  --create --zookeeper fdw5.fengjr.inc:2181/kafka2 --replication-factor 2 --partitions 2 --topic crawler_store_beta
kafka-topics  --delete --zookeeper fdw5.fengjr.inc:2181/kafka2 --topic crawler_store
--delete
find . -regex .*310111197107021231.*

curl -i -X POST \
   -H "Content-Type:application/json;charset=utf-8" \
   -d  @'412723199608124653_13420504517_20181228114504.txt' \
    http://10.255.72.154:8099/social/etl/operators


curl -i -X POST \
   -H "Content-Type:application/json;charset=utf-8" \
   -d  @'310228198707043415_13681620131_20190103081224.txt' \
    http://10.10.204.16:8099/social/etl/operators


    curl -i -X POST \
   -H "Content-Type:application/json;charset=utf-8" \
   -d  @'kn.json' \
    http://127.0.0.1:8088/social/etl/operators


#!/bin/bash
# Minimum TODOs on a per job basis:
# 1. define name, application jar path, main class, queue and log4j-yarn.properties path
# 2. remove properties not applicable to your Spark version (Spark 1.x vs. Spark 2.x)
# 3. tweak num_executors, executor_memory (+ overhead), and backpressure settings
# the two most important settings:
sparkname=spark-WebChannelFlow1
sparkmainclass=com.fengjr.binlog.core.stream.web.channel.WebChannelFlow

num_executors=3
executor_memory=3g
# 3-5 cores per executor is a good default balancing HDFS client throughput vs. JVM overhead
# see http://blog.cloudera.com/blog/2015/03/how-to-tune-your-apache-spark-jobs-part-2/
executor_cores=2
# backpressure
receiver_max_rate=100000
receiver_initial_rate=30

### 未使用的参数
##  --conf  query= xxx \ job提交队列
##  --conf spark.speculation=true \

##设置指定的log4j文件
##--files <hdfs:///path/to/log4j-yarn.properties> \
##--conf spark.driver.extraJavaOptions=-Dlog4j.configuration=log4j-yarn.properties \
##--conf spark.executor.extraJavaOptions=-Dlog4j.configuration=log4j-yarn.properties \

/opt/fengjrspark/spark-2.2.1-client/bin/spark-submit --master yarn --deploy-mode cluster \
  --name ${sparkname} \
  --class ${sparkmainclass} \
  --driver-memory 2g \
  --num-executors ${num_executors} --executor-cores ${executor_cores} --executor-memory ${executor_memory} \
  `#--conf spark.driver.extraJavaOptions=-Dlog4j.configuration=log4j-yarn.properties` \
  --conf spark.executor.extraJavaOptions=-Dlog4j.configuration=log4j-yarn.properties \
  --conf spark.serializer=org.apache.spark.serializer.KryoSerializer `# Kryo Serializer is much faster than the default Java Serializer` \
  --conf spark.locality.wait=100ms `# Increase job parallelity by reducing Spark Delay Scheduling (potentially big performance impact (!)) (Default: 3s)` \
  --conf spark.task.maxFailures=8 `# Increase max task failures before failing job (Default: 4)` \
  --conf spark.ui.killEnabled=false `# Prevent killing of stages and corresponding jobs from the Spark UI` \
  --conf spark.logConf=true `# Log Spark Configuration in driver log for troubleshooting` \
  `# SPARK STREAMING CONFIGURATION` \
  --conf spark.streaming.kafka.maxRetries=4 `#连接kafka失败后重试的次数` \
  --conf spark.streaming.stopGracefullyOnShutdown=true `#是否优雅的关闭程序`\
  --conf spark.streaming.blockInterval=200 `# [Optional] Tweak to balance data processing parallelism vs. task scheduling overhead (Default: 200ms)` \
  --conf spark.streaming.receiver.writeAheadLog.enable=true `# Prevent data loss on driver recovery` \
  --conf spark.streaming.backpressure.enabled=true \
  --conf spark.streaming.backpressure.pid.minRate=10 `# [Optional] Reduce min rate of PID-based backpressure implementation (Default: 100)` \
  --conf spark.streaming.receiver.maxRate=${receiver_max_rate} `# [Spark 1.x]: Workaround for missing initial rate (Default: not set)` \
  --conf spark.streaming.kafka.maxRatePerPartition=${receiver_max_rate} `# [Spark 1.x]: Corresponding max rate setting for Direct Kafka Streaming (Default: not set)` \
  --conf spark.streaming.backpressure.initialRate=${receiver_initial_rate} `# [Spark 2.x]: Initial rate before backpressure kicks in (Default: not set)` \
`# YARN CONFIGURATION` \
  --conf spark.yarn.queue=spark \
  --conf spark.dynamicAllocation.enabled=false `# 动态分配` \
  --conf spark.yarn.driver.memoryOverhead=512 `# [Optional] Set if --driver-memory < 5GB` \
  --conf spark.yarn.executor.memoryOverhead=1024 `# [Optional] Set if --executor-memory < 10GB` \
  --conf spark.yarn.maxAppAttempts=4 `# Increase max application master attempts (needs to be <= yarn.resourcemanager.am.max-attempts in YARN, which defaults to 2) (Default: yarn.resourcemanager.am.max-attempts)` \
  --conf spark.yarn.am.attemptFailuresValidityInterval=1h `# Attempt counter considers only the last hour (Default: (none))` \
  --conf spark.yarn.max.executor.failures=$((8 * ${num_executors})) `# Increase max executor failures (Default: max(numExecutors * 2, 3))` \
  --conf spark.yarn.executor.failuresValidityInterval=1h `# Executor failure counter considers only the last hour` \
`# HDFS CONFIGURATION` \
  --conf spark.hadoop.fs.hdfs.impl.disable.cache=true `# 禁止使用内存cache` \
`# kerberos` \
  --principal hdfs@hadoop_edw \
  --keytab /opt/realtime/sparkjar/hdfs1.keytab \
  --files /opt/realtime/sparkjar/spark_web_flow/ip.dat,/opt/realtime/sparkjar/hdfs.keytab,/opt/realtime/sparkjar/bin/log4j-yarn.properties \
  --conf spark.speculation=false `#开启推测机制 新加的还没有测试` \
  --conf spark.cleaner.ttl=600 `#清空过期RDD 新加的还没有测试` \
  /opt/realtime/sparkjar/fengjr-2.0.jar \
  -rt=3 -rl=10.10.151.28:6383 -rd=0 \
  -hsa=kerberos -hsu=hdfs@hadoop_edw -hsk=/opt/realtime/sparkjar/hdfs.keytab \
  -hz=fdw6.fengjr.inc,fdw5.fengjr.inc,fdw4.fengjr.inc \
  -dla=1 -dci=60  \
  -kb=fdw8.fengjr.inc:9092,fdw9.fengjr.inc:9092,fdw10.fengjr.inc:9092 \
  -kts=fengjr_flow_web,BINLOGAPP01 \
  -kg=line017 \
  -kdst=1525190400 \
  -sbd=5


spark任务监控脚本
nohup /home/dev/xjd/online/monitor.sh beta jobs.list monition.log 100s &

crawler-GJJParser-online,crawler-interactive-GJJParser.sh
crawler-OperatorParser-online,crawler-interactive-operatorParser.sh
crawler-OperatorReport-online,crawler-interactive-operatorReport.sh
crawler-JDParser-online,crawler-interactive-JDParser.sh
crawler-GJJReport-online,crawler-interactive-GJJReport.sh

第三方接入启动
/home/dev/social/start.sh
第三方元数据存储目录
/home/dev/crawler/downflie

查找目录下的所有文件中是否含有某个字符串 
nearby
find .|xargs grep -ri "IBM" 

 public static final String DATA_TYPE_SZSY = "szsy";

select * from crawler_progress where id_num='110222199212034314'

select count(1),status  from gjj_progress where insert_time between '2018-06-21 00:00:00' and '2018-06-27 23:59:59' group by status
unionall
select count(1),status  from gjj_wecash8Ele where insert_time between '2018-06-21 00:00:00' and '2018-06-27 23:59:59' group by status

select count(1),step2 from crawler_progress where type='gjj' and step1='parser' and insert_time between '2018-06-08 00:00:00' and '2018-06-14 23:59:59' group by step2


SELECT DISTINCT
  id_num
FROM
  crawler_progress
WHERE
  insert_time BETWEEN '2018-10-17'
AND '2018-10-18'
AND step2 = 'wygjj'
AND CODE = '50000'
AND step1 = 'parser'
AND step3 = 'MOBILE_CALL'
AND type = 'mobile'
AND id_num NOT IN (
  SELECT DISTINCT
    (id_num)
  FROM
    crawler_progress
  WHERE
    insert_time BETWEEN '2018-10-17'
  AND '2018-10-18'
  AND step2 = 'wygjj'
  AND step1 = 'report'
  AND step3 = 'REPORT_CONTACT_LIST_3M'
  AND type = 'mobile'
)

hosts: ["10.10.204.14:9301", "10.10.203.136","10.10.204.31"]
 
head地址：http://10.10.204.31:9100/

_delete_by_query

https://open.wecash.net/api/fund/v3/init/100478/123

kinit -k -t  /home/dev/xjd/beta/hdfs1.keytab hdfs@hadoop_edw

{
  "query_user_name": "test",
  "query_key": {
    "id": "440528196807160391",
    "phone": "13809881411",
    "channel": ""
  },
  "org_id": "crawler",
 
  "report_behavior_check": {
    "expire_time": 2592000,
    "dic": [
      
    ]
  },
  "report_application_check":{},
  "report_behavior_check": {
    "expire_time": 2592000,
    "dic": [
      
    ]
  },
  "report_contact_list":{}
 , "report_cell_behavior": {
    "expire_time": 2592000,
    "dic": [
      
    ]
  }
 ,
    "mobile_call_report": {
    "expire_time": 2592000,
    "dic": [
      
    ]
  }
 
}
 
  "report_application_check":[],
     "report_behavior_check":[],
"mobile_call_report":[],
"report_cell_behavior":[],


    {
        "id": "500226199112143975",
        "phone": "15221397386_mz",
        "org_id": "crawler",
    
      
      "report_application_check":[],
         "report_behavior_check":[],
    "mobile_call_report":[],
    "report_cell_behavior":[],
    "report_contact_list_3m":[],
     "report_contact_list_1m":[],
    "report_contact_list":[]
       
    }


    gjj_account_analyzed_data_fj

深圳闪银公积金流程查询：
https://open.wecash.net/merchant/#/login
用户名：Vincent-FHR  密码：2844483hgez
闪银公积金整个流程查询：
https://open.wecash.net/manage/#login
用户名：fengjr  密码：fengj



10.255.72.223  10.255.72.224 10.255.72.225

supdev Vw#hbwp9

51运营商
https://apizza.net/console/project/9173a55420b9c98426279efd055217fb/browse
15DE8E47F82C419889FBD240F5C3A2F720180502151547

-Dsun.security.krb5.debug=true
 -Dspark.master=local[*] 
 -Dspark.app.name=DataCheckReportTest
  -Djava.security.auth.login.config=/Users/xujl-mac/work/projects/idea/fengjr-interactive-crawler-data-process/src/main/config/jaas.conf 
  -Djava.security.krb5.conf=/Users/xujl-mac/work/projects/idea/fengjr-interactive-crawler-data-process/src/main/config/krb5.conf
   -Dspark.files=/Users/xujl-mac/work/projects/idea/fengjr-interactive-crawler-data-process/src/main/resources/hdfs.keytab
jeb、getBuildTypeString
debug/full/individual/air-gap/any-client/core-api

IntelliJ IDEA 注册码
http://idea.lanyus.com


后天run nc
sh -c 'nc -l 12345 0<&0 1>nc_out &'
sh -c 'nc -l 12345 0<&- 1>nc_out &'
sh -c 'tail -f /dev/null | nc -l 12345 1>nc_out &'
sh -c 'rm -f fifo; mkfifo fifo; exec 3<>fifo; nc -l 12345 0<fifo 1>nc_out &'

sh -c 'nc -lk 6789 0<&0 1>/home/dev/xjd/beta/sparktask &'

kafka-topics  --create --zookeeper fdw4.fengjr.inc:2181,fdw5.fengjr.inc:2181,fdw6.fengjr.inc:2181,fjr-yz-204-11:2181,fjr-yz-204-13:2181/kafka2 --replication-factor 2 --partitions 2 --topic crawler_interactive_e_commerce

kafka-topics  --create --zookeeper fdw5.fengjr.inc:2181/kafka2,fdw4.fengjr.inc:2181/kafka2,fdw6.fengjr.inc:2181/kafka2 --replication-factor 2 --partitions 2 --topic crawler_interactive_e_commerce


kafka-topics   --zookeeper fdw5.fengjr.inc:2181,fdw4.fengjr.inc:2181,fdw6.fengjr.inc:2181 --list



kafka-console-producer --broker-list 10.10.202.19:9092,10.10.202.21:9092  --topic crawler_interactive_e_commerce

REPORT_APPLICATION_CHECK
安装 squid

查看ip
curl icanhazip.com

yum install -y squid

vim /etc/squid/squid.conf
初始化Squid


squid -z
启动命令与开机自启
# 启动
squid -s
 
#设置开机自启
chkconfig  squid on

android jni debug

export LD_LIBRARY_PATH=/data/local/
dalvikvm -verbose:jni -cp classes.dex:classes2.dex:classes3.dex:classes4.dex:classes5.dex:classes6.dex:classes7.dex:classes8.dex:classes9.dex:Hello.dex Hello   123

dalvikvm -cp classes.dex:classes2.dex:classes3.dex:classes4.dex:classes5.dex:classes6.dex:classes7.dex:classes8.dex:classes9.dex:Hello.dex Hello   123
单步步入（F7）  遇到函数，将进入函数代码内部
单步步过（F8）  执行下一条指令
运行到光标处（F4）   
断点（F2）  可以通过 [Debugger]-[Breakpoints]-[Breakpoint list] 查看断点，右键 [Edit] 可以设置断点
继续运行（F9）   
终止（CTRL-F2） 终止一个正在运行的调试进程
运行至返回（CTRL-F7）  一直在函数代码内部运行，直到遇到RETN（或断点）时才停止.
NOP指令是00  00  a0  e1 


adb shell am start -D -n com.greenpoint.android.mc10086.activity/com.leadeon.cmcc.base.StartPageActivity

adb forward tcp:23946 tcp:23946

jdb -connect com.sun.jdi.SocketAttach:hostname=127.0.0.1,port=8629



jdb -connect com.sun.jdi.SocketAttach:hostname=127.0.0.1,port=8700


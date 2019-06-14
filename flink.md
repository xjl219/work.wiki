  

 ./flink run -m yarn-cluster -yn 2 -yjm 1024 -ytm 1096  \
    -yD containerized.taskmanager.env.JAVA_HOME=/usr/java/jdk1.8.0_151 \
-yD containerized.master.env.JAVA_HOME=/usr/java/jdk1.8.0_151 \
-yD yarn.taskmanager.env.JAVA_HOME=/usr/java/jdk1.8.0_151 \
-yD yarn.master.env.JAVA_HOME=/usr/java/jdk1.8.0_151 \
-yD yarn.jobmanager.env.JAVA_HOME=/usr/java/jdk1.8.0_151 \
../examples/streaming/WordCount.jar



vim jstatd.all.policy
 
grant codebase "file:${java.home}/../lib/tools.jar" {
   permission java.security.AllPermission;
};
jstatd -J-Djava.security.policy=jstatd.all.policy -J-Djava.rmi.server.hostname=10.10.206.49 -p 3333 -J-Djava.rmi.server.logCalls=true

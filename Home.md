setenforce 0
sed -i  '/SELINUX/s/enforcing/disabled/g' /etc/sysconfig/selinux
iptables -F
/etc/init.d/iptables save
/etc/init.d/iptables stop
chkconfig iptables off
aa=`cat /etc/security/limits.conf| grep "soft   nofile  102400"`
if [ $? -ne 0 ];then
   echo -en "soft nofile 102400\nhard nofile 102400\n" >>/etc/security/limits.conf
   echo -en "soft nproc 65536\nhard nproc 65536" >>/etc/security/limits.conf
fi
bb=`cat /etc/sysctl.conf|grep "vm.overcommit_memory=1"`
if [ $? -ne 0 ];then
   echo -en "vm.overcommit_memory=1\nnet.core.somaxconn = 32767" >>/etc/sysctl.conf
fi
echo never > /sys/kernel/mm/transparent_hugepage/enabled
cc=`cat /etc/rc.local|grep "echo never > /sys/kernel/mm/transparent_hugepage/enabled"`
if [ $? -ne 0 ];then
   echo -en "echo never > /sys/kernel/mm/transparent_hugepage/enabled" >>/etc/rc.local
fi
sysctl -p
modprobe bridge
sysctl -p



env.java.opts.jobmanager: -javaagent:/usr/local/wiseapm-java-agent/wiseapm-javaagent.jar -Dluban_clusterName=Luban-apm-aggregate -Dluban_clusterId=2200 -Dluban_instanceName=jobmanager
env.java.opts.taskmanager: -javaagent:/usr/local/wiseapm-java-agent/wiseapm-javaagent.jar -Dluban_clusterName=Luban-apm-aggregate -Dluban_clusterId=2200 -Dluban_instanceName=taskmanager
jobmanager.rpc.address: 10.22.147.47
jobmanager.rpc.port: 6123
jobmanager.heap.mb: 1536
taskmanager.heap.mb: 5120
taskmanager.numberOfTaskSlots: 8
jobmanager.web.tmpdir: /clouddragonData/flinkfiles/tmp/jobmanager.web.tmpdir
taskmanager.tmp.dirs: /clouddragonData/flinkfiles/tmp/taskmanager.tmp.dirs
blob.storage.directory: /clouddragonData/flinkfiles/tmp/blob.storage.directory
env.log.dir: /clouddragonData/flinkfiles/flinklogs
state.backend: filesystem
state.backend.fs.checkpointdir: file:///clouddragonData/flinkfiles/flink-checkpoints
rest.port: 8081

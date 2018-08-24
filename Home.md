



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

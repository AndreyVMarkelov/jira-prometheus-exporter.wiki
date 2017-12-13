The JIRA plugin _Prometheus Exporter For JIRA_ exposes JIRA JVM and issue metrics for pull by [Prometheus](https://prometheus.io/).

**Installation and upgrade:**

Open JIRA's plug-in manager, and in the Find new add-ons section search for Copy To Clipboard and click Install. Alternatively, you can start from the Atlassian Marketplace page of [Prometheus Exporter For JIRA](https://marketplace.atlassian.com/plugins/ru.andreymarkelov.atlas.plugins.prom-jira-exporter).

**Usage:**

After plugin is successfully installed the following link can be used to expose metrics: _<baseurl>/plugins/servlet/prometheus/metrics_

The _prometheus.yml_ settings looks like:
```
scrape_configs:
  - job_name: 'jira'
    scheme: https #change to http if don't you have https
    metrics_path: '/jira/plugins/servlet/prometheus/metrics'
    static_configs:
      - targets: ['myhost:2990']
```

Optionally you can configure secret token to allow access only by token. On _JIRA Administration > Add-Ons_ locate and click _Prometheus Exporter Settings_. In opened window specify secret token. The scrape URL will be then: _<baseurl>/plugins/servlet/prometheus/metrics?token=secrettoken_. See, example:
<center><img src="prom-sett2.png"/></center>

then prometheus.yml settings should looks like:
```
  - job_name: 'jira'
    scheme: https #change to http if don't you have https
    metrics_path: '/jira/plugins/servlet/prometheus/metrics'
    params:
         token: ['1234567890'] # i'd reccomend use 128 symbol lenght long [A-Za-z0-9]
    static_configs:
      - targets: ['myhost:2990']
```

**Metrics:**
```
# HELP jvm_info JVM version info
# TYPE jvm_info gauge
jvm_info{version="1.8.0_102-b14",vendor="Oracle Corporation",} 1.0
# HELP jvm_gc_collection_seconds Time spent in a given JVM garbage collector in seconds.
# TYPE jvm_gc_collection_seconds summary
jvm_gc_collection_seconds_count{gc="PS Scavenge",} 16910.0
jvm_gc_collection_seconds_sum{gc="PS Scavenge",} 504.438
jvm_gc_collection_seconds_count{gc="PS MarkSweep",} 33221.0
jvm_gc_collection_seconds_sum{gc="PS MarkSweep",} 22636.731
# HELP jira_issue_update_count Issue Update Count
# TYPE jira_issue_update_count counter
# HELP jira_issue_view_count Issue View Count
# TYPE jira_issue_view_count counter
jira_issue_view_count{projectKey="TEST",issueKey="TEST-1",username="admin",} 2.0
# HELP jira_user_login_count User Login Count
# TYPE jira_user_login_count counter
jira_user_login_count{username="admin",} 1.0
# HELP jira_user_logout_count User Logout Count
# TYPE jira_user_logout_count counter
# HELP jira_dashboard_view_count Dashboard View Count
# TYPE jira_dashboard_view_count counter
jira_dashboard_view_count{dashboardId="10000",username="admin",} 1.0
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 141090.609375
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.505466410816E9
# HELP jvm_memory_bytes_used Used bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_used gauge
jvm_memory_bytes_used{area="heap",} 9.25761312E8
jvm_memory_bytes_used{area="nonheap",} 7.49080856E8
# HELP jvm_memory_bytes_committed Committed (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_committed gauge
jvm_memory_bytes_committed{area="heap",} 1.024458752E9
jvm_memory_bytes_committed{area="nonheap",} 8.11360256E8
# HELP jvm_memory_bytes_max Max (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_max gauge
jvm_memory_bytes_max{area="heap",} 1.024458752E9
jvm_memory_bytes_max{area="nonheap",} -1.0
# HELP jvm_memory_pool_bytes_used Used bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_used gauge
jvm_memory_pool_bytes_used{pool="Code Cache",} 2.14494528E8
jvm_memory_pool_bytes_used{pool="Metaspace",} 4.74037784E8
jvm_memory_pool_bytes_used{pool="Compressed Class Space",} 6.0548544E7
jvm_memory_pool_bytes_used{pool="PS Eden Space",} 2.10019816E8
jvm_memory_pool_bytes_used{pool="PS Survivor Space",} 0.0
jvm_memory_pool_bytes_used{pool="PS Old Gen",} 7.15741496E8
# HELP jvm_memory_pool_bytes_committed Committed bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_committed gauge
jvm_memory_pool_bytes_committed{pool="Code Cache",} 2.21052928E8
jvm_memory_pool_bytes_committed{pool="Metaspace",} 5.1965952E8
jvm_memory_pool_bytes_committed{pool="Compressed Class Space",} 7.0647808E7
jvm_memory_pool_bytes_committed{pool="PS Eden Space",} 2.6476544E8
jvm_memory_pool_bytes_committed{pool="PS Survivor Space",} 4.3515904E7
jvm_memory_pool_bytes_committed{pool="PS Old Gen",} 7.16177408E8
# HELP jvm_memory_pool_bytes_max Max bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_max gauge
jvm_memory_pool_bytes_max{pool="Code Cache",} 2.5165824E8
jvm_memory_pool_bytes_max{pool="Metaspace",} -1.0
jvm_memory_pool_bytes_max{pool="Compressed Class Space",} 1.073741824E9
jvm_memory_pool_bytes_max{pool="PS Eden Space",} 2.69484032E8
jvm_memory_pool_bytes_max{pool="PS Survivor Space",} 4.3515904E7
jvm_memory_pool_bytes_max{pool="PS Old Gen",} 7.16177408E8
# HELP jvm_threads_current Current thread count of a JVM
# TYPE jvm_threads_current gauge
jvm_threads_current 267.0
# HELP jvm_threads_daemon Daemon thread count of a JVM
# TYPE jvm_threads_daemon gauge
jvm_threads_daemon 227.0
# HELP jvm_threads_peak Peak thread count of a JVM
# TYPE jvm_threads_peak gauge
jvm_threads_peak 348.0
# HELP jvm_threads_started_total Started thread count of a JVM
# TYPE jvm_threads_started_total counter
jvm_threads_started_total 136788.0
# HELP jvm_threads_deadlocked Cycles of JVM-threads that are in deadlock waiting to acquire object monitors or ownable synchronizers
# TYPE jvm_threads_deadlocked gauge
jvm_threads_deadlocked 0.0
# HELP jvm_threads_deadlocked_monitor Cycles of JVM-threads that are in deadlock waiting to acquire object monitors
# TYPE jvm_threads_deadlocked_monitor gauge
jvm_threads_deadlocked_monitor 0.0
# HELP jvm_classes_loaded The number of classes that are currently loaded in the JVM
# TYPE jvm_classes_loaded gauge
jvm_classes_loaded 91341.0
# HELP jvm_classes_loaded_total The total number of classes that have been loaded since the JVM has started execution
# TYPE jvm_classes_loaded_total counter
jvm_classes_loaded_total 149315.0
# HELP jvm_classes_unloaded_total The total number of classes that have been unloaded since the JVM has started execution
# TYPE jvm_classes_unloaded_total counter
jvm_classes_unloaded_total 57974.0
```
**Examples:**
1. Cpu
<center><img src="cpu.png"/></center>

2. Memory
<center><img src="memory.png"/></center>

3. Dashboard Views
<center><img src="views.png"/></center>
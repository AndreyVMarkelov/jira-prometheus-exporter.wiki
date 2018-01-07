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

Note: For datacenter, please, use config scrape metrics. For example:
```
...
- targets: ['localhost:9090', 'localhost:9191']
labels:
    nodeId: node001
    ip: host1
...
```

**Metrics:**
```
# HELP jvm_memory_bytes_used Used bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_used gauge
jvm_memory_bytes_used{area="heap",} 3.28602968E8
jvm_memory_bytes_used{area="nonheap",} 3.60267616E8
# HELP jvm_memory_bytes_committed Committed (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_committed gauge
jvm_memory_bytes_committed{area="heap",} 5.14326528E8
jvm_memory_bytes_committed{area="nonheap",} 3.85712128E8
# HELP jvm_memory_bytes_max Max (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_max gauge
jvm_memory_bytes_max{area="heap",} 5.14326528E8
jvm_memory_bytes_max{area="nonheap",} -1.0
# HELP jvm_memory_pool_bytes_used Used bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_used gauge
jvm_memory_pool_bytes_used{pool="Code Cache",} 1.12837632E8
jvm_memory_pool_bytes_used{pool="Metaspace",} 2.19363256E8
jvm_memory_pool_bytes_used{pool="Compressed Class Space",} 2.8066728E7
jvm_memory_pool_bytes_used{pool="PS Eden Space",} 1.829152E7
jvm_memory_pool_bytes_used{pool="PS Survivor Space",} 0.0
jvm_memory_pool_bytes_used{pool="PS Old Gen",} 3.10311448E8
# HELP jvm_memory_pool_bytes_committed Committed bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_committed gauge
jvm_memory_pool_bytes_committed{pool="Code Cache",} 1.14622464E8
jvm_memory_pool_bytes_committed{pool="Metaspace",} 2.38145536E8
jvm_memory_pool_bytes_committed{pool="Compressed Class Space",} 3.2944128E7
jvm_memory_pool_bytes_committed{pool="PS Eden Space",} 1.3631488E8
jvm_memory_pool_bytes_committed{pool="PS Survivor Space",} 1.9922944E7
jvm_memory_pool_bytes_committed{pool="PS Old Gen",} 3.58088704E8
# HELP jvm_memory_pool_bytes_max Max bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_max gauge
jvm_memory_pool_bytes_max{pool="Code Cache",} 2.5165824E8
jvm_memory_pool_bytes_max{pool="Metaspace",} -1.0
jvm_memory_pool_bytes_max{pool="Compressed Class Space",} 1.073741824E9
jvm_memory_pool_bytes_max{pool="PS Eden Space",} 1.37887744E8
jvm_memory_pool_bytes_max{pool="PS Survivor Space",} 1.9922944E7
jvm_memory_pool_bytes_max{pool="PS Old Gen",} 3.58088704E8
# HELP jvm_info JVM version info
# TYPE jvm_info gauge
jvm_info{version="1.8.0_111-b14",vendor="Oracle Corporation",} 1.0
# HELP jira_issue_update_count Issue Update Count
# TYPE jira_issue_update_count counter
jira_issue_update_count{projectKey="AAA",issueKey="AAA-1",eventType="Issue Created",username="admin",} 1.0
# HELP jira_issue_view_count Issue View Count
# TYPE jira_issue_view_count counter
# HELP jira_user_login_count User Login Count
# TYPE jira_user_login_count counter
jira_user_login_count{username="admin",} 1.0
# HELP jira_user_logout_count User Logout Count
# TYPE jira_user_logout_count counter
# HELP jira_dashboard_view_count Dashboard View Count
# TYPE jira_dashboard_view_count counter
jira_dashboard_view_count{dashboardId="10000",username="",} 2.0
# HELP jira_request_duration_on_path Request duration on path
# TYPE jira_request_duration_on_path histogram
jira_request_duration_on_path_bucket{path="/projects",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.025",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.05",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.075",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.1",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.25",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.5",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="0.75",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="1.0",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="2.5",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="5.0",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="7.5",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="10.0",} 0.0
jira_request_duration_on_path_bucket{path="/projects",le="+Inf",} 2.0
jira_request_duration_on_path_count{path="/projects",} 2.0
jira_request_duration_on_path_sum{path="/projects",} 29.890913065
jira_request_duration_on_path_bucket{path="/browse",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.025",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.05",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.075",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.1",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.25",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.5",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="0.75",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="1.0",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="2.5",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="5.0",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="7.5",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="10.0",} 0.0
jira_request_duration_on_path_bucket{path="/browse",le="+Inf",} 2.0
jira_request_duration_on_path_count{path="/browse",} 2.0
jira_request_duration_on_path_sum{path="/browse",} 27.333329718
jira_request_duration_on_path_bucket{path="/secure",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/secure",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/secure",le="0.025",} 1.0
jira_request_duration_on_path_bucket{path="/secure",le="0.05",} 1.0
jira_request_duration_on_path_bucket{path="/secure",le="0.075",} 1.0
jira_request_duration_on_path_bucket{path="/secure",le="0.1",} 1.0
jira_request_duration_on_path_bucket{path="/secure",le="0.25",} 3.0
jira_request_duration_on_path_bucket{path="/secure",le="0.5",} 5.0
jira_request_duration_on_path_bucket{path="/secure",le="0.75",} 6.0
jira_request_duration_on_path_bucket{path="/secure",le="1.0",} 6.0
jira_request_duration_on_path_bucket{path="/secure",le="2.5",} 10.0
jira_request_duration_on_path_bucket{path="/secure",le="5.0",} 12.0
jira_request_duration_on_path_bucket{path="/secure",le="7.5",} 12.0
jira_request_duration_on_path_bucket{path="/secure",le="10.0",} 12.0
jira_request_duration_on_path_bucket{path="/secure",le="+Inf",} 14.0
jira_request_duration_on_path_count{path="/secure",} 14.0
jira_request_duration_on_path_sum{path="/secure",} 41.758103651
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.005",} 4.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.01",} 5.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.025",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.05",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.075",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.1",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.25",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.5",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.75",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="1.0",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="2.5",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="5.0",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="7.5",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="10.0",} 6.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="+Inf",} 6.0
jira_request_duration_on_path_count{path="/favicon.ico",} 6.0
jira_request_duration_on_path_sum{path="/favicon.ico",} 0.033220585000000004
jira_request_duration_on_path_bucket{path="/rest",le="0.005",} 16.0
jira_request_duration_on_path_bucket{path="/rest",le="0.01",} 23.0
jira_request_duration_on_path_bucket{path="/rest",le="0.025",} 37.0
jira_request_duration_on_path_bucket{path="/rest",le="0.05",} 47.0
jira_request_duration_on_path_bucket{path="/rest",le="0.075",} 48.0
jira_request_duration_on_path_bucket{path="/rest",le="0.1",} 48.0
jira_request_duration_on_path_bucket{path="/rest",le="0.25",} 50.0
jira_request_duration_on_path_bucket{path="/rest",le="0.5",} 55.0
jira_request_duration_on_path_bucket{path="/rest",le="0.75",} 59.0
jira_request_duration_on_path_bucket{path="/rest",le="1.0",} 61.0
jira_request_duration_on_path_bucket{path="/rest",le="2.5",} 71.0
jira_request_duration_on_path_bucket{path="/rest",le="5.0",} 72.0
jira_request_duration_on_path_bucket{path="/rest",le="7.5",} 72.0
jira_request_duration_on_path_bucket{path="/rest",le="10.0",} 72.0
jira_request_duration_on_path_bucket{path="/rest",le="+Inf",} 72.0
jira_request_duration_on_path_count{path="/rest",} 72.0
jira_request_duration_on_path_sum{path="/rest",} 28.786025662
jira_request_duration_on_path_bucket{path="/images",le="0.005",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.01",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.025",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.05",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.075",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.1",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.25",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.5",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="0.75",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="1.0",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="2.5",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="5.0",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="7.5",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="10.0",} 8.0
jira_request_duration_on_path_bucket{path="/images",le="+Inf",} 8.0
jira_request_duration_on_path_count{path="/images",} 8.0
jira_request_duration_on_path_sum{path="/images",} 0.012513169
jira_request_duration_on_path_bucket{path="/download",le="0.005",} 2860.0
jira_request_duration_on_path_bucket{path="/download",le="0.01",} 3736.0
jira_request_duration_on_path_bucket{path="/download",le="0.025",} 4617.0
jira_request_duration_on_path_bucket{path="/download",le="0.05",} 5106.0
jira_request_duration_on_path_bucket{path="/download",le="0.075",} 5366.0
jira_request_duration_on_path_bucket{path="/download",le="0.1",} 5543.0
jira_request_duration_on_path_bucket{path="/download",le="0.25",} 5789.0
jira_request_duration_on_path_bucket{path="/download",le="0.5",} 5899.0
jira_request_duration_on_path_bucket{path="/download",le="0.75",} 5982.0
jira_request_duration_on_path_bucket{path="/download",le="1.0",} 6041.0
jira_request_duration_on_path_bucket{path="/download",le="2.5",} 6103.0
jira_request_duration_on_path_bucket{path="/download",le="5.0",} 6109.0
jira_request_duration_on_path_bucket{path="/download",le="7.5",} 6109.0
jira_request_duration_on_path_bucket{path="/download",le="10.0",} 6109.0
jira_request_duration_on_path_bucket{path="/download",le="+Inf",} 6109.0
jira_request_duration_on_path_count{path="/download",} 6109.0
jira_request_duration_on_path_sum{path="/download",} 368.61445897700014
jira_request_duration_on_path_bucket{path="/plugins",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.025",} 2.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.05",} 5.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.075",} 7.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.1",} 7.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.25",} 8.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.5",} 8.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.75",} 8.0
jira_request_duration_on_path_bucket{path="/plugins",le="1.0",} 8.0
jira_request_duration_on_path_bucket{path="/plugins",le="2.5",} 10.0
jira_request_duration_on_path_bucket{path="/plugins",le="5.0",} 10.0
jira_request_duration_on_path_bucket{path="/plugins",le="7.5",} 10.0
jira_request_duration_on_path_bucket{path="/plugins",le="10.0",} 10.0
jira_request_duration_on_path_bucket{path="/plugins",le="+Inf",} 11.0
jira_request_duration_on_path_count{path="/plugins",} 11.0
jira_request_duration_on_path_sum{path="/plugins",} 17.674491432000003
jira_request_duration_on_path_bucket{path="/",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.025",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.05",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.075",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.1",} 1.0
jira_request_duration_on_path_bucket{path="/",le="0.25",} 1.0
jira_request_duration_on_path_bucket{path="/",le="0.5",} 2.0
jira_request_duration_on_path_bucket{path="/",le="0.75",} 2.0
jira_request_duration_on_path_bucket{path="/",le="1.0",} 2.0
jira_request_duration_on_path_bucket{path="/",le="2.5",} 2.0
jira_request_duration_on_path_bucket{path="/",le="5.0",} 2.0
jira_request_duration_on_path_bucket{path="/",le="7.5",} 2.0
jira_request_duration_on_path_bucket{path="/",le="10.0",} 2.0
jira_request_duration_on_path_bucket{path="/",le="+Inf",} 3.0
jira_request_duration_on_path_count{path="/",} 3.0
jira_request_duration_on_path_sum{path="/",} 20.752798365
# HELP jira_total_issues_gauge Total Issues Per Project Gauge
# TYPE jira_total_issues_gauge gauge
jira_total_issues_gauge{projectKey="AAA",} 1.0
# HELP jvm_gc_collection_seconds Time spent in a given JVM garbage collector in seconds.
# TYPE jvm_gc_collection_seconds summary
jvm_gc_collection_seconds_count{gc="PS Scavenge",} 337.0
jvm_gc_collection_seconds_sum{gc="PS Scavenge",} 11.18
jvm_gc_collection_seconds_count{gc="PS MarkSweep",} 17.0
jvm_gc_collection_seconds_sum{gc="PS MarkSweep",} 9.124
# HELP jvm_threads_current Current thread count of a JVM
# TYPE jvm_threads_current gauge
jvm_threads_current 87.0
# HELP jvm_threads_daemon Daemon thread count of a JVM
# TYPE jvm_threads_daemon gauge
jvm_threads_daemon 75.0
# HELP jvm_threads_peak Peak thread count of a JVM
# TYPE jvm_threads_peak gauge
jvm_threads_peak 104.0
# HELP jvm_threads_started_total Started thread count of a JVM
# TYPE jvm_threads_started_total counter
jvm_threads_started_total 153.0
# HELP jvm_threads_deadlocked Cycles of JVM-threads that are in deadlock waiting to acquire object monitors or ownable synchronizers
# TYPE jvm_threads_deadlocked gauge
jvm_threads_deadlocked 0.0
# HELP jvm_threads_deadlocked_monitor Cycles of JVM-threads that are in deadlock waiting to acquire object monitors
# TYPE jvm_threads_deadlocked_monitor gauge
jvm_threads_deadlocked_monitor 0.0
# HELP jvm_classes_loaded The number of classes that are currently loaded in the JVM
# TYPE jvm_classes_loaded gauge
jvm_classes_loaded 41111.0
# HELP jvm_classes_loaded_total The total number of classes that have been loaded since the JVM has started execution
# TYPE jvm_classes_loaded_total counter
jvm_classes_loaded_total 41257.0
# HELP jvm_classes_unloaded_total The total number of classes that have been unloaded since the JVM has started execution
# TYPE jvm_classes_unloaded_total counter
jvm_classes_unloaded_total 146.0
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 559.41
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.514124829591E9
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 536.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 1048576.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 4.612902912E9
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 1.372782592E9
```
**Examples:**
1. Cpu
<center><img src="cpu.png"/></center>

2. Memory
<center><img src="memory.png"/></center>

3. Dashboard Views
<center><img src="views.png"/></center>
The JIRA plugin _Prometheus Exporter For JIRA_ exposes JIRA JVM and issue metrics for pull by [Prometheus](https://prometheus.io/).

**Installation and upgrade:**

Open JIRA's plug-in manager, and in the Find new add-ons section search for Copy To Clipboard and click Install. Alternatively, you can start from the Atlassian Marketplace page of [Prometheus Exporter For JIRA](https://marketplace.atlassian.com/plugins/ru.andreymarkelov.atlas.plugins.prom-jira-exporter).

**Usage:**

After plugin is successfully installed the following link can be used to expose metrics: _<baseurl>/plugins/servlet/prometheus/metrics_

The _prometheus.yml_ settings looks like:
```
scrape_configs:
  - job_name: 'jira'
    scheme: https # change to http if don't you have https
    metrics_path: '/jira/plugins/servlet/prometheus/metrics'
    static_configs:
      - targets: ['myhost:2990'] # Jira host and port you serve
```

Optionally you can configure secret token to allow access only by token. On _JIRA Administration > Add-Ons_ locate and click _Prometheus Exporter Settings_. In opened window specify secret token. The scrape URL will be then: _<baseurl>/plugins/servlet/prometheus/metrics?token=secrettoken_. See, example:
<center><img src="prom-sett2.png"/></center>

then prometheus.yml settings should looks like:
```
  - job_name: 'jira'
    scheme: https # change to http if don't you have https
    metrics_path: '/jira/plugins/servlet/prometheus/metrics'
    params:
         token: ['1234567890'] # I'd reccomend use 128 symbol lenght long [A-Za-z0-9]
    static_configs:
      - targets: ['myhost:2990'] # Jira host and port you serve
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
# HELP jira_issue_update_count Issue Update Count
# TYPE jira_issue_update_count counter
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
jira_request_duration_on_path_sum{path="/projects",} 48.539807143000004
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
jira_request_duration_on_path_bucket{path="/browse",le="+Inf",} 1.0
jira_request_duration_on_path_count{path="/browse",} 1.0
jira_request_duration_on_path_sum{path="/browse",} 27.299632695
jira_request_duration_on_path_bucket{path="/secure",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/secure",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/secure",le="0.025",} 2.0
jira_request_duration_on_path_bucket{path="/secure",le="0.05",} 2.0
jira_request_duration_on_path_bucket{path="/secure",le="0.075",} 3.0
jira_request_duration_on_path_bucket{path="/secure",le="0.1",} 4.0
jira_request_duration_on_path_bucket{path="/secure",le="0.25",} 8.0
jira_request_duration_on_path_bucket{path="/secure",le="0.5",} 13.0
jira_request_duration_on_path_bucket{path="/secure",le="0.75",} 14.0
jira_request_duration_on_path_bucket{path="/secure",le="1.0",} 15.0
jira_request_duration_on_path_bucket{path="/secure",le="2.5",} 20.0
jira_request_duration_on_path_bucket{path="/secure",le="5.0",} 22.0
jira_request_duration_on_path_bucket{path="/secure",le="7.5",} 24.0
jira_request_duration_on_path_bucket{path="/secure",le="10.0",} 24.0
jira_request_duration_on_path_bucket{path="/secure",le="+Inf",} 25.0
jira_request_duration_on_path_count{path="/secure",} 25.0
jira_request_duration_on_path_sum{path="/secure",} 50.25028671900001
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.005",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.01",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.025",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.05",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.075",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.1",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.25",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.5",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="0.75",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="1.0",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="2.5",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="5.0",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="7.5",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="10.0",} 9.0
jira_request_duration_on_path_bucket{path="/favicon.ico",le="+Inf",} 9.0
jira_request_duration_on_path_count{path="/favicon.ico",} 9.0
jira_request_duration_on_path_sum{path="/favicon.ico",} 0.009251563
jira_request_duration_on_path_bucket{path="/rest",le="0.005",} 13.0
jira_request_duration_on_path_bucket{path="/rest",le="0.01",} 32.0
jira_request_duration_on_path_bucket{path="/rest",le="0.025",} 51.0
jira_request_duration_on_path_bucket{path="/rest",le="0.05",} 64.0
jira_request_duration_on_path_bucket{path="/rest",le="0.075",} 68.0
jira_request_duration_on_path_bucket{path="/rest",le="0.1",} 69.0
jira_request_duration_on_path_bucket{path="/rest",le="0.25",} 73.0
jira_request_duration_on_path_bucket{path="/rest",le="0.5",} 79.0
jira_request_duration_on_path_bucket{path="/rest",le="0.75",} 83.0
jira_request_duration_on_path_bucket{path="/rest",le="1.0",} 91.0
jira_request_duration_on_path_bucket{path="/rest",le="2.5",} 103.0
jira_request_duration_on_path_bucket{path="/rest",le="5.0",} 110.0
jira_request_duration_on_path_bucket{path="/rest",le="7.5",} 111.0
jira_request_duration_on_path_bucket{path="/rest",le="10.0",} 111.0
jira_request_duration_on_path_bucket{path="/rest",le="+Inf",} 111.0
jira_request_duration_on_path_count{path="/rest",} 111.0
jira_request_duration_on_path_sum{path="/rest",} 58.90480857299998
jira_request_duration_on_path_bucket{path="/images",le="0.005",} 12.0
jira_request_duration_on_path_bucket{path="/images",le="0.01",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.025",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.05",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.075",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.1",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.25",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.5",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="0.75",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="1.0",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="2.5",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="5.0",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="7.5",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="10.0",} 13.0
jira_request_duration_on_path_bucket{path="/images",le="+Inf",} 13.0
jira_request_duration_on_path_count{path="/images",} 13.0
jira_request_duration_on_path_sum{path="/images",} 0.020706202
jira_request_duration_on_path_bucket{path="/download",le="0.005",} 2996.0
jira_request_duration_on_path_bucket{path="/download",le="0.01",} 4148.0
jira_request_duration_on_path_bucket{path="/download",le="0.025",} 5353.0
jira_request_duration_on_path_bucket{path="/download",le="0.05",} 6154.0
jira_request_duration_on_path_bucket{path="/download",le="0.075",} 6621.0
jira_request_duration_on_path_bucket{path="/download",le="0.1",} 6943.0
jira_request_duration_on_path_bucket{path="/download",le="0.25",} 7645.0
jira_request_duration_on_path_bucket{path="/download",le="0.5",} 7882.0
jira_request_duration_on_path_bucket{path="/download",le="0.75",} 8014.0
jira_request_duration_on_path_bucket{path="/download",le="1.0",} 8123.0
jira_request_duration_on_path_bucket{path="/download",le="2.5",} 8314.0
jira_request_duration_on_path_bucket{path="/download",le="5.0",} 8343.0
jira_request_duration_on_path_bucket{path="/download",le="7.5",} 8346.0
jira_request_duration_on_path_bucket{path="/download",le="10.0",} 8347.0
jira_request_duration_on_path_bucket{path="/download",le="+Inf",} 8347.0
jira_request_duration_on_path_count{path="/download",} 8347.0
jira_request_duration_on_path_sum{path="/download",} 881.3605769849994
jira_request_duration_on_path_bucket{path="/plugins",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.01",} 1.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.025",} 4.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.05",} 6.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.075",} 7.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.1",} 7.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.25",} 9.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.5",} 11.0
jira_request_duration_on_path_bucket{path="/plugins",le="0.75",} 12.0
jira_request_duration_on_path_bucket{path="/plugins",le="1.0",} 12.0
jira_request_duration_on_path_bucket{path="/plugins",le="2.5",} 13.0
jira_request_duration_on_path_bucket{path="/plugins",le="5.0",} 13.0
jira_request_duration_on_path_bucket{path="/plugins",le="7.5",} 13.0
jira_request_duration_on_path_bucket{path="/plugins",le="10.0",} 13.0
jira_request_duration_on_path_bucket{path="/plugins",le="+Inf",} 14.0
jira_request_duration_on_path_count{path="/plugins",} 14.0
jira_request_duration_on_path_sum{path="/plugins",} 24.368188934000006
jira_request_duration_on_path_bucket{path="/",le="0.005",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.01",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.025",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.05",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.075",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.1",} 0.0
jira_request_duration_on_path_bucket{path="/",le="0.25",} 1.0
jira_request_duration_on_path_bucket{path="/",le="0.5",} 1.0
jira_request_duration_on_path_bucket{path="/",le="0.75",} 1.0
jira_request_duration_on_path_bucket{path="/",le="1.0",} 1.0
jira_request_duration_on_path_bucket{path="/",le="2.5",} 2.0
jira_request_duration_on_path_bucket{path="/",le="5.0",} 2.0
jira_request_duration_on_path_bucket{path="/",le="7.5",} 2.0
jira_request_duration_on_path_bucket{path="/",le="10.0",} 2.0
jira_request_duration_on_path_bucket{path="/",le="+Inf",} 3.0
jira_request_duration_on_path_count{path="/",} 3.0
jira_request_duration_on_path_sum{path="/",} 12.104267004
# HELP jira_total_issues_gauge Issues Gauge
# TYPE jira_total_issues_gauge gauge
jira_total_issues_gauge 0.0
# HELP jira_total_sessions_gauge Sessions Gauge
# TYPE jira_total_sessions_gauge gauge
jira_total_sessions_gauge 1.0
# HELP jira_authorized_sessions_gauge Authorized Sessions Gauge
# TYPE jira_authorized_sessions_gauge gauge
jira_authorized_sessions_gauge 1.0
# HELP jira_total_attachment_size_gauge Total Attachments Size Gauge
# TYPE jira_total_attachment_size_gauge gauge
jira_total_attachment_size_gauge 0.0
# HELP jira_total_cluster_nodes_gauge Total Cluster Nodes Gauge
# TYPE jira_total_cluster_nodes_gauge gauge
jira_total_cluster_nodes_gauge 0.0
# HELP jira_all_users_gauge All Users Gauge
# TYPE jira_all_users_gauge gauge
jira_all_users_gauge 1.0
# HELP jira_active_users_gauge Active Users Gauge
# TYPE jira_active_users_gauge gauge
jira_active_users_gauge 1.0
# HELP jira_allowed_users_gauge Allowed Users Gauge
# TYPE jira_allowed_users_gauge gauge
jira_allowed_users_gauge -1.0
# HELP jira_maintenance_expiry_days_gauge Maintenance Expiry Days Gauge
# TYPE jira_maintenance_expiry_days_gauge gauge
jira_maintenance_expiry_days_gauge 3.0
# HELP jira_dbcp_num_active_gauge DBCP Number Of Active Connections Gauge
# TYPE jira_dbcp_num_active_gauge gauge
jira_dbcp_num_active_gauge -1.0
# HELP jira_dbcp_num_idle_gauge DBCP Number Of Idle Connections Gauge
# TYPE jira_dbcp_num_idle_gauge gauge
jira_dbcp_num_idle_gauge -1.0
# HELP jira_dbcp_max_active_gauge DBCP Max Number Of Connections Gauge
# TYPE jira_dbcp_max_active_gauge gauge
jira_dbcp_max_active_gauge -1.0
# HELP jira_db_connections_gauge DB Number Of Connections Gauge
# TYPE jira_db_connections_gauge gauge
jira_db_connections_gauge 7409.0
# HELP jira_db_borrowed_connections_gauge DB Number Of Borrowed Connections Gauge
# TYPE jira_db_borrowed_connections_gauge gauge
jira_db_borrowed_connections_gauge 0.0
# HELP jira_db_reads_gauge DB Number Of Reads Gauge
# TYPE jira_db_reads_gauge gauge
jira_db_reads_gauge 292.0
# HELP jira_db_writes_gauge DB Number Of Writes Gauge
# TYPE jira_db_writes_gauge gauge
jira_db_writes_gauge 215.0
# HELP jira_web_requests_gauge Number Of Web Requests Gauge
# TYPE jira_web_requests_gauge gauge
jira_web_requests_gauge 1028342.0
# HELP jira_rest_requests_gauge Number Of Rest Requests Gauge
# TYPE jira_rest_requests_gauge gauge
jira_rest_requests_gauge -1.0
# HELP jira_concurrent_requests_gauge Number Of Concurrent Requests Gauge
# TYPE jira_concurrent_requests_gauge gauge
jira_concurrent_requests_gauge 1.0
# HELP jira_http_session_objects_gauge Number Of Http Session Objects Gauge
# TYPE jira_http_session_objects_gauge gauge
jira_http_session_objects_gauge 6.0
# HELP jvm_uptime_gauge JVM Uptime Gauge
# TYPE jvm_uptime_gauge gauge
jvm_uptime_gauge 2547283.0
# HELP jvm_classes_loaded The number of classes that are currently loaded in the JVM
# TYPE jvm_classes_loaded gauge
jvm_classes_loaded 39797.0
# HELP jvm_classes_loaded_total The total number of classes that have been loaded since the JVM has started execution
# TYPE jvm_classes_loaded_total counter
jvm_classes_loaded_total 40228.0
# HELP jvm_classes_unloaded_total The total number of classes that have been unloaded since the JVM has started execution
# TYPE jvm_classes_unloaded_total counter
jvm_classes_unloaded_total 431.0
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total 697.03
# HELP process_start_time_seconds Start time of the process since unix epoch in seconds.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.521982233519E9
# HELP process_open_fds Number of open file descriptors.
# TYPE process_open_fds gauge
process_open_fds 529.0
# HELP process_max_fds Maximum number of open file descriptors.
# TYPE process_max_fds gauge
process_max_fds 4096.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 4.407447552E9
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
process_resident_memory_bytes 1.274011648E9
# HELP jvm_gc_collection_seconds Time spent in a given JVM garbage collector in seconds.
# TYPE jvm_gc_collection_seconds summary
jvm_gc_collection_seconds_count{gc="PS Scavenge",} 363.0
jvm_gc_collection_seconds_sum{gc="PS Scavenge",} 20.641
jvm_gc_collection_seconds_count{gc="PS MarkSweep",} 19.0
jvm_gc_collection_seconds_sum{gc="PS MarkSweep",} 18.899
# HELP jvm_info JVM version info
# TYPE jvm_info gauge
jvm_info{version="1.8.0_111-b14",vendor="Oracle Corporation",runtime="Java(TM) SE Runtime Environment",} 1.0
# HELP jvm_buffer_pool_used_bytes Used bytes of a given JVM buffer pool.
# TYPE jvm_buffer_pool_used_bytes gauge
jvm_buffer_pool_used_bytes{pool="direct",} 393216.0
jvm_buffer_pool_used_bytes{pool="mapped",} 355024.0
# HELP jvm_buffer_pool_capacity_bytes Bytes capacity of a given JVM buffer pool.
# TYPE jvm_buffer_pool_capacity_bytes gauge
jvm_buffer_pool_capacity_bytes{pool="direct",} 393216.0
jvm_buffer_pool_capacity_bytes{pool="mapped",} 355024.0
# HELP jvm_buffer_pool_used_buffers Used buffers of a given JVM buffer pool.
# TYPE jvm_buffer_pool_used_buffers gauge
jvm_buffer_pool_used_buffers{pool="direct",} 16.0
jvm_buffer_pool_used_buffers{pool="mapped",} 2.0
# HELP jvm_memory_bytes_used Used bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_used gauge
jvm_memory_bytes_used{area="heap",} 3.51798768E8
jvm_memory_bytes_used{area="nonheap",} 3.55964328E8
# HELP jvm_memory_bytes_committed Committed (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_committed gauge
jvm_memory_bytes_committed{area="heap",} 4.93355008E8
jvm_memory_bytes_committed{area="nonheap",} 3.8043648E8
# HELP jvm_memory_bytes_max Max (bytes) of a given JVM memory area.
# TYPE jvm_memory_bytes_max gauge
jvm_memory_bytes_max{area="heap",} 4.93355008E8
jvm_memory_bytes_max{area="nonheap",} -1.0
# HELP jvm_memory_bytes_init Initial bytes of a given JVM memory area.
# TYPE jvm_memory_bytes_init gauge
jvm_memory_bytes_init{area="heap",} 1.34217728E8
jvm_memory_bytes_init{area="nonheap",} 2555904.0
# HELP jvm_memory_pool_bytes_used Used bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_used gauge
jvm_memory_pool_bytes_used{pool="Code Cache",} 1.14635968E8
jvm_memory_pool_bytes_used{pool="Metaspace",} 2.1408684E8
jvm_memory_pool_bytes_used{pool="Compressed Class Space",} 2.724152E7
jvm_memory_pool_bytes_used{pool="PS Eden Space",} 4.4283048E7
jvm_memory_pool_bytes_used{pool="PS Survivor Space",} 2195456.0
jvm_memory_pool_bytes_used{pool="PS Old Gen",} 3.05320264E8
# HELP jvm_memory_pool_bytes_committed Committed bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_committed gauge
jvm_memory_pool_bytes_committed{pool="Code Cache",} 1.15933184E8
jvm_memory_pool_bytes_committed{pool="Metaspace",} 2.32390656E8
jvm_memory_pool_bytes_committed{pool="Compressed Class Space",} 3.211264E7
jvm_memory_pool_bytes_committed{pool="PS Eden Space",} 1.32644864E8
jvm_memory_pool_bytes_committed{pool="PS Survivor Space",} 2621440.0
jvm_memory_pool_bytes_committed{pool="PS Old Gen",} 3.58088704E8
# HELP jvm_memory_pool_bytes_max Max bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_max gauge
jvm_memory_pool_bytes_max{pool="Code Cache",} 2.5165824E8
jvm_memory_pool_bytes_max{pool="Metaspace",} -1.0
jvm_memory_pool_bytes_max{pool="Compressed Class Space",} 1.073741824E9
jvm_memory_pool_bytes_max{pool="PS Eden Space",} 1.54140672E8
jvm_memory_pool_bytes_max{pool="PS Survivor Space",} 2621440.0
jvm_memory_pool_bytes_max{pool="PS Old Gen",} 3.58088704E8
# HELP jvm_memory_pool_bytes_init Initial bytes of a given JVM memory pool.
# TYPE jvm_memory_pool_bytes_init gauge
jvm_memory_pool_bytes_init{pool="Code Cache",} 2555904.0
jvm_memory_pool_bytes_init{pool="Metaspace",} 0.0
jvm_memory_pool_bytes_init{pool="Compressed Class Space",} 0.0
jvm_memory_pool_bytes_init{pool="PS Eden Space",} 3.407872E7
jvm_memory_pool_bytes_init{pool="PS Survivor Space",} 5242880.0
jvm_memory_pool_bytes_init{pool="PS Old Gen",} 8.9653248E7
# HELP jvm_threads_current Current thread count of a JVM
# TYPE jvm_threads_current gauge
jvm_threads_current 93.0
# HELP jvm_threads_daemon Daemon thread count of a JVM
# TYPE jvm_threads_daemon gauge
jvm_threads_daemon 83.0
# HELP jvm_threads_peak Peak thread count of a JVM
# TYPE jvm_threads_peak gauge
jvm_threads_peak 94.0
# HELP jvm_threads_started_total Started thread count of a JVM
# TYPE jvm_threads_started_total counter
jvm_threads_started_total 173.0
# HELP jvm_threads_deadlocked Cycles of JVM-threads that are in deadlock waiting to acquire object monitors or ownable synchronizers
# TYPE jvm_threads_deadlocked gauge
jvm_threads_deadlocked 0.0
# HELP jvm_threads_deadlocked_monitor Cycles of JVM-threads that are in deadlock waiting to acquire object monitors
# TYPE jvm_threads_deadlocked_monitor gauge
jvm_threads_deadlocked_monitor 0.0
```
**Examples:**
1. Cpu
<center><img src="cpu.png"/></center>

2. Memory
<center><img src="memory.png"/></center>

3. Dashboard Views
<center><img src="views.png"/></center>
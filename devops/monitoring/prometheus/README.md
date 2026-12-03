# Prometheus

## Introduction

quick start for prometheus monitoring tools
From

- http://docs.grafana.org/features/datasources/prometheus/
- http://docs.grafana.org/installation/behind_proxy/
- https://prometheus.io/docs/querying/examples/
- https://prometheus.io/docs/visualization/grafana/#installing
- https://www.digitalocean.com/community/tutorials/how-to-use-prometheus-to-monitor-your-ubuntu-14-04-server

## Global architecture

![NRPE_Direct_Checks](images/NRPE_Direct_Checks.png)

### Sub projects

- Prometheus serveur : collect and store metrics, expose API, evaluate alerting rules
- alert manager : aggregade and deduplicate alerts , send notification
- Exporters and clients : exports metrics from machine and application

### Metric

- Description / TYPE / Name value

ex :

```text
# HELP go_memstats_alloc_bytes_total Total number of bytes allocated, even if freed.
# TYPE go_memstats_alloc_bytes_total counter
go_memstats_alloc_bytes_total 1.289432e+06  
```

- it's time series labels : times series = metric name + labels
- samples : times-series + timestamps (milleseconds) + float value
- no down sampling, we can use an external storage (influx DB)

#### PromQL

- syntax : request_total
- request_total{op="read"}     //instantanous vector
- request_total{op="read"}[5m] //range vector (last 5 minutes)
- rate (failure_total[5]) / rate (request_total_total[5m])

### basic design

- exporter : use to collect metrics with a service not designed to be used with prometheus
- services : designed to be used directly by prometheus
- Prometheus : service discovery (k8s, files,...), retrieval of informations, alerting rules => send message to alert manager, API (for grafana), and a local storage

## Installation

### Step 1 — Installing Prometheus Server

First, create a new directory to store all the files you download in this tutorial and move to it.

    mkdir ~/Downloads
    cd ~/Downloads

Use wget to download the latest build of the Prometheus server and time-series database from GitHub.

    wget "https://github.com/prometheus/prometheus/releases/download/0.15.1/prometheus-0.15.1.linux-amd64.tar.gz"

The Prometheus monitoring system consists of several components, each of which needs to be installed separately. Keeping all the components inside one parent directory is a good idea, so create one, and an additional subdirectory to store all the binaries of the Prometheus server.

    mkdir -p ~/Prometheus/server

Enter the directory you just created.

    cd ~/Prometheus/server

Use tar to extract prometheus-0.15.1.linux-amd64.tar.gz.

    tar -xvzf ~/Downloads/prometheus-0.15.1.linux-amd64.tar.gz

This completes the installation of Prometheus server. Verify the installation by typing in:

**/prometheus -version**

You should see the following message on your screen:
Prometheus output

prometheus, version 0.15.1 (branch: master, revision: 64349aa)
  build user:       julius@julius-thinkpad
  build date:       20150727-17:56:00
  go version:       1.4.2

### Step 2 — Installing Node Exporter

Prometheus was developed for the purpose of monitoring web services. In order to monitor the metrics of your Ubuntu server, you should install a tool called Node Exporter. Node Exporter, as its name suggests, exports lots of metrics (such as disk I/O statistics, CPU load, memory usage, network statistics, and more) in a format Prometheus understands.

Create a new directory called node_exporter inside the Prometheus directory, and get inside it:

    mkdir -p ~/Prometheus/node_exporter
    cd ~/Prometheus/node_exporter

Use wget to download the latest build of Node Exporter which is available on GitHub, and place it in the Downloads directory.

    wget https://github.com/prometheus/node_exporter/releases/download/0.11.0/node_exporter-0.11.0.linux-amd64.tar.gz -O ~/Downloads/node_exporter-0.11.0.linux-amd64.tar.gz

You can now use the tar command to extract node_exporter-0.11.0.linux-amd64.tar.gz.

    tar -xvzf ~/Downloads/node_exporter-0.11.0.linux-amd64.tar.gz

### Step 3 — Running Node Exporter as a Service

To make it easy to start and stop Node Exporter, let us now convert it into a service.

Create a soft link to the node_exporter binary in /usr/bin.

    sudo ln -s ~/Prometheus/node_exporter/node_exporter /usr/bin

Use nano or your favorite text editor to create an Upstart configuration file called node_exporter.conf.

    sudo nano /etc/init/node_exporter.conf

This file should contain the link to the node_exporter executable, and also specify when the executable should be started. Accordingly, add the following code:
/etc/init/node_exporter.conf

**Run node_exporter**

 start on startup

 script
   /usr/bin/node_exporter
 end script

At this point, Node Exporter is available as a service which can be started using the service command:

    sudo service node_exporter start

After Node Exporter starts, use a browser to view its web interface available at http://your_server_ip:9100/metrics. You should see a page with a lot of text:
http://your_server_ip:9100/metrics excerpt

# HELP go_gc_duration_seconds A summary of the GC invocation durations.

# TYPE go_gc_duration_seconds summary

```text
go_gc_duration_seconds{quantile="0"} 0.00023853100000000002
go_gc_duration_seconds{quantile="0.25"} 0.00023998700000000002
go_gc_duration_seconds{quantile="0.5"} 0.00028122
```

1. . .

### Step 4 — Starting Prometheus Server

Enter the directory where you installed the Prometheus server:

cd ~/Prometheus/server

Before you start Prometheus, you must first create a configuration file for it called prometheus.yml.

    nano ~/Prometheus/server/prometheus.yml

Copy the following code into the file.
~/Prometheus/server/prometheus.yml

scrape_configs:

- job_name: "node"
    scrape_interval: "15s"
    target_groups:
  - targets: ['localhost:9100']

This creates a scrape_configs section and defines a job called node. It includes the URL of your Node Exporter's web interface in its array of targets. The scrape_interval is set to 15 seconds so that Prometheus scrapes the metrics once every fifteen seconds.

You could name your job anything you want, but calling it "node" allows you to use the default console templates of Node Exporter.

Save the file and exit.

Start the Prometheus server as a background process.

    nohup ./prometheus > prometheus.log 2>&1 &

Note that you redirected the output of the Prometheus server to a file called prometheus.log. You can view the last few lines of the file using the tail command:

    tail ~/Prometheus/server/prometheus.log

Once the server is ready, you will see the following messages in the file:
prometheus.log excerpt

```text
INFO[0000] Starting target manager...         file=targetmanager.go line=75
INFO[0000] Listening on :9090                 file=web.go line=118
```

Use a browser to visit Prometheus's homepage available at http://your_server_ip:9090. You'll see the following homepage.

Prometheus Homepage

To make sure that Prometheus is scraping data from Node Exporter, click on the Graph tab at the top of the page. On the page that opens, type in the name of a metric (like node_procs_running, for example) in the text field that says Expression. Then, press the blue Execute button. Click Graph (next to Console) just below, and you should see a graph for that metric:

Prometheus Graph

Prometheus has console templates that let you view graphs of a few commonly used metrics. These console template are accessible only if you set the value of job_name to node in Prometheus's configuration.

Visit http://your_server_ip:9090/consoles/node.html to access the Node Console and click on your server, localhost:9100, to view its metrics:

Node Console

### Step 5 — Installing grafana

Note : promdash is deprecated

For the full Grafana installation instructions, see the official Grafana documentation.

![grafana](images/grafana_prometheus.png)

As an example, on Linux, installing Grafana could look like this:

# Download and unpack Grafana from binary tar (adjust version as appropriate).

 curl -L -O https://grafanarel.s3.amazonaws.com/builds/grafana-2.5.0.linux-x64.tar.gz
 tar zxf grafana-2.5.0.linux-x64.tar.gz

# Start Grafana.

 cd grafana-2.5.0/
**/bin/grafana-server web**

### Proxy configuration

#### NGINX

Take care of ending / in input and output configuration

---

```text
server {
        listen 10.0.0.6:8080 ;
        listen localhost:8080 ;
        error_log /tmp/nginx.log error;
        if ($http_x_forwarded_proto = '') {
                        set $http_x_forwarded_proto  $scheme;
        }
        client_max_body_size 0;
        location /prometheus {
                proxy_pass              http://10.0.0.6:9090;
                proxy_next_upstream error timeout invalid_header http_500 http_502  http_503 http_504;
                proxy_set_header        X-Forwarded-Port  $server_port;
                proxy_set_header        X-Forwarded-Proto $http_x_forwarded_proto;
                proxy_set_header        Host            $host;
                proxy_set_header        X-Forwarded-For   $proxy_add_x_forwarded_for;
        }
        location /metrics {
                proxy_pass              http://10.0.0.6:9100;
                proxy_next_upstream error timeout invalid_header http_500 http_502  http_503 http_504;
                proxy_set_header        X-Forwarded-Port  $server_port;
                proxy_set_header        X-Forwarded-Proto $http_x_forwarded_proto;
                proxy_set_header        Host            $host;
                proxy_set_header        X-Forwarded-For   $proxy_add_x_forwarded_for;
        }
        location /grafana/  {
                proxy_pass              http://10.0.0.6:3000/;
                proxy_next_upstream error timeout invalid_header http_500 http_502  http_503 http_504;
                proxy_set_header        X-Forwarded-Port  $server_port;
                proxy_set_header        X-Forwarded-Proto $http_x_forwarded_proto;
                proxy_set_header        Host            $host;
                proxy_set_header        X-Forwarded-For   $proxy_add_x_forwarded_for;
        }
}
---
```

#### Prometheus and grafana

**to start promotheus**

```text
export DATABASE_URL=sqlite3:$HOME/prometheus/databases/mydb.sqlite3
 nohup ./prometheus -web.external-url http://<TheHostWhereYouStartNginx>:8080/prometheus/ &
```

**In grafana configuration file (default.ini)**

# The public facing domain name used to access grafana from a browser

 domain = <TheHostWhereYouStartNginx>

# Redirect to correct domain if host header does not match domain

# Prevents DNS rebinding attacks

 enforce_domain = false

# The full public facing url

 root_url = %(protocol)s://%(domain)s:8080/grafana

**to start grafana**

```text
export RAILS_ENV=production
nohup  ./bin/grafana-server web &
```

## Query examples/

### using the UI to test queries

![prometheus](images/prometheus.png)

### Simple time series selection

Return all time series with the metric http_requests_total:

 http_requests_total

Return all time series with the metric http_requests_total and the given job and handler labels:

 http_requests_total{job="apiserver", handler="/api/comments"}

Return a whole range of time (in this case 5 minutes) for the same vector, making it a range vector:

 http_requests_total{job="apiserver", handler="/api/comments"}[5m]

Note that an expression resulting in a range vector cannot be graphed directly, but viewed in the tabular ("Console") view of the expression browser.

### Using regular expressions

you could select time series only for jobs whose name match a certain pattern, in this case, all jobs that end with server. Note that this does a substring match, not a full string match:

 http_requests_total{job=~"server$"}

To select all HTTP status codes except 4xx ones, you could run:

 http_requests_total{status!~"^4..$"}

### Using functions, operators, etc.

Return the per-second rate for all time series with the http_requests_total metric name, as measured over the last 5 minutes:

 rate(http_requests_total[5m])

Assuming that the http_requests_total time series all have the labels job (fanout by job name) and instance (fanout by instance of the job), we might want to sum over the rate of all instances, so we get fewer output time series, but still preserve the job dimension:

 sum(rate(http_requests_total[5m])) by (job)

If we have two different metrics with the same dimensional labels, we can apply binary operators to them and elements on both sides with the same label set will get matched and propagated to the output. For example, this expression returns the unused memory in MiB for every instance (on a fictional cluster scheduler exposing these metrics about the instances it runs):

 (instance_memory_limit_bytes - instance_memory_usage_bytes) / 1024 / 1024

The same expression, but summed by application, could be written like this:

 sum(
  instance_memory_limit_bytes - instance_memory_usage_bytes
 ) by (app, proc) / 1024 / 1024

If the same fictional cluster scheduler exposed CPU usage metrics like the following for every instance:

```text
instance_cpu_time_ns{app="lion", proc="web", rev="34d0f99", env="prod", job="cluster-manager"}
instance_cpu_time_ns{app="elephant", proc="worker", rev="34d0f99", env="prod", job="cluster-manager"}
instance_cpu_time_ns{app="turtle", proc="api", rev="4d3a513", env="prod", job="cluster-manager"}
instance_cpu_time_ns{app="fox", proc="widget", rev="4d3a513", env="prod", job="cluster-manager"}
```

We could get the top 3 CPU users grouped by application (app) and process type (proc) like this:

 topk(3, sum(rate(instance_cpu_time_ns[5m])) by (app, proc))

Assuming this metric contains one time series per running instance, you could count the number of running instances per application like this:

 count(instance_cpu_time_ns) by (app)

### Variables definition

You can define several variables. Variables are ordered so you can use one to filter and to compute a second one.

The variable cluster can be defined as :  label_values(rabbitmq_node_mem_alarm,cluster)

The variable node can be defined as : label_values(rabbitmq_node_mem_alarm{cluster="$cluster"},instance)

Warning, the filters and variables can be computed once or at dashboard load, or more often.

## Using it

### magic pages

http://<yourproxyIP>:8080/prometheus/consoles/node.html

#### promotheus configuration

example of configuration file

# my global config

 global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.

# scrape_timeout is set to the global default (10s).

# Attach these labels to any time series or alerts when communicating with

# external systems (federation, remote storage, Alertmanager).

  external_labels:
      monitor: 'codelab-monitor'

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.

 rule_files:

# - "first.rules"

# - "second.rules"

# A scrape configuration containing exactly one endpoint to scrape:

# Here it's Prometheus itself.

 scrape_configs:

- job_name: "node"
  static_configs:
- targets: ['localhost:9100', 'ip1:9100','ip2:9100']

Note : identation and jobname "node" is important to benefit from predifined template

### Adding data source

Open the side menu by clicking the Grafana icon in the top header.
In the side menu under the Dashboards link you should find a link named Data Sources.
Click the + Add data source button in the top header.
Select Prometheus from the Type dropdown.
> **Note:** If you’re not seeing the Data Sources link in your side menu it means that your current user does not have the Admin role for the current organization.

**Data source options**

| Name | Description |
| --- | --- |
| Name | The data source name. This is how you refer to the data source in panels & queries. |
| Default | Default data source means that it will be pre-selected for new panels. |
| Url | The http protocol, ip and port of you Prometheus server (default port is usually 9090) |
| Access | Proxy = access via Grafana backend, Direct = access directly from browser. |
| Basic Auth | Enable basic authentication to the Prometheus data source. |
| User | Name of your Prometheus user |
| Password | Database user’s password |

**Query editor**

Open a graph in edit mode by click the title > Edit (or by pressing e key while hovering over panel).

![Query Editor](images/prometheus_query_editor.png)

| Name | Description |
| --- | --- |
| Query expression | Prometheus query expression, check out the Prometheus documentation. |
| Legend format | Controls the name of the time series, using name or pattern. For example {{hostname}} will be replaced with label value for the label hostname. |
| Min step | Set a lower limit for the Prometheus step option. Step controls how big the jumps are when the Prometheus query engine performs range queries. Sadly there is no official prometheus documentation to link to for this very important option. |
| Resolution | Controls the step option. Small steps create high-resolution graphs but can be slow over larger time ranges, lowering the resolution can speed things up. 1/2 will try to set step option to generate 1 data point for every other pixel. A value of 1/10 will try to set step option so there is a data point every 10 pixels.Metric lookup |
| Format as | (New in v4.3) Switch between Table & Time series. Table format will only work in the Table panel. |

### template

https://prometheus.io/docs/visualization/template_examples/

## Personal dashboard

### RAbbit MQ

```text
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": "-- Grafana --",
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "description": "Statistics from the RabbitMQ management interface covering Erlang processes, run queue, file descriptors and memory usage",
  "editable": true,
  "gnetId": 1165,
  "graphTooltip": 1,
  "id": 3,
  "iteration": 1558623021943,
  "links": [],
  "panels": [
    {
      "aliasColors": {},
      "bars": true,
      "dashLength": 10,
      "dashes": false,
      "datasource": "Prometheus",
      "editable": true,
      "error": false,
      "fill": 1,
      "grid": {},
      "gridPos": {
        "h": 7,
        "w": 16,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "interval": ">10s",
      "isNew": true,
      "legend": {
        "avg": true,
        "current": false,
        "max": true,
        "min": false,
        "show": true,
        "total": false,
        "values": true
      },
      "lines": false,
      "linewidth": 2,
      "links": [],
      "nullPointMode": "connected",
      "percentage": false,
      "pointradius": 1,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "rabbitmq_queues",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Run Queue",
      "tooltip": {
        "msResolution": false,
        "shared": true,
        "sort": 0,
        "value_type": "cumulative"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "cacheTimeout": null,
      "colorBackground": false,
      "colorValue": true,
      "colors": [
        "rgba(245, 54, 54, 0.9)",
        "rgba(237, 129, 40, 0.89)",
        "rgba(50, 172, 45, 0.97)"
      ],
      "datasource": "Prometheus",
      "decimals": null,
      "editable": true,
      "error": false,
      "format": "bytes",
      "gauge": {
        "maxValue": 100,
        "minValue": 0,
        "show": false,
        "thresholdLabels": false,
        "thresholdMarkers": true
      },
      "gridPos": {
        "h": 7,
        "w": 4,
        "x": 16,
        "y": 0
      },
      "id": 2,
      "interval": null,
      "isNew": true,
      "links": [],
      "mappingType": 1,
      "mappingTypes": [
        {
          "name": "value to text",
          "value": 1
        },
        {
          "name": "range to text",
          "value": 2
        }
      ],
      "maxDataPoints": 100,
      "nullPointMode": "connected",
      "nullText": null,
      "postfix": "",
      "postfixFontSize": "50%",
      "prefix": "",
      "prefixFontSize": "50%",
      "rangeMaps": [
        {
          "from": "null",
          "text": "N/A",
          "to": "null"
        }
      ],
      "sparkline": {
        "fillColor": "rgba(31, 118, 189, 0.18)",
        "full": true,
        "lineColor": "rgb(31, 120, 193)",
        "show": true
      },
      "tableColumn": "",
      "targets": [
        {
          "expr": "rabbitmq_node_disk_free",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "A"
        }
      ],
      "thresholds": "1,10",
      "title": "Disk Free",
      "type": "singlestat",
      "valueFontSize": "80%",
      "valueMaps": [
        {
          "op": "=",
          "text": "N/A",
          "value": "null"
        }
      ],
      "valueName": "avg"
    },
    {
      "cacheTimeout": null,
      "colorBackground": false,
      "colorValue": false,
      "colors": [
        "rgba(245, 54, 54, 0.9)",
        "rgba(237, 129, 40, 0.89)",
        "rgba(50, 172, 45, 0.97)"
      ],
      "datasource": "Prometheus",
      "editable": true,
      "error": false,
      "format": "none",
      "gauge": {
        "maxValue": 100,
        "minValue": 0,
        "show": false,
        "thresholdLabels": false,
        "thresholdMarkers": true
      },
      "gridPos": {
        "h": 7,
        "w": 4,
        "x": 20,
        "y": 0
      },
      "id": 3,
      "interval": null,
      "isNew": true,
      "links": [],
      "mappingType": 1,
      "mappingTypes": [
        {
          "name": "value to text",
          "value": 1
        },
        {
          "name": "range to text",
          "value": 2
        }
      ],
      "maxDataPoints": 100,
      "nullPointMode": "connected",
      "nullText": null,
      "postfix": "",
      "postfixFontSize": "50%",
      "prefix": "",
      "prefixFontSize": "50%",
      "rangeMaps": [
        {
          "from": "null",
          "text": "N/A",
          "to": "null"
        }
      ],
      "sparkline": {
        "fillColor": "rgba(31, 118, 189, 0.18)",
        "full": false,
        "lineColor": "rgb(31, 120, 193)",
        "show": false
      },
      "tableColumn": "",
      "targets": [
        {
          "expr": "sum(rabbitmq_up)",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "A"
        }
      ],
      "thresholds": "",
      "title": "Processors",
      "type": "singlestat",
      "valueFontSize": "80%",
      "valueMaps": [
        {
          "op": "=",
          "text": "N/A",
          "value": "null"
        }
      ],
      "valueName": "avg"
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "Prometheus",
      "editable": true,
      "error": false,
      "fill": 1,
      "grid": {},
      "gridPos": {
        "h": 7,
        "w": 8,
        "x": 0,
        "y": 7
      },
      "id": 4,
      "isNew": true,
      "legend": {
        "avg": false,
        "current": true,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": true
      },
      "lines": true,
      "linewidth": 2,
      "links": [],
      "nullPointMode": "connected",
      "percentage": false,
      "pointradius": 5,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "100*rabbitmq_fd_available/rabbitmq_fd_used",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "A"
        },
        {
          "expr": "",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "B"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "File Descriptors",
      "tooltip": {
        "msResolution": false,
        "shared": true,
        "sort": 0,
        "value_type": "cumulative"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 10,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "Prometheus",
      "editable": true,
      "error": false,
      "fill": 1,
      "grid": {},
      "gridPos": {
        "h": 7,
        "w": 8,
        "x": 8,
        "y": 7
      },
      "id": 5,
      "isNew": true,
      "legend": {
        "avg": false,
        "current": true,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": true
      },
      "lines": true,
      "linewidth": 2,
      "links": [],
      "nullPointMode": "connected",
      "percentage": false,
      "pointradius": 5,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "rabbitmq_node_mem_used",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "A"
        },
        {
          "expr": "rabbitmq_node_mem_limit",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "B"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Memory",
      "tooltip": {
        "msResolution": false,
        "shared": true,
        "sort": 0,
        "value_type": "cumulative"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "bytes",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "Prometheus",
      "editable": true,
      "error": false,
      "fill": 1,
      "grid": {},
      "gridPos": {
        "h": 7,
        "w": 8,
        "x": 16,
        "y": 7
      },
      "id": 6,
      "isNew": true,
      "legend": {
        "avg": false,
        "current": true,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": true
      },
      "lines": true,
      "linewidth": 2,
      "links": [],
      "nullPointMode": "connected",
      "percentage": false,
      "pointradius": 5,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "rabbitmq_fd_available",
          "format": "time_series",
          "intervalFactor": 1,
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Erlang processes",
      "tooltip": {
        "msResolution": false,
        "shared": true,
        "sort": 0,
        "value_type": "cumulative"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 10,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    }
  ],
  "refresh": "30s",
  "schemaVersion": 18,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": [
      {
        "current": {
          "text": "Prometheus",
          "value": "Prometheus"
        },
        "datasource": null,
        "hide": 0,
        "includeAll": false,
        "label": "Datasource",
        "multi": false,
        "name": "datasource",
        "options": [],
        "query": "prometheus",
        "refresh": 1,
        "regex": "",
        "skipUrlSync": false,
        "type": "datasource"
      },
      {
        "allValue": null,
        "current": {
          "text": "myrabbit@64baf0b27729",
          "value": "myrabbit@64baf0b27729"
        },
        "datasource": "Prometheus",
        "definition": "label_values(rabbitmq_node_mem_alarm,cluster)",
        "hide": 0,
        "includeAll": false,
        "label": "cluster",
        "multi": false,
        "name": "cluster",
        "options": [],
        "query": "label_values(rabbitmq_node_mem_alarm,cluster)",
        "refresh": 1,
        "regex": "",
        "skipUrlSync": false,
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      },
      {
        "allValue": null,
        "current": {
          "text": "rabbitmq:9419",
          "value": "rabbitmq:9419"
        },
        "datasource": "Prometheus",
        "definition": "label_values(rabbitmq_node_mem_alarm{cluster=\"$cluster\"},instance)",
        "hide": 0,
        "includeAll": false,
        "label": "instance",
        "multi": false,
        "name": "instance",
        "options": [
          {
            "selected": true,
            "text": "rabbitmq:9419",
            "value": "rabbitmq:9419"
          }
        ],
        "query": "label_values(rabbitmq_node_mem_alarm{cluster=\"$cluster\"},instance)",
        "refresh": 0,
        "regex": "",
        "skipUrlSync": false,
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      }
    ]
  },
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "timepicker": {
    "refresh_intervals": [
      "5s",
      "10s",
      "30s",
      "1m",
      "5m",
      "15m",
      "30m",
      "1h",
      "2h",
      "1d"
    ],
    "time_options": [
      "5m",
      "15m",
      "1h",
      "6h",
      "12h",
      "24h",
      "2d",
      "7d",
      "30d"
    ]
  },
  "timezone": "browser",
  "title": "RabbitMQ",
  "uid": "a2-uOYZZz",
  "version": 10
}
```

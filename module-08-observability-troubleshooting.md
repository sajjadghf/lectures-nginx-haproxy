# Module 8 — Observability & Troubleshooting

---

## Section 21: Logging & Monitoring

### 131. Access & Error Log Configuration

**Basic log configuration:**
```nginx
http {
    # Access log
    access_log /var/log/nginx/access.log combined;
    
    # Error log
    error_log /var/log/nginx/error.log warn;
    
    server {
        # Server-specific logs
        access_log /var/log/nginx/example.com.access.log;
        error_log /var/log/nginx/example.com.error.log;
        
        location /api/ {
            # Location-specific log
            access_log /var/log/nginx/api.access.log;
        }
        
        location /health {
            # Disable logging for health checks
            access_log off;
        }
    }
}
```

**Error log levels:**
```nginx
# Levels: debug, info, notice, warn, error, crit, alert, emerg
error_log /var/log/nginx/error.log debug;   # Very verbose
error_log /var/log/nginx/error.log info;    # Informational
error_log /var/log/nginx/error.log warn;    # Warnings (default)
error_log /var/log/nginx/error.log error;   # Errors only
error_log /var/log/nginx/error.log crit;    # Critical issues
```

**Conditional logging:**
```nginx
# Log only 5xx errors
map $status $loggable {
    ~^[23] 0;
    default 1;
}

server {
    access_log /var/log/nginx/errors.log combined if=$loggable;
}
```

---

### 132. Custom Log Formats

**Define custom formats:**
```nginx
http {
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';
    
    log_format detailed '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '"$http_referer" "$http_user_agent" '
                        'rt=$request_time uct="$upstream_connect_time" '
                        'uht="$upstream_header_time" urt="$upstream_response_time"';
    
    log_format timing '$remote_addr - $remote_user [$time_local] '
                      '"$request" $status $body_bytes_sent '
                      'request_time=$request_time '
                      'upstream_response_time=$upstream_response_time '
                      'upstream_connect_time=$upstream_connect_time '
                      'upstream_header_time=$upstream_header_time';
    
    log_format cache '$remote_addr - $remote_user [$time_local] '
                     '"$request" $status $body_bytes_sent '
                     'cache=$upstream_cache_status';
    
    server {
        access_log /var/log/nginx/access.log detailed;
    }
}
```

**Performance-focused format:**
```nginx
log_format performance '$time_iso8601 $request_time $upstream_response_time '
                       '$status "$request" $body_bytes_sent';
```

**Security-focused format:**
```nginx
log_format security '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    '$ssl_protocol $ssl_cipher '
                    '$http_x_forwarded_for';
```

---

### 133. JSON & Structured Logging

**JSON log format:**
```nginx
log_format json escape=json '{'
    '"time":"$time_iso8601",'
    '"remote_addr":"$remote_addr",'
    '"request_method":"$request_method",'
    '"request_uri":"$request_uri",'
    '"status":$status,'
    '"body_bytes_sent":$body_bytes_sent,'
    '"request_time":$request_time,'
    '"upstream_response_time":"$upstream_response_time",'
    '"upstream_connect_time":"$upstream_connect_time",'
    '"upstream_addr":"$upstream_addr",'
    '"http_referrer":"$http_referer",'
    '"http_user_agent":"$http_user_agent",'
    '"http_x_forwarded_for":"$http_x_forwarded_for"'
'}';

server {
    access_log /var/log/nginx/access.log json;
}
```

**Sample JSON output:**
```json
{
  "time": "2024-01-15T10:30:45+00:00",
  "remote_addr": "192.168.1.50",
  "request_method": "GET",
  "request_uri": "/api/users",
  "status": 200,
  "body_bytes_sent": 1234,
  "request_time": 0.125,
  "upstream_response_time": "0.120",
  "upstream_connect_time": "0.005",
  "upstream_addr": "10.0.0.10:8080",
  "http_referrer": "-",
  "http_user_agent": "curl/7.68.0",
  "http_x_forwarded_for": "-"
}
```

**Benefits of JSON logging:**
- Easy parsing by log aggregators
- Structured queries in Elasticsearch
- Better filtering and analysis
- Machine-readable format

---

### 134. Log Rotation & Management

**Logrotate configuration:**
```bash
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily                   # Rotate daily
    missingok              # Don't error if log is missing
    rotate 14              # Keep 14 days
    compress               # Compress old logs
    delaycompress          # Compress after 2nd rotation
    notifempty             # Don't rotate if empty
    create 0640 nginx adm  # Permissions for new log
    sharedscripts
    postrotate
        # Reopen log files
        if [ -f /var/run/nginx.pid ]; then
            kill -USR1 $(cat /var/run/nginx.pid)
        fi
    endscript
}
```

**Manual log rotation:**
```bash
# Move current log
mv /var/log/nginx/access.log /var/log/nginx/access.log.1

# Signal Nginx to reopen logs
nginx -s reopen

# Or send signal directly
kill -USR1 $(cat /var/run/nginx.pid)
```

**Size-based rotation:**
```bash
/var/log/nginx/*.log {
    size 100M              # Rotate when reaches 100MB
    rotate 5               # Keep 5 rotations
    compress
    postrotate
        kill -USR1 $(cat /var/run/nginx.pid)
    endscript
}
```

---

### 135. Real-Time Log Monitoring

**Tail logs:**
```bash
# Follow access log
tail -f /var/log/nginx/access.log

# Follow error log
tail -f /var/log/nginx/error.log

# Follow with filtering
tail -f /var/log/nginx/access.log | grep "POST"
tail -f /var/log/nginx/error.log | grep "error"

# Multiple files
tail -f /var/log/nginx/*.log
```

**Analyze logs in real-time:**
```bash
# Show 5xx errors
tail -f /var/log/nginx/access.log | awk '$9 >= 500'

# Show slow requests (>1s)
tail -f /var/log/nginx/access.log | awk '$NF > 1'

# Count requests per second
tail -f /var/log/nginx/access.log | awk '{print $4}' | uniq -c

# Show unique IPs
tail -f /var/log/nginx/access.log | awk '{print $1}' | sort -u
```

**GoAccess (terminal log analyzer):**
```bash
# Install
apt-get install goaccess

# Real-time dashboard
goaccess /var/log/nginx/access.log -o report.html --log-format=COMBINED --real-time-html

# Terminal interface
goaccess /var/log/nginx/access.log --log-format=COMBINED

# Monitor in browser
goaccess /var/log/nginx/access.log -o /var/www/html/report.html \
    --log-format=COMBINED --real-time-html --daemonize
```

---

### 136. Metrics & Statistics

**Nginx stub_status module:**
```nginx
server {
    listen 8080;
    server_name localhost;
    
    location /nginx_status {
        stub_status on;
        access_log off;
        allow 127.0.0.1;
        allow 192.168.1.0/24;
        deny all;
    }
}
```

**Output:**
```
Active connections: 291
server accepts handled requests
 16630948 16630948 31070465
Reading: 6 Writing: 179 Waiting: 106
```

**Explanation:**
- Active connections: Current connections (including waiting)
- accepts: Total accepted connections
- handled: Total handled connections
- requests: Total requests
- Reading: Reading request headers
- Writing: Writing response to clients
- Waiting: Keep-alive connections (idle)

**Parse with script:**
```bash
#!/bin/bash
# nginx_stats.sh

curl -s http://localhost:8080/nginx_status | awk '
    /Active/ {print "active_connections " $3}
    /Reading/ {print "reading " $2; print "writing " $4; print "waiting " $6}
    NR==3 {print "accepts " $1; print "handled " $2; print "requests " $3}
'
```

---

### 137. Prometheus Integration

**nginx-prometheus-exporter:**
```bash
# Install exporter
wget https://github.com/nginxinc/nginx-prometheus-exporter/releases/download/v0.11.0/nginx-prometheus-exporter_0.11.0_linux_amd64.tar.gz
tar -xzf nginx-prometheus-exporter_0.11.0_linux_amd64.tar.gz
mv nginx-prometheus-exporter /usr/local/bin/

# Run as service
cat > /etc/systemd/system/nginx-exporter.service << EOF
[Unit]
Description=Nginx Prometheus Exporter
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/nginx-prometheus-exporter \
    -nginx.scrape-uri=http://localhost:8080/nginx_status
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable nginx-exporter
systemctl start nginx-exporter

# Metrics available at http://localhost:9113/metrics
```

**Prometheus config:**
```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'nginx'
    static_configs:
      - targets: ['localhost:9113']
        labels:
          instance: 'web01'
```

**Key metrics exported:**
```
nginx_connections_active
nginx_connections_reading
nginx_connections_writing
nginx_connections_waiting
nginx_http_requests_total
nginx_up
```

---

### 138. Grafana Dashboards

**Import Nginx dashboard:**
```
1. Open Grafana
2. Dashboards → Import
3. Enter dashboard ID: 12708 (Nginx exporter dashboard)
4. Select Prometheus datasource
5. Import
```

**Custom dashboard queries:**
```promql
# Request rate
rate(nginx_http_requests_total[5m])

# Active connections
nginx_connections_active

# Connection states
nginx_connections_reading
nginx_connections_writing
nginx_connections_waiting

# Request rate by status
sum(rate(nginx_http_requests_total[5m])) by (status)

# 5xx error rate
sum(rate(nginx_http_requests_total{status=~"5.."}[5m]))
```

**Alert rules:**
```yaml
groups:
  - name: nginx_alerts
    interval: 30s
    rules:
      - alert: NginxDown
        expr: nginx_up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Nginx is down"
          
      - alert: NginxHighErrorRate
        expr: sum(rate(nginx_http_requests_total{status=~"5.."}[5m])) > 10
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High 5xx error rate"
```

---

### 139. ELK Stack Integration

**Filebeat configuration:**
```yaml
# /etc/filebeat/filebeat.yml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/nginx/access.log
    fields:
      log_type: nginx_access
    json.keys_under_root: true
    json.add_error_key: true
    
  - type: log
    enabled: true
    paths:
      - /var/log/nginx/error.log
    fields:
      log_type: nginx_error
    multiline.pattern: '^[0-9]{4}/[0-9]{2}/[0-9]{2}'
    multiline.negate: true
    multiline.match: after

output.elasticsearch:
  hosts: ["localhost:9200"]
  index: "nginx-%{+yyyy.MM.dd}"

setup.template.name: "nginx"
setup.template.pattern: "nginx-*"
setup.ilm.enabled: false
```

**Logstash pipeline:**
```ruby
# /etc/logstash/conf.d/nginx.conf
input {
  beats {
    port => 5044
  }
}

filter {
  if [fields][log_type] == "nginx_access" {
    json {
      source => "message"
    }
    
    mutate {
      convert => {
        "status" => "integer"
        "body_bytes_sent" => "integer"
        "request_time" => "float"
      }
    }
    
    date {
      match => ["time", "ISO8601"]
    }
    
    geoip {
      source => "remote_addr"
    }
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "nginx-access-%{+YYYY.MM.dd}"
  }
}
```

**Kibana visualizations:**
```
1. Request rate over time (Line chart)
2. Status code distribution (Pie chart)
3. Top 10 request URLs (Data table)
4. Response time percentiles (Line chart)
5. Geographic distribution (Map)
6. Top user agents (Tag cloud)
```

---

## Section 22: Debugging & Troubleshooting

### 140. Debug Logging

**Enable debug logging:**
```nginx
# Compile with debug support (check with nginx -V)
# --with-debug

# Enable debug log
error_log /var/log/nginx/debug.log debug;

# Debug specific connection
events {
    debug_connection 192.168.1.50;
    debug_connection 10.0.0.0/8;
}
```

**Debug output sample:**
```
2024/01/15 10:30:45 [debug] 12345#0: *1 http request line: "GET /api/users HTTP/1.1"
2024/01/15 10:30:45 [debug] 12345#0: *1 http uri: "/api/users"
2024/01/15 10:30:45 [debug] 12345#0: *1 http args: ""
2024/01/15 10:30:45 [debug] 12345#0: *1 http request method: "GET"
2024/01/15 10:30:45 [debug] 12345#0: *1 http cache key: "/api/users"
```

**Debug specific requests:**
```nginx
location /debug/ {
    error_log /var/log/nginx/debug.log debug;
    proxy_pass http://backend;
}
```

---

### 141. Common Error Messages

**"Connection refused":**
```
[error] connect() to 127.0.0.1:8080 failed (111: Connection refused)

Causes:
- Backend is down
- Wrong backend IP/port
- Firewall blocking connection

Debug:
telnet 127.0.0.1 8080
netstat -tlnp | grep 8080
```

**"Connection timed out":**
```
[error] upstream timed out (110: Connection timed out)

Causes:
- Backend too slow
- Network issues
- Timeout too short

Fix:
proxy_connect_timeout 10s;
proxy_send_timeout 60s;
proxy_read_timeout 60s;
```

**"Upstream prematurely closed connection":**
```
[error] upstream prematurely closed connection while reading response header

Causes:
- Backend crashed
- Backend timeout
- KeepAlive mismatch

Fix:
proxy_http_version 1.1;
proxy_set_header Connection "";
```

**"Cannot assign requested address":**
```
[alert] socket() failed (24: Too many open files)

Causes:
- File descriptor limit reached
- Too many connections

Fix:
# Increase limits
worker_rlimit_nofile 65535;
events {
    worker_connections 10240;
}

# System level
ulimit -n 65535
```

**"Could not build optimal proxy_headers_hash":**
```
[emerg] could not build optimal proxy_headers_hash

Fix:
http {
    proxy_headers_hash_max_size 1024;
    proxy_headers_hash_bucket_size 128;
}
```

---

### 142. Configuration Testing

**Test configuration:**
```bash
# Test config
nginx -t

# Test and show config
nginx -T

# Output:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**Common syntax errors:**
```nginx
# Missing semicolon
server_name example.com  # ERROR: missing ;

# Unclosed block
server {
    location / {
        proxy_pass http://backend;
    # ERROR: missing }
}

# Invalid directive
invalid_directive value;  # ERROR: unknown directive

# Duplicate server block
server {
    listen 80;
    server_name example.com;
}
server {
    listen 80;
    server_name example.com;  # WARNING: duplicate
}
```

**Validate before reload:**
```bash
# Safe reload script
#!/bin/bash
if nginx -t; then
    nginx -s reload
    echo "Configuration reloaded successfully"
else
    echo "Configuration test failed, not reloading"
    exit 1
fi
```

---

### 143. Request/Response Debugging

**Add debug headers:**
```nginx
location / {
    add_header X-Debug-Request-ID $request_id;
    add_header X-Debug-Backend $upstream_addr;
    add_header X-Debug-Response-Time $upstream_response_time;
    add_header X-Debug-Cache-Status $upstream_cache_status;
    
    proxy_pass http://backend;
}
```

**Test with curl:**
```bash
# Full headers
curl -I https://example.com

# Specific header
curl -I https://example.com | grep X-Debug

# Verbose output
curl -v https://example.com

# Timing info
curl -w "@curl-format.txt" -o /dev/null -s https://example.com

# curl-format.txt:
time_namelookup:  %{time_namelookup}\n
time_connect:     %{time_connect}\n
time_appconnect:  %{time_appconnect}\n
time_pretransfer: %{time_pretransfer}\n
time_redirect:    %{time_redirect}\n
time_starttransfer: %{time_starttransfer}\n
time_total:       %{time_total}\n
```

---

### 144. Performance Profiling

**Identify slow requests:**
```bash
# Find requests > 1s
awk '$NF > 1' /var/log/nginx/access.log

# Top 10 slowest requests
awk '{print $NF, $7}' /var/log/nginx/access.log | sort -nr | head -10

# Average response time
awk '{sum+=$NF; count++} END {print sum/count}' /var/log/nginx/access.log
```

**Upstream response time analysis:**
```nginx
log_format timing '$remote_addr - $remote_user [$time_local] '
                  '"$request" $status $body_bytes_sent '
                  'rt=$request_time uct="$upstream_connect_time" '
                  'uht="$upstream_header_time" urt="$upstream_response_time"';

access_log /var/log/nginx/timing.log timing;
```

**Analyze:**
```bash
# High upstream connect time (network/firewall issue)
grep "uct" /var/log/nginx/timing.log | awk -F'uct="' '{print $2}' | awk -F'"' '{print $1}' | sort -n

# High upstream response time (backend slow)
grep "urt" /var/log/nginx/timing.log | awk -F'urt="' '{print $2}' | awk -F'"' '{print $1}' | sort -n
```

---

### 145. Network Diagnostics

**Check connectivity:**
```bash
# TCP connection
telnet backend.example.com 80

# HTTP request
curl -v http://backend.example.com

# DNS resolution
dig backend.example.com
nslookup backend.example.com

# Trace route
traceroute backend.example.com
mtr backend.example.com
```

**Check listening ports:**
```bash
# All listening ports
netstat -tlnp

# Nginx specifically
netstat -tlnp | grep nginx

# Or with ss (modern)
ss -tlnp | grep nginx
```

**Check connections:**
```bash
# Active connections
netstat -an | grep :80 | wc -l

# Connection states
netstat -an | awk '/tcp/ {print $6}' | sort | uniq -c

# Connections per IP
netstat -an | grep :80 | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr
```

---

### 146. Distributed Tracing

**OpenTelemetry with Nginx:**
```nginx
# Load OpenTelemetry module (requires nginx-module-otel)
load_module modules/ngx_otel_module.so;

http {
    otel_exporter {
        endpoint localhost:4317;
    }
    
    otel_service_name nginx-frontend;
    otel_trace on;
    
    server {
        location / {
            otel_trace_context propagate;
            proxy_set_header traceparent $otel_trace_id;
            proxy_pass http://backend;
        }
    }
}
```

**Jaeger integration:**
```bash
# Run Jaeger
docker run -d --name jaeger \
    -p 5775:5775/udp \
    -p 6831:6831/udp \
    -p 6832:6832/udp \
    -p 5778:5778 \
    -p 16686:16686 \
    -p 14268:14268 \
    -p 14250:14250 \
    jaegertracing/all-in-one:latest

# Access UI: http://localhost:16686
```

---

### 147. Lab: Troubleshoot Common Issues

**Scenario 1: 502 Bad Gateway**

**Symptoms:**
```
HTTP/1.1 502 Bad Gateway
```

**Debug steps:**
```bash
# 1. Check error log
tail -f /var/log/nginx/error.log

# Look for:
# [error] connect() failed (111: Connection refused)
# [error] upstream prematurely closed connection

# 2. Check backend is running
curl http://backend:8080

# 3. Check upstream config
nginx -T | grep -A 10 "upstream backend"

# 4. Test backend directly
telnet backend 8080

# 5. Check firewall
iptables -L -n | grep 8080
```

**Fix:**
```nginx
# Increase timeouts
proxy_connect_timeout 10s;
proxy_send_timeout 60s;
proxy_read_timeout 60s;

# Add backup server
upstream backend {
    server primary:8080 max_fails=3 fail_timeout=30s;
    server backup:8080 backup;
}

# Enable next upstream
proxy_next_upstream error timeout http_502 http_503 http_504;
```

---

**Scenario 2: High latency**

**Symptoms:**
```
Requests taking 5-10 seconds
```

**Debug:**
```bash
# 1. Check timing in logs
awk '{print $NF, $7}' /var/log/nginx/access.log | sort -nr | head -20

# 2. Add timing log format
nginx -T | grep log_format

# 3. Monitor in real-time
tail -f /var/log/nginx/access.log | awk '{print $NF, $7}'

# 4. Check upstream response time
grep "upstream_response_time" /var/log/nginx/access.log

# 5. Profile backend
curl -w "@curl-format.txt" -o /dev/null -s http://backend:8080/api/slow
```

**Fix:**
```nginx
# Enable connection pooling
upstream backend {
    server backend:8080;
    keepalive 32;
    keepalive_requests 100;
    keepalive_timeout 60s;
}

location / {
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://backend;
}

# Enable caching
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m;

location /api/ {
    proxy_cache my_cache;
    proxy_cache_valid 200 10m;
    proxy_pass http://backend;
}
```

---

**Scenario 3: Connection limits reached**

**Symptoms:**
```
[alert] 1024 worker_connections are not enough
```

**Debug:**
```bash
# 1. Check current connections
netstat -an | grep :80 | wc -l

# 2. Check Nginx config
nginx -T | grep worker_connections

# 3. Check system limits
ulimit -n

# 4. Check open files
lsof -p $(cat /var/run/nginx.pid) | wc -l
```

**Fix:**
```nginx
# Increase worker connections
events {
    worker_connections 10240;
    use epoll;
}

# Increase file descriptor limit
worker_rlimit_nofile 20480;

# System level
# /etc/security/limits.conf
nginx soft nofile 65535
nginx hard nofile 65535

# Or in systemd service
# /lib/systemd/system/nginx.service
[Service]
LimitNOFILE=65535
```

---

**Scenario 4: SSL handshake failures**

**Symptoms:**
```
[error] SSL_do_handshake() failed (SSL: error:14094410:SSL routines:ssl3_read_bytes:sslv3 alert handshake failure)
```

**Debug:**
```bash
# 1. Test SSL connection
openssl s_client -connect example.com:443 -tls1_2

# 2. Check certificate
openssl x509 -in /etc/ssl/certs/example.com.crt -text -noout

# 3. Check cipher support
nmap --script ssl-enum-ciphers -p 443 example.com

# 4. Test with specific cipher
openssl s_client -connect example.com:443 -cipher ECDHE-RSA-AES128-GCM-SHA256
```

**Fix:**
```nginx
# Update SSL config
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers on;

# Check certificate chain
ssl_certificate /etc/ssl/certs/fullchain.pem;
ssl_certificate_key /etc/ssl/private/privkey.pem;
ssl_trusted_certificate /etc/ssl/certs/chain.pem;
```

---

## 🎯 Key Takeaways - Module 8

✅ **Structured logging:** JSON format enables better analysis and querying  
✅ **Prometheus + Grafana:** Real-time metrics and alerting for Nginx  
✅ **Debug logging:** Essential for troubleshooting connection and timeout issues  
✅ **Performance profiling:** Analyze request timing to identify bottlenecks  
✅ **ELK Stack:** Centralized log aggregation and visualization at scale  
✅ **Common errors:** 502/504 errors usually indicate backend connectivity issues  
✅ **Distributed tracing:** OpenTelemetry provides end-to-end request visibility  

---

**Next:** [Module 9 — Advanced Patterns](module-09-advanced-patterns.md)

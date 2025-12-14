# Module 2 — Nginx Deep Dive

---

## Section 4: Nginx Configuration Essentials

### 21. Configuration File Structure (nginx.conf)

**Standard locations:**
- **Main config:** `/etc/nginx/nginx.conf`
- **Site configs:** `/etc/nginx/sites-available/` and `/etc/nginx/sites-enabled/`
- **Conf.d:** `/etc/nginx/conf.d/` (for modular configs)

**Complete nginx.conf anatomy:**
```nginx
# Main context - Global directives
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

# Load dynamic modules
load_module modules/ngx_http_geoip_module.so;

# Events context - Connection processing
events {
    worker_connections 1024;
    use epoll;
    multi_accept on;
}

# HTTP context - Web server
http {
    # MIME types
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging format
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    
    access_log /var/log/nginx/access.log main;
    
    # Performance tuning
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript;
    
    # Include virtual hosts
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
    
    # Server context - Virtual host
    server {
        listen 80;
        server_name example.com www.example.com;
        root /var/www/html;
        index index.html index.htm;
        
        # Location context - Request routing
        location / {
            try_files $uri $uri/ =404;
        }
        
        location /api {
            proxy_pass http://backend;
        }
    }
}

# Stream context - TCP/UDP proxying
stream {
    upstream postgres {
        server 192.168.1.10:5432;
        server 192.168.1.11:5432;
    }
    
    server {
        listen 5432;
        proxy_pass postgres;
    }
}

# Mail context - Mail proxy (optional)
mail {
    server_name mail.example.com;
    auth_http localhost:9000/auth;
    
    server {
        listen 25;
        protocol smtp;
        proxy on;
    }
}
```

---

### 22. Context Hierarchy (main, events, http, server, location)

**Context inheritance:**
```
main
├── events
├── http
│   ├── upstream
│   ├── server
│   │   └── location
│   │       └── location (nested)
│   └── server
├── stream
│   ├── upstream
│   └── server
└── mail
    └── server
```

**Directive inheritance rules:**
- Child contexts **inherit** from parent contexts
- Child directives **override** parent directives
- Some directives are **context-specific**

**Example:**
```nginx
http {
    # Applies to all servers
    client_max_body_size 10m;
    
    server {
        # Overrides for this server only
        client_max_body_size 50m;
        
        location /uploads {
            # Overrides for this location only
            client_max_body_size 100m;
        }
    }
}
```

---

### 23. Core Directives & Parameters

**User & Process:**
```nginx
user nginx nginx;                    # User and group
worker_processes auto;               # Number of workers (auto = CPU cores)
worker_rlimit_nofile 65535;         # Max open files per worker
pid /var/run/nginx.pid;             # PID file location
```

**Error Logging:**
```nginx
# Levels: debug, info, notice, warn, error, crit, alert, emerg
error_log /var/log/nginx/error.log warn;
error_log /var/log/nginx/error.log error;  # Multiple logs allowed
error_log syslog:server=192.168.1.1 error; # Syslog
```

**Connection Processing:**
```nginx
events {
    worker_connections 4096;         # Max connections per worker
    use epoll;                       # Event method (epoll for Linux)
    multi_accept on;                 # Accept multiple connections at once
    accept_mutex off;                # Disable accept mutex (better for load)
}
```

**File I/O:**
```nginx
sendfile on;                         # Efficient file transfer (kernel space)
tcp_nopush on;                       # Send headers in one packet
tcp_nodelay on;                      # Don't buffer data-sends (TCP_NODELAY)
aio on;                              # Asynchronous I/O
directio 4m;                         # Direct I/O for files > 4MB
```

**Timeouts:**
```nginx
client_body_timeout 12s;            # Timeout for reading client body
client_header_timeout 12s;          # Timeout for reading client header
keepalive_timeout 65s;              # Keepalive connection timeout
send_timeout 10s;                   # Timeout for transmitting response
```

**Buffer Sizes:**
```nginx
client_body_buffer_size 16k;        # Buffer for client body
client_header_buffer_size 1k;       # Buffer for client headers
large_client_header_buffers 4 8k;   # Large headers (4 buffers of 8k)
client_max_body_size 100m;          # Max upload size
```

---

### 24. Configuration Testing & Validation

**Test configuration syntax:**
```bash
nginx -t
# Output: nginx: configuration file /etc/nginx/nginx.conf test is successful

# Verbose test
nginx -T
# Shows full configuration with included files
```

**Check configuration and print it:**
```bash
nginx -t -c /etc/nginx/nginx.conf
nginx -T | grep -A 10 "server {"
```

**Common validation errors:**
```bash
# Missing semicolon
nginx: [emerg] unexpected "}" in /etc/nginx/nginx.conf:45

# Invalid directive
nginx: [emerg] unknown directive "worker_process" in /etc/nginx/nginx.conf:2

# Duplicate server_name
nginx: [warn] conflicting server name "example.com" on 0.0.0.0:80
```

**Best practice: Always test before reload**
```bash
nginx -t && systemctl reload nginx || echo "Configuration error!"
```

---

### 25. Hot Reload & Graceful Restart

**Reload (recommended - no downtime):**
```bash
# Method 1: Signal
nginx -s reload

# Method 2: Systemctl
systemctl reload nginx

# Method 3: Kill signal
kill -HUP $(cat /var/run/nginx.pid)
```

**What happens during reload:**
```
1. Master reads new configuration
2. Starts new worker processes with new config
3. Old workers finish existing requests
4. Old workers gracefully shut down
5. New workers handle new requests
```

**Full restart (brief downtime):**
```bash
systemctl restart nginx
```

**Graceful shutdown:**
```bash
nginx -s quit           # Waits for workers to finish
systemctl stop nginx    # Same as above
```

**Fast shutdown:**
```bash
nginx -s stop           # Immediate shutdown
kill -TERM $(cat /var/run/nginx.pid)
```

**Reopen log files (for log rotation):**
```bash
nginx -s reopen
kill -USR1 $(cat /var/run/nginx.pid)
```

---

### 26. Include Files & Configuration Organization

**Modular configuration structure:**
```
/etc/nginx/
├── nginx.conf                 # Main config
├── mime.types                 # MIME type mappings
├── fastcgi_params             # FastCGI parameters
├── proxy_params               # Common proxy settings
├── conf.d/                    # Drop-in configs
│   ├── gzip.conf
│   ├── ssl.conf
│   └── security.conf
├── sites-available/           # Available sites
│   ├── example.com.conf
│   ├── api.example.com.conf
│   └── default.conf
└── sites-enabled/             # Enabled sites (symlinks)
    └── example.com.conf -> ../sites-available/example.com.conf
```

**Main nginx.conf:**
```nginx
http {
    include /etc/nginx/mime.types;
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

**conf.d/gzip.conf:**
```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_types
    text/plain
    text/css
    text/xml
    application/json
    application/javascript
    application/xml+rss
    application/rss+xml
    font/truetype
    font/opentype
    image/svg+xml;
```

**conf.d/security.conf:**
```nginx
# Hide Nginx version
server_tokens off;

# Clickjacking protection
add_header X-Frame-Options "SAMEORIGIN" always;

# XSS protection
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;

# HSTS (uncomment for production)
# add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

**sites-available/example.com.conf:**
```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;
    index index.html;
    
    access_log /var/log/nginx/example.com.access.log;
    error_log /var/log/nginx/example.com.error.log;
    
    include /etc/nginx/conf.d/security.conf;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Enable site:**
```bash
ln -s /etc/nginx/sites-available/example.com.conf \
      /etc/nginx/sites-enabled/example.com.conf

nginx -t && systemctl reload nginx
```

**Disable site:**
```bash
rm /etc/nginx/sites-enabled/example.com.conf
nginx -t && systemctl reload nginx
```

---

## Section 5: Worker Process Tuning

### 27. Worker Processes vs Worker Connections

**worker_processes:**
- Number of worker processes to spawn
- **Recommendation:** `auto` (matches CPU cores)
- Each worker is **single-threaded**

**worker_connections:**
- Max simultaneous connections **per worker**
- **Total capacity:** `worker_processes * worker_connections`

**Example:**
```nginx
worker_processes 4;

events {
    worker_connections 2048;
}

# Total capacity: 4 * 2048 = 8,192 concurrent connections
```

**Calculate optimal worker_connections:**
```bash
# Check system limits
ulimit -n
# Output: 1048576

# Calculate
# For reverse proxy: connections = worker_connections * 2 (client + backend)
# Recommended: Start with 1024-4096, tune based on load
```

**Set system limits:**
```nginx
# nginx.conf
worker_rlimit_nofile 65535;  # Nginx-specific limit

events {
    worker_connections 32768;   # Per worker
}
```

**System-wide limits (/etc/security/limits.conf):**
```
nginx soft nofile 65535
nginx hard nofile 65535
```

---

### 28. CPU Affinity & Multi-Core Optimization

**Bind workers to specific CPUs (reduce context switching):**

**Auto (recommended):**
```nginx
worker_processes auto;
worker_cpu_affinity auto;
```

**Manual binding:**
```nginx
# 4-core CPU
worker_processes 4;
worker_cpu_affinity 0001 0010 0100 1000;

# 8-core CPU
worker_processes 8;
worker_cpu_affinity 00000001 00000010 00000100 00001000
                    00010000 00100000 01000000 10000000;
```

**Check CPU affinity:**
```bash
ps -eo pid,comm,psr | grep nginx

# Output:
# 1234 nginx: master   0
# 1235 nginx: worker   0
# 1236 nginx: worker   1
# 1237 nginx: worker   2
# 1238 nginx: worker   3
```

**NUMA awareness (multi-socket servers):**
```bash
# Install numactl
apt-get install numactl

# Check NUMA topology
numactl --hardware
```

**Configuration for NUMA:**
```nginx
# Bind workers to specific NUMA nodes
worker_processes 16;
worker_cpu_affinity auto 0000000011111111 1111111100000000;
```

---

### 29. Event Models (epoll, kqueue, select)

**Available event models:**
- **epoll** (Linux, recommended)
- **kqueue** (FreeBSD, macOS)
- **select** (fallback, low performance)
- **poll** (better than select)
- **/dev/poll** (Solaris)
- **eventport** (Solaris 10)

**Configuration:**
```nginx
events {
    use epoll;  # Explicitly set (auto-detected by default)
    worker_connections 4096;
}
```

**Why epoll is best (Linux):**
- ✅ O(1) complexity (constant time)
- ✅ Handles thousands of connections efficiently
- ✅ Edge-triggered mode available
- ✅ No file descriptor limit

**Comparison:**

| Model | OS | Max FDs | Performance |
|-------|-----|---------|-------------|
| **epoll** | Linux | Unlimited | ✅ Excellent |
| **kqueue** | BSD/macOS | Unlimited | ✅ Excellent |
| select | All | 1024 | ❌ Poor |
| poll | Unix | Unlimited | ⚠️ Moderate |

**Verify current event method:**
```bash
nginx -V 2>&1 | grep -o 'event-method=[^ ]*'
```

---

### 30. Connection Processing Optimization

**Multi-accept:**
```nginx
events {
    multi_accept on;  # Accept all new connections at once
    worker_connections 4096;
}
```

**Benefits:**
- ✅ Reduces latency during traffic bursts
- ✅ Better CPU utilization
- ⚠️ Can cause uneven load distribution under very high load

**Accept mutex (legacy, disabled by default):**
```nginx
events {
    accept_mutex off;  # Modern kernels don't need this
}
```

**Connection processing flow:**
```
1. Client connects
2. Worker accepts connection (multi_accept)
3. Worker reads request (non-blocking)
4. Worker processes request
5. Worker sends response (non-blocking)
6. Worker closes or keeps connection alive
```

**Keepalive optimization:**
```nginx
http {
    keepalive_timeout 65s;      # How long to keep connection open
    keepalive_requests 100;     # Max requests per connection
}
```

**Upstream keepalive (backend connections):**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    
    keepalive 32;  # Keep 32 connections open per worker
}

server {
    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";  # Clear Connection header
    }
}
```

---

### 31. Memory Management

**Buffer configuration:**
```nginx
http {
    # Client buffers
    client_body_buffer_size 16k;       # Buffer for POST data
    client_header_buffer_size 1k;      # Buffer for headers
    large_client_header_buffers 4 8k;  # Large headers/cookies
    
    # Output buffers
    output_buffers 2 32k;              # Buffers for sending
    
    # Proxy buffers
    proxy_buffering on;
    proxy_buffer_size 4k;              # Buffer for response headers
    proxy_buffers 8 4k;                # Buffers for response body
    proxy_busy_buffers_size 8k;        # Buffers while sending to client
}
```

**Shared memory zones:**
```nginx
http {
    # Limit request zone (DDoS protection)
    limit_req_zone $binary_remote_addr zone=req_limit:10m rate=10r/s;
    
    # Limit connection zone
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;
    
    # Cache zone
    proxy_cache_path /var/cache/nginx
                     levels=1:2
                     keys_zone=my_cache:10m
                     max_size=1g
                     inactive=60m;
}
```

**Memory usage calculation:**
```
Per connection memory ≈ 4KB (buffers)
Worker memory = worker_connections * 4KB

Example:
4 workers * 4096 connections * 4KB = 64MB
Plus Nginx binary and shared zones ≈ 100MB total
```

**Monitor memory usage:**
```bash
ps aux | grep nginx | awk '{sum+=$6} END {print "Total memory: " sum/1024 " MB"}'
```

---

### 32. Lab: Optimize Worker Configuration

**Objective:** Configure optimal worker settings for your system

**Step 1: Check system resources**
```bash
# CPU cores
nproc
# Output: 4

# Open file limit
ulimit -n
# Output: 1024

# Memory
free -h
```

**Step 2: Create optimized configuration**
```nginx
# /etc/nginx/nginx.conf

user nginx;
worker_processes auto;  # Match CPU cores
worker_rlimit_nofile 65535;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    use epoll;
    worker_connections 8192;
    multi_accept on;
    accept_mutex off;
}

http {
    # Performance settings
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # Timeouts
    keepalive_timeout 65;
    keepalive_requests 100;
    
    # Buffers
    client_body_buffer_size 128k;
    client_max_body_size 10m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    output_buffers 1 32k;
    postpone_output 1460;
    
    # File cache
    open_file_cache max=10000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    include /etc/nginx/conf.d/*.conf;
}
```

**Step 3: Test and reload**
```bash
nginx -t
systemctl reload nginx
```

**Step 4: Verify worker processes**
```bash
ps aux | grep "nginx: worker"
# Should see one worker per CPU core
```

**Step 5: Benchmark**
```bash
# Install Apache Bench
apt-get install apache2-utils

# Test
ab -n 10000 -c 100 http://localhost/
```

**Expected results:**
```
Requests per second:    5000+ [#/sec]
Time per request:       20ms [mean]
Failed requests:        0
```

---

## Section 6: HTTP Server Configuration

### 33. Virtual Hosts (Server Blocks)

**Multiple sites on one server:**
```nginx
http {
    # Site 1
    server {
        listen 80;
        server_name example.com www.example.com;
        root /var/www/example.com;
        
        location / {
            index index.html;
        }
    }
    
    # Site 2
    server {
        listen 80;
        server_name api.example.com;
        
        location / {
            proxy_pass http://localhost:3000;
        }
    }
    
    # Site 3
    server {
        listen 80;
        server_name blog.example.com;
        root /var/www/blog;
        
        location / {
            try_files $uri $uri/ /index.php?$args;
        }
    }
}
```

**Multiple IPs:**
```nginx
server {
    listen 192.168.1.10:80;
    server_name site1.com;
    root /var/www/site1;
}

server {
    listen 192.168.1.11:80;
    server_name site2.com;
    root /var/www/site2;
}
```

**Multiple ports:**
```nginx
# HTTP
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS
server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
    
    root /var/www/html;
}
```

---

### 34. Server Names & Name Resolution

**Server name matching order:**
```nginx
# 1. Exact match
server {
    listen 80;
    server_name example.com;
}

# 2. Wildcard at start
server {
    listen 80;
    server_name *.example.com;
}

# 3. Wildcard at end
server {
    listen 80;
    server_name example.*;
}

# 4. Regex match
server {
    listen 80;
    server_name ~^(?<subdomain>.+)\.example\.com$;
}

# 5. Default server (no server_name match)
server {
    listen 80 default_server;
    server_name _;
    return 444;  # Close connection
}
```

**Wildcard examples:**
```nginx
# Matches: www.example.com, api.example.com, *.example.com
server_name *.example.com;

# Matches: example.com, example.net, example.org
server_name example.*;

# Matches: example.com only (most specific wins)
server_name example.com;
```

**Regex server names:**
```nginx
server {
    server_name ~^(?<subdomain>[^.]+)\.example\.com$;
    
    root /var/www/$subdomain;  # Use captured group
}

# Matches and serves:
# api.example.com → /var/www/api
# blog.example.com → /var/www/blog
```

**Server name hash optimization:**
```nginx
http {
    server_names_hash_bucket_size 64;  # Increase for long names
    server_names_hash_max_size 512;
}
```

---

### 35. Listen Directives & Port Binding

**Basic listen:**
```nginx
listen 80;                     # All IPv4 interfaces
listen [::]:80;                # All IPv6 interfaces
listen 192.168.1.10:80;       # Specific IP
listen 8080;                   # Custom port
```

**Listen parameters:**
```nginx
# Default server
listen 80 default_server;

# Enable HTTP/2
listen 443 ssl http2;

# Reuse port (SO_REUSEPORT - multiple workers can bind)
listen 80 reuseport;

# Set backlog
listen 80 backlog=4096;

# Deferred accept (Linux)
listen 80 deferred;

# Fast open (Linux 3.7+)
listen 80 fastopen=256;

# Combined
listen 443 ssl http2 default_server reuseport;
```

**IPv4 and IPv6:**
```nginx
server {
    listen 80;
    listen [::]:80;  # Explicit IPv6
    server_name example.com;
}

# OR (listen to both)
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=off;
}
```

**Unix domain socket:**
```nginx
server {
    listen unix:/var/run/nginx.sock;
    server_name localhost;
}

# Access via curl
# curl --unix-socket /var/run/nginx.sock http://localhost/
```

---

### 36. Root & Alias Directives

**root directive:**
```nginx
server {
    root /var/www/html;
    
    location /images/ {
        # Serves files from /var/www/html/images/
        # URL: /images/logo.png → /var/www/html/images/logo.png
    }
    
    location /downloads/ {
        root /var/files;
        # Serves from /var/files/downloads/
        # URL: /downloads/file.pdf → /var/files/downloads/file.pdf
    }
}
```

**alias directive:**
```nginx
server {
    location /static/ {
        alias /var/www/static-files/;
        # URL: /static/logo.png → /var/www/static-files/logo.png
        # Note: /static/ is REPLACED, not appended
    }
    
    location /images/ {
        alias /var/media/;
        # URL: /images/logo.png → /var/media/logo.png
    }
}
```

**root vs alias:**
```nginx
# root: appends location to path
location /downloads/ {
    root /var/www;  # → /var/www/downloads/file.txt
}

# alias: replaces location with path
location /downloads/ {
    alias /var/files/;  # → /var/files/file.txt
}
```

**Common mistake (alias without trailing slash):**
```nginx
# WRONG
location /images {
    alias /var/media;  # → /var/medialogo.png (broken)
}

# CORRECT
location /images/ {
    alias /var/media/;  # → /var/media/logo.png
}
```

---

### 37. Index Files & Autoindex

**Index directive:**
```nginx
server {
    root /var/www/html;
    index index.html index.htm index.php;
    
    location / {
        # Tries: index.html, index.htm, index.php
    }
}

location /docs/ {
    index README.md index.html;
}
```

**Autoindex (directory listing):**
```nginx
location /downloads/ {
    alias /var/files/;
    autoindex on;                    # Enable directory listing
    autoindex_exact_size off;        # Human-readable sizes (1.2M vs 1234567)
    autoindex_localtime on;          # Local time (vs UTC)
    autoindex_format html;           # html | xml | json | jsonp
}
```

**Autoindex example output:**
```html
Index of /downloads/
../
file1.pdf        15-Dec-2023 10:30    1.2M
file2.zip        14-Dec-2023 09:15    5.4M
document.docx    13-Dec-2023 14:20    120K
```

**Custom autoindex styling:**
```nginx
location /files/ {
    alias /var/www/files/;
    autoindex on;
    autoindex_exact_size off;
    
    add_before_body /autoindex_header.html;
    add_after_body /autoindex_footer.html;
}
```

**Disable index completely:**
```nginx
location / {
    index none;  # Or remove index directive
    autoindex off;
}
```

---

### 38. Default Servers & Catch-All

**Default server (handles requests with no matching server_name):**
```nginx
# Default server - returns 444 (close connection)
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    
    return 444;
}

# OR return error page
server {
    listen 80 default_server;
    server_name _;
    
    location / {
        return 403 "Direct IP access not allowed";
    }
}
```

**Catch-all for non-existent domains:**
```nginx
server {
    listen 80 default_server;
    server_name _;
    
    return 301 https://www.example.com$request_uri;
}
```

**SSL default server:**
```nginx
server {
    listen 443 ssl default_server;
    server_name _;
    
    ssl_certificate /etc/ssl/certs/default.crt;
    ssl_certificate_key /etc/ssl/private/default.key;
    
    return 444;
}
```

**Multiple default servers (different IPs):**
```nginx
# Default for 192.168.1.10
server {
    listen 192.168.1.10:80 default_server;
    return 403;
}

# Default for 192.168.1.11
server {
    listen 192.168.1.11:80 default_server;
    return 403;
}
```

---

## 🎯 Key Takeaways - Module 2

✅ **Configuration hierarchy:** main → events → http → server → location  
✅ **Worker tuning:** Set `worker_processes auto` and optimize `worker_connections`  
✅ **Event model:** Use `epoll` (Linux) for best performance  
✅ **Server blocks:** Virtual hosts enable multiple sites on one server  
✅ **Root vs alias:** root appends, alias replaces  
✅ **Default servers:** Catch unmatched requests with `default_server`  
✅ **Hot reload:** `nginx -s reload` for zero-downtime config updates  

---

**Next:** [Module 3 — Advanced Nginx Features](module-03-nginx-advanced.md)

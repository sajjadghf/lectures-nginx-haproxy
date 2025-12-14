# Module 5 — Performance & Optimization

---

## Section 13: Nginx Performance Tuning

### 77. Worker Process Optimization

**Optimal worker configuration:**
```nginx
# Match CPU cores
worker_processes auto;

# Bind workers to CPUs (reduce context switching)
worker_cpu_affinity auto;

# Increase file descriptor limit
worker_rlimit_nofile 65535;

events {
    # Max connections per worker
    worker_connections 8192;
    
    # Use efficient event model
    use epoll;  # Linux
    # use kqueue;  # BSD/macOS
    
    # Accept multiple connections
    multi_accept on;
}
```

**Calculate total capacity:**
```
Total connections = worker_processes × worker_connections
Example: 4 workers × 8192 = 32,768 concurrent connections

For reverse proxy (2 connections per request):
Actual capacity = 32,768 ÷ 2 = 16,384 clients
```

**System limits:**
```bash
# Check current limits
ulimit -n

# Set in /etc/security/limits.conf
nginx soft nofile 65535
nginx hard nofile 65535

# Set in systemd (if using systemd)
# /etc/systemd/system/nginx.service.d/override.conf
[Service]
LimitNOFILE=65535
```

---

### 78. Connection & Request Limits

**Rate limiting (requests per second):**
```nginx
http {
    # Define rate limit zone
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;
    
    server {
        location / {
            limit_req zone=general burst=20 nodelay;
            # Allow burst of 20 requests, then enforce 10r/s
        }
        
        location /api/ {
            limit_req zone=api burst=50;
            # API allows 100r/s with burst of 50
        }
    }
}
```

**Connection limiting:**
```nginx
http {
    # Limit concurrent connections per IP
    limit_conn_zone $binary_remote_addr zone=addr:10m;
    
    server {
        # Max 10 concurrent connections per IP
        limit_conn addr 10;
        
        location /downloads/ {
            # More restrictive for downloads
            limit_conn addr 2;
            limit_rate 500k;  # 500KB/s per connection
        }
    }
}
```

**Request size limits:**
```nginx
http {
    client_max_body_size 10m;        # Max upload size
    client_body_buffer_size 128k;    # Buffer size for request body
    client_header_buffer_size 1k;    # Header buffer
    large_client_header_buffers 4 8k; # Large headers
}
```

---

### 79. Buffer Size Tuning

**Client buffers:**
```nginx
http {
    # Request body
    client_body_buffer_size 128k;
    client_body_temp_path /var/nginx/client_body_temp 1 2;
    
    # Headers
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
    
    # Timeout for reading client data
    client_body_timeout 12s;
    client_header_timeout 12s;
}
```

**Proxy buffers:**
```nginx
location /api/ {
    proxy_pass http://backend;
    
    # Enable buffering
    proxy_buffering on;
    
    # Response header buffer
    proxy_buffer_size 4k;
    
    # Response body buffers
    proxy_buffers 8 4k;
    
    # Busy buffers (while sending to client)
    proxy_busy_buffers_size 8k;
    
    # Temp file size (if response > buffers)
    proxy_max_temp_file_size 1024m;
    proxy_temp_file_write_size 8k;
}
```

**FastCGI buffers (PHP):**
```nginx
location ~ \.php$ {
    fastcgi_pass unix:/var/run/php-fpm.sock;
    
    fastcgi_buffer_size 4k;
    fastcgi_buffers 8 4k;
    fastcgi_busy_buffers_size 8k;
    fastcgi_temp_file_write_size 8k;
}
```

---

### 80. Sendfile & TCP Optimizations

**File transfer optimization:**
```nginx
http {
    # Use sendfile (kernel-level file transfer)
    sendfile on;
    
    # Optimize packet transmission
    tcp_nopush on;      # Send headers in one packet with sendfile
    tcp_nodelay on;     # Don't buffer data (important for keepalive)
    
    # Keepalive settings
    keepalive_timeout 65s;
    keepalive_requests 100;
}
```

**How it works:**
```
Without sendfile:
File → Kernel → User space (Nginx) → Kernel → Network
(Multiple context switches)

With sendfile:
File → Kernel → Network
(Zero-copy, efficient)
```

**Advanced options:**
```nginx
http {
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # Sendfile max chunk
    sendfile_max_chunk 512k;
    
    # Direct I/O for large files
    directio 4m;
    directio_alignment 512;
    
    # Async I/O with threads
    aio threads;
}
```

---

### 81. Gzip & Compression

**Basic gzip configuration:**
```nginx
http {
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 1024;
    
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;
}
```

**Compression parameters:**
```nginx
gzip on;                     # Enable gzip
gzip_vary on;               # Add "Vary: Accept-Encoding" header
gzip_proxied any;           # Compress for proxied requests
gzip_comp_level 6;          # Compression level (1-9, 6 is optimal)
gzip_min_length 1024;       # Don't compress files < 1KB
gzip_buffers 16 8k;         # Compression buffers
gzip_http_version 1.1;      # HTTP version for gzip
gzip_disable "msie6";       # Disable for old IE6
```

**Brotli compression (requires module):**
```nginx
http {
    # Brotli (better than gzip)
    brotli on;
    brotli_comp_level 6;
    brotli_types
        text/plain
        text/css
        application/json
        application/javascript;
}
```

**Performance impact:**
```
Compression level vs CPU usage:
Level 1: Fast, ~50% compression, low CPU
Level 6: Balanced, ~75% compression, moderate CPU (recommended)
Level 9: Slow, ~80% compression, high CPU (not worth it)
```

---

### 82. Open File Cache

**Cache file metadata:**
```nginx
http {
    open_file_cache max=10000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
}
```

**Parameters:**
- `max`: Maximum cached entries
- `inactive`: Remove if not accessed for X seconds
- `valid`: Revalidate cache entry after X seconds
- `min_uses`: Cache file after X accesses
- `errors`: Cache file not found errors

**Benefits:**
```
Without cache:
Every request → stat() system call → check file

With cache:
First request → stat() → cache metadata
Subsequent requests → use cached metadata (fast)
```

---

### 83. Client Body & Header Timeouts

**Timeout configuration:**
```nginx
http {
    # Client timeouts
    client_body_timeout 12s;      # Reading request body
    client_header_timeout 12s;    # Reading request headers
    send_timeout 10s;             # Sending response
    
    # Keepalive
    keepalive_timeout 65s;        # Connection idle timeout
    keepalive_requests 100;       # Max requests per connection
    
    # Reset timed out connections
    reset_timedout_connection on;
}
```

**Proxy timeouts:**
```nginx
location /api/ {
    proxy_pass http://backend;
    
    proxy_connect_timeout 5s;    # Backend connection
    proxy_send_timeout 10s;      # Sending request
    proxy_read_timeout 60s;      # Reading response
}
```

---

### 84. Lab: Benchmark & Optimize Nginx

**Step 1: Baseline configuration**
```nginx
# /etc/nginx/nginx.conf (unoptimized)
user nginx;
worker_processes 1;

events {
    worker_connections 1024;
}

http {
    include mime.types;
    sendfile off;
    
    server {
        listen 80;
        root /var/www/html;
    }
}
```

**Step 2: Benchmark baseline**
```bash
# Install benchmark tools
apt-get install apache2-utils wrk

# Apache Bench test
ab -n 10000 -c 100 http://localhost/

# wrk test
wrk -t4 -c100 -d30s http://localhost/
```

**Step 3: Optimized configuration**
```nginx
# /etc/nginx/nginx.conf (optimized)
user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;
worker_cpu_affinity auto;

events {
    worker_connections 8192;
    use epoll;
    multi_accept on;
}

http {
    include mime.types;
    default_type application/octet-stream;
    
    # Performance
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # Timeouts
    keepalive_timeout 65;
    keepalive_requests 100;
    client_body_timeout 12s;
    client_header_timeout 12s;
    send_timeout 10s;
    reset_timedout_connection on;
    
    # File cache
    open_file_cache max=10000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    # Gzip
    gzip on;
    gzip_vary on;
    gzip_comp_level 6;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript;
    
    server {
        listen 80 reuseport;
        root /var/www/html;
        
        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

**Step 4: Benchmark optimized**
```bash
nginx -t && systemctl reload nginx
wrk -t4 -c100 -d30s http://localhost/
```

**Expected improvements:**
```
Before: ~1,000 req/s
After:  ~5,000+ req/s (5x improvement)
```

---

## Section 14: HAProxy Performance Tuning

### 85. Maxconn & Connection Limits

**Global connection limit:**
```haproxy
global
    maxconn 20000           # Total concurrent connections
    nbthread 8              # Number of threads (use CPU cores)
    cpu-map auto:1/1-8 0-7 # CPU affinity
```

**Per-frontend/backend limits:**
```haproxy
frontend http_front
    bind *:80
    maxconn 10000          # Frontend-specific limit
    default_backend web_servers

backend web_servers
    server srv1 192.168.1.10:8080 maxconn 500
    server srv2 192.168.1.11:8080 maxconn 500
    # Each server handles max 500 connections
```

**Queue management:**
```haproxy
backend web_servers
    server srv1 192.168.1.10:8080 maxconn 500 maxqueue 100
    # Queue up to 100 requests when at maxconn
```

**Calculate total capacity:**
```
Total = global maxconn
Frontend = min(frontend maxconn, global maxconn)
Backend = sum of all server maxconns
```

---

### 86. Timeout Configuration

**Complete timeout setup:**
```haproxy
defaults
    # Connection establishment
    timeout connect 5s         # Backend connection timeout
    
    # Client-side timeouts
    timeout client 30s         # Client inactivity
    timeout client-fin 10s     # Client half-close
    
    # Server-side timeouts
    timeout server 30s         # Server inactivity
    timeout server-fin 10s     # Server half-close
    
    # HTTP-specific
    timeout http-request 10s   # Waiting for full HTTP request
    timeout http-keep-alive 2s # Keep-alive idle time
    
    # Queue
    timeout queue 30s          # Max time in queue
    
    # Health checks
    timeout check 5s           # Health check timeout
    
    # Tunnel (WebSocket, etc.)
    timeout tunnel 1h          # Long-lived connections
```

**Application-specific timeouts:**
```haproxy
# Fast API
backend api_servers
    timeout server 10s
    timeout connect 2s

# Long-running reports
backend report_servers
    timeout server 300s        # 5 minutes

# WebSocket
backend websocket_servers
    timeout tunnel 24h
    timeout server 24h
```

---

### 87. Buffer Tuning

**Buffer configuration:**
```haproxy
global
    # Buffer size (default 16KB)
    tune.bufsize 32768         # 32KB buffers
    
    # Max rewrite size
    tune.maxrewrite 8192       # 8KB for header rewrites
    
    # HTTP max header size
    tune.http.maxhdr 200       # Max 200 headers
    
    # Pipeline buffer
    tune.pipesize 32768
```

**Memory usage:**
```
Per connection memory = bufsize × 2 (request + response)
Example: 32KB × 2 = 64KB per connection

For 10,000 connections:
Memory = 10,000 × 64KB = 640MB
```

**Tuning guidelines:**
```haproxy
# Small requests/responses (API)
tune.bufsize 16384             # 16KB (default)

# Large requests/responses (uploads, streaming)
tune.bufsize 32768             # 32KB

# Very large (rare)
tune.bufsize 65536             # 64KB
```

---

### 88. Thread Model Configuration

**Modern threading (HAProxy 2.0+):**
```haproxy
global
    # Use threads instead of processes
    nbthread 8                 # 8 threads (match CPU cores)
    
    # CPU affinity
    cpu-map auto:1/1-8 0-7    # Bind threads to CPUs
    
    # Thread groups (advanced)
    thread-groups 2            # 2 groups of threads
    thread-group 1 thread 1-4  # Group 1: threads 1-4
    thread-group 2 thread 5-8  # Group 2: threads 5-8
```

**Legacy multi-process (deprecated):**
```haproxy
global
    nbproc 4                   # 4 processes (old method)
    
    # Bind processes to CPUs
    cpu-map 1 0
    cpu-map 2 1
    cpu-map 3 2
    cpu-map 4 3
```

**Check thread usage:**
```bash
# View HAProxy threads
ps -eLf | grep haproxy

# CPU affinity
taskset -cp $(pidof haproxy)
```

---

### 89. Connection Pooling

**Backend connection reuse:**
```haproxy
backend web_servers
    # Use HTTP keep-alive to backends
    option http-keep-alive
    
    # Connection pool settings
    pool-max-conn 100          # Max idle connections per server
    pool-purge-delay 5s        # Keep idle connections for 5s
    
    server srv1 192.168.1.10:8080 check pool-max-conn 50
    server srv2 192.168.1.11:8080 check pool-max-conn 50
```

**Benefits:**
```
Without pooling:
Each request → TCP handshake → HTTP → Close → Repeat
(Expensive)

With pooling:
Request 1 → TCP handshake → HTTP → Keep alive
Request 2 → Reuse connection → HTTP
(Fast)
```

---

### 90. Backend Connection Reuse

**HTTP keep-alive configuration:**
```haproxy
defaults
    option http-keep-alive     # Enable keep-alive
    timeout http-keep-alive 5s # Keep connections alive for 5s

backend web_servers
    # Server-side keep-alive
    http-reuse safe            # Reuse connections for same client
    # http-reuse aggressive    # Reuse for any client (max performance)
    # http-reuse never         # Never reuse
    
    server srv1 192.168.1.10:8080 check
```

**HTTP reuse modes:**
- `never`: No reuse (default in older versions)
- `safe`: Reuse for same client IP
- `aggressive`: Reuse for any request (best performance)

---

### 91. Lab: HAProxy Performance Testing

**Step 1: Setup test environment**
```bash
# Backend servers
for i in 1 2 3; do
    docker run -d --name backend$i \
        -p 808$i:80 \
        nginx
done
```

**Step 2: Baseline HAProxy config**
```haproxy
global
    maxconn 1000

defaults
    mode http
    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend http_front
    bind *:8000
    default_backend web_servers

backend web_servers
    balance roundrobin
    server srv1 localhost:8081 check
    server srv2 localhost:8082 check
    server srv3 localhost:8083 check
```

**Step 3: Benchmark baseline**
```bash
wrk -t4 -c100 -d30s http://localhost:8000/

# Note: Requests/sec, latency, errors
```

**Step 4: Optimized config**
```haproxy
global
    maxconn 20000
    nbthread 8
    cpu-map auto:1/1-8 0-7
    
    tune.bufsize 32768
    tune.maxrewrite 8192

defaults
    mode http
    option http-keep-alive
    timeout connect 2s
    timeout client 30s
    timeout server 30s
    timeout http-keep-alive 5s

frontend http_front
    bind *:8000 reuseport
    maxconn 10000
    default_backend web_servers

backend web_servers
    balance leastconn
    option http-keep-alive
    http-reuse aggressive
    
    server srv1 localhost:8081 check maxconn 5000
    server srv2 localhost:8082 check maxconn 5000
    server srv3 localhost:8083 check maxconn 5000
```

**Step 5: Benchmark optimized**
```bash
systemctl reload haproxy
wrk -t8 -c500 -d60s http://localhost:8000/

# Expected: 2-3x improvement
```

---

## Section 15: Caching Strategies

### 92. Nginx Caching (proxy_cache)

**Basic cache setup:**
```nginx
http {
    # Define cache path and zone
    proxy_cache_path /var/cache/nginx
                     levels=1:2
                     keys_zone=my_cache:10m
                     max_size=1g
                     inactive=60m
                     use_temp_path=off;
    
    server {
        location / {
            proxy_pass http://backend;
            
            # Enable caching
            proxy_cache my_cache;
            
            # Cache for 10 minutes
            proxy_cache_valid 200 10m;
            proxy_cache_valid 404 1m;
            
            # Add cache status header
            add_header X-Cache-Status $upstream_cache_status;
        }
    }
}
```

**Cache parameters explained:**
- `levels=1:2`: Directory structure (2-level: /a/bc/abcdef...)
- `keys_zone`: Shared memory zone name and size
- `max_size`: Maximum cache size on disk
- `inactive`: Remove if not accessed for X time
- `use_temp_path=off`: Write directly to cache path

---

### 93. Cache Keys & Zones

**Custom cache key:**
```nginx
# Default key: $scheme$proxy_host$request_uri
proxy_cache_key "$scheme$proxy_host$request_uri$is_args$args";

# Cache per user
proxy_cache_key "$scheme$proxy_host$request_uri$cookie_user_id";

# Cache per device type
map $http_user_agent $device {
    ~*mobile mobile;
    ~*tablet tablet;
    default desktop;
}

proxy_cache_key "$scheme$proxy_host$request_uri$device";
```

**Multiple cache zones:**
```nginx
http {
    # Static content cache (large, long TTL)
    proxy_cache_path /var/cache/nginx/static
                     levels=1:2
                     keys_zone=static_cache:100m
                     max_size=10g
                     inactive=7d;
    
    # API cache (small, short TTL)
    proxy_cache_path /var/cache/nginx/api
                     levels=1:2
                     keys_zone=api_cache:10m
                     max_size=1g
                     inactive=10m;
    
    server {
        location /static/ {
            proxy_pass http://backend;
            proxy_cache static_cache;
            proxy_cache_valid 200 7d;
        }
        
        location /api/ {
            proxy_pass http://backend;
            proxy_cache api_cache;
            proxy_cache_valid 200 5m;
        }
    }
}
```

---

### 94. Cache Bypass & Purging

**Bypass cache conditions:**
```nginx
# Don't cache POST requests
proxy_cache_methods GET HEAD;

# Don't cache authenticated users
proxy_no_cache $cookie_session;

# Don't cache specific URLs
map $request_uri $no_cache {
    ~*/admin/ 1;
    ~*/api/write/ 1;
    default 0;
}

proxy_no_cache $no_cache;
proxy_cache_bypass $no_cache;
```

**Cache purge (requires module):**
```nginx
# Compile with --add-module=ngx_cache_purge
location ~ /purge(/.*) {
    proxy_cache_purge my_cache $scheme$proxy_host$1$is_args$args;
}

# Purge example:
# curl http://localhost/purge/api/users
```

**Alternative: Cache-Control headers:**
```nginx
location /api/ {
    proxy_pass http://backend;
    proxy_cache my_cache;
    
    # Respect backend Cache-Control
    proxy_cache_bypass $http_cache_control;
    proxy_ignore_headers Cache-Control Expires;
}
```

---

### 95. Cache Locking

**Prevent cache stampede:**
```nginx
http {
    proxy_cache_path /var/cache/nginx
                     levels=1:2
                     keys_zone=my_cache:10m
                     max_size=1g;
    
    server {
        location / {
            proxy_pass http://backend;
            proxy_cache my_cache;
            
            # Enable cache lock
            proxy_cache_lock on;
            proxy_cache_lock_timeout 5s;
            proxy_cache_lock_age 10s;
            
            # Use stale cache during updates
            proxy_cache_use_stale updating error timeout;
        }
    }
}
```

**How it works:**
```
Without lock:
100 requests → Cache miss → 100 backend requests (thundering herd)

With lock:
100 requests → Cache miss → 1 backend request
Other 99 requests wait or get stale cache
```

---

### 96. Microcaching Patterns

**Short-duration cache (1-second):**
```nginx
http {
    proxy_cache_path /var/cache/nginx
                     levels=1:2
                     keys_zone=microcache:10m
                     max_size=100m
                     inactive=1m;
    
    server {
        location /api/ {
            proxy_pass http://backend;
            proxy_cache microcache;
            
            # Cache for 1 second only
            proxy_cache_valid 200 1s;
            
            # Serve stale during updates
            proxy_cache_use_stale updating;
            proxy_cache_background_update on;
            proxy_cache_lock on;
            
            add_header X-Cache-Status $upstream_cache_status;
        }
    }
}
```

**Benefits of microcaching:**
- Handles traffic spikes (100x requests → 1 backend request/second)
- Near-real-time updates (1-second latency)
- Protects backend from overload

---

### 97. Cache Warming Strategies

**Pre-populate cache:**
```bash
#!/bin/bash
# cache-warmer.sh

URLS=(
    "https://example.com/"
    "https://example.com/products"
    "https://example.com/api/popular"
)

for url in "${URLS[@]}"; do
    echo "Warming: $url"
    curl -s -o /dev/null "$url"
done
```

**Scheduled cache warming:**
```bash
# Cron job: warm cache every hour
0 * * * * /usr/local/bin/cache-warmer.sh
```

**Intelligent warming:**
```bash
#!/bin/bash
# Warm most popular URLs from access log

tail -10000 /var/log/nginx/access.log | \
    awk '{print $7}' | \
    sort | uniq -c | sort -rn | \
    head -100 | \
    awk '{print $2}' | \
    while read path; do
        curl -s -o /dev/null "https://example.com$path"
    done
```

---

## 🎯 Key Takeaways - Module 5

✅ **Worker optimization:** Match workers to CPU cores, increase file descriptors  
✅ **Rate limiting:** Protect backends with limit_req and limit_conn  
✅ **Compression:** Enable gzip with level 6 for optimal balance  
✅ **Caching:** Use proxy_cache with cache locking to prevent stampedes  
✅ **HAProxy threads:** Use nbthread instead of legacy nbproc  
✅ **Connection pooling:** Enable http-reuse for backend connection efficiency  
✅ **Microcaching:** 1-second cache can handle massive traffic spikes  

---

**Next:** [Module 6 — SSL/TLS & Security](module-06-ssl-security.md)

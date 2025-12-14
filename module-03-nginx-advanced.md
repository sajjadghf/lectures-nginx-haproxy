# Module 3 — Advanced Nginx Features

---

## Section 7: Location Blocks & Request Routing

### 39. Location Block Matching Rules

**Location syntax:**
```nginx
location [ = | ~ | ~* | ^~ | @ ] pattern {
    ...
}
```

**Match types:**
- `=`  : **Exact** match (highest priority)
- `^~` : **Prefix** match (stops regex search if matched)
- `~`  : **Case-sensitive** regex
- `~*` : **Case-insensitive** regex
- (none): **Prefix** match (lowest priority)

**Matching priority:**
```nginx
server {
    # 1. Exact match (highest priority)
    location = /exact {
        return 200 "Exact match";
    }
    
    # 2. Preferential prefix match (stops regex)
    location ^~ /images/ {
        return 200 "Preferential prefix";
    }
    
    # 3. Regex match (case-sensitive)
    location ~ \.(jpg|png|gif)$ {
        return 200 "Case-sensitive regex";
    }
    
    # 4. Regex match (case-insensitive)
    location ~* \.(jpg|png|gif)$ {
        return 200 "Case-insensitive regex";
    }
    
    # 5. Prefix match (lowest priority)
    location / {
        return 200 "Prefix match";
    }
}
```

**Matching order:**
```
1. Exact match (=)         → If found, STOP
2. Longest prefix match
   - If ^~, STOP
   - Remember longest match, continue
3. Regex matches (~, ~*)   → First match wins, STOP
4. Use remembered prefix match
```

**Examples:**
```nginx
# Request: /exact
location = /exact { }  ✅ Matches

# Request: /images/logo.png
location ^~ /images/ { }  ✅ Matches (stops regex search)

# Request: /files/photo.JPG
location ~* \.(jpg|png)$ { }  ✅ Matches (case-insensitive)

# Request: /api/users
location / { }  ✅ Matches (prefix fallback)
```

---

### 40. Regex Locations & Named Captures

**Regex location:**
```nginx
location ~ ^/users/(\d+)$ {
    # Matches: /users/123, /users/456
    # $1 = user ID
    return 200 "User ID: $1";
}
```

**Named captures:**
```nginx
location ~ ^/(?<resource>[^/]+)/(?<id>\d+)$ {
    # Matches: /users/123, /posts/456
    # $resource = users, posts
    # $id = 123, 456
    
    proxy_pass http://backend/$resource?id=$id;
}
```

**Complex routing:**
```nginx
# Match subdomain and path
server_name ~^(?<subdomain>[^.]+)\.example\.com$;

location ~ ^/api/v(?<version>\d+)/(?<endpoint>.+)$ {
    # subdomain: api, blog, admin
    # version: 1, 2, 3
    # endpoint: users, posts, etc.
    
    proxy_pass http://$subdomain-v$version/$endpoint;
    add_header X-API-Version $version;
}
```

**Case-insensitive file extensions:**
```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
}
```

**Block specific files:**
```nginx
# Block .git, .env, .htaccess
location ~ /\. {
    deny all;
    access_log off;
    log_not_found off;
}

# Block specific extensions
location ~* \.(sql|bak|swp|old|backup)$ {
    deny all;
}
```

---

### 41. Location Priority & Processing Order

**Complete priority example:**
```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/html;
    
    # 1. Exact match (highest)
    location = / {
        return 200 "Homepage exact match\n";
    }
    
    location = /api {
        return 200 "API exact match\n";
    }
    
    # 2. Preferential prefix (stops regex)
    location ^~ /static/ {
        alias /var/www/static/;
        expires 1y;
    }
    
    location ^~ /admin/ {
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://admin_backend;
    }
    
    # 3. Regex (case-sensitive)
    location ~ ^/api/v[0-9]+/ {
        proxy_pass http://api_backend;
    }
    
    # 4. Regex (case-insensitive)
    location ~* \.(jpg|png|gif|css|js)$ {
        expires 30d;
    }
    
    # 5. Prefix (fallback)
    location /blog/ {
        proxy_pass http://blog_backend;
    }
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Test matching:**
```bash
# Request: /
# Matches: location = /

# Request: /api
# Matches: location = /api

# Request: /static/logo.png
# Matches: location ^~ /static/ (stops regex)

# Request: /api/v1/users
# Matches: location ~ ^/api/v[0-9]+/

# Request: /photo.PNG
# Matches: location ~* \.(jpg|png|gif)$

# Request: /blog/post-1
# Matches: location /blog/

# Request: /anything-else
# Matches: location /
```

---

### 42. Try Files Directive

**Basic try_files:**
```nginx
location / {
    try_files $uri $uri/ =404;
    # Tries: 1) exact file, 2) directory, 3) 404
}
```

**How it works:**
```
Request: /about.html
1. Try file: /var/www/html/about.html (exists) → Serve it
2. Done

Request: /missing.html
1. Try file: /var/www/html/missing.html (doesn't exist)
2. Try directory: /var/www/html/missing.html/ (doesn't exist)
3. Return 404
```

**SPA (Single Page Application):**
```nginx
location / {
    root /var/www/app;
    try_files $uri $uri/ /index.html;
    # Falls back to index.html for client-side routing
}
```

**WordPress/PHP apps:**
```nginx
location / {
    try_files $uri $uri/ /index.php?$args;
}
```

**Static files with backend fallback:**
```nginx
location / {
    try_files $uri @backend;
}

location @backend {
    proxy_pass http://backend_server;
}
```

**Multiple fallbacks:**
```nginx
location / {
    try_files $uri $uri/ /cache/$uri /index.html;
}
```

**Try files with named location:**
```nginx
location / {
    try_files $uri $uri/ @rewrites;
}

location @rewrites {
    rewrite ^/page/(.*)$ /page.php?name=$1 last;
    rewrite ^/post/(.*)$ /post.php?id=$1 last;
}
```

**Don't use try_files with proxy_pass:**
```nginx
# WRONG
location / {
    try_files $uri @backend;
    proxy_pass http://backend;  # Never reached
}

# CORRECT
location / {
    try_files $uri @backend;
}

location @backend {
    proxy_pass http://backend;
}
```

---

### 43. Rewrite Rules & Redirects

**Return directive (faster, preferred):**
```nginx
# Permanent redirect (301)
location /old-page {
    return 301 /new-page;
}

# Temporary redirect (302)
location /temp {
    return 302 /temporary-location;
}

# HTTP to HTTPS
server {
    listen 80;
    return 301 https://$host$request_uri;
}

# www to non-www
server {
    server_name www.example.com;
    return 301 https://example.com$request_uri;
}

# Custom response
location /api/maintenance {
    return 503 '{"error": "Service under maintenance"}';
    add_header Content-Type application/json;
}
```

**Rewrite directive:**
```nginx
# Syntax: rewrite regex replacement [flag];

# Flags:
# last     - Stop processing, search for new location
# break    - Stop processing, continue in current location
# redirect - 302 temporary redirect
# permanent - 301 permanent redirect
```

**Rewrite examples:**
```nginx
# Simple rewrite
location / {
    rewrite ^/old-url$ /new-url permanent;
}

# Capture groups
location / {
    rewrite ^/user/(\d+)$ /users.php?id=$1 last;
    rewrite ^/post/(.+)$ /posts.php?slug=$1 last;
}

# Remove file extension
location / {
    rewrite ^/(.*)/$ /$1 permanent;  # Remove trailing slash
    rewrite ^/(.*)\.html$ /$1 permanent;  # Remove .html
}
```

**Rewrite flags (last vs break):**
```nginx
server {
    root /var/www/html;
    
    location /test/ {
        rewrite ^/test/(.*)$ /$1 last;  # Restart location search
        # Request /test/page → Searches for location matching /page
    }
    
    location /api/ {
        rewrite ^/api/(.*)$ /api.php?endpoint=$1 break;  # Continue here
        # Request /api/users → Serves /api.php?endpoint=users from current location
    }
}
```

**Complex routing:**
```nginx
location / {
    # WordPress-style permalinks
    if (!-e $request_filename) {
        rewrite ^/([0-9]+)/([0-9]+)/([0-9]+)/(.*)$ /index.php?year=$1&month=$2&day=$3&slug=$4 last;
        rewrite ^/category/(.*)$ /index.php?category=$1 last;
        rewrite ^/tag/(.*)$ /index.php?tag=$1 last;
    }
}
```

**Avoid if directives (use map instead):**
```nginx
# BAD
if ($request_uri ~* "^/old-path") {
    return 301 /new-path;
}

# GOOD
location /old-path {
    return 301 /new-path;
}

# OR use map for complex logic
map $request_uri $redirect_uri {
    /old-1  /new-1;
    /old-2  /new-2;
    /old-3  /new-3;
}

server {
    if ($redirect_uri) {
        return 301 $redirect_uri;
    }
}
```

---

### 44. Internal Redirects

**Named locations (@):**
```nginx
location / {
    try_files $uri $uri/ @fallback;
}

location @fallback {
    proxy_pass http://backend;
}

# Named locations:
# - Only accessible internally (not by external requests)
# - Cannot be nested
# - Cannot contain nested locations
```

**Internal directive:**
```nginx
location /internal-api/ {
    internal;  # Only accessible via internal redirects
    proxy_pass http://backend;
}

location /public/ {
    # X-Accel-Redirect to internal location
    proxy_pass http://auth_server;
}

# Auth server returns:
# X-Accel-Redirect: /internal-api/resource
```

**X-Accel-Redirect (efficient file serving):**
```nginx
# Application server
location /download {
    proxy_pass http://app_server;
    # App validates permission, returns X-Accel-Redirect
}

# Internal location (actual file)
location /protected-files/ {
    internal;
    alias /var/www/protected/;
}

# Flow:
# 1. Client requests /download/file.pdf
# 2. App validates user
# 3. App returns X-Accel-Redirect: /protected-files/file.pdf
# 4. Nginx serves file directly (efficient)
```

**Error page redirects:**
```nginx
error_page 404 /404.html;
error_page 500 502 503 504 /50x.html;

location = /404.html {
    internal;
    root /var/www/errors;
}

location = /50x.html {
    internal;
    root /var/www/errors;
}
```

---

## Section 8: Load Balancing with Nginx

### 45. Upstream Configuration

**Basic upstream:**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    server backend3.example.com:8080;
}

server {
    location / {
        proxy_pass http://backend;
    }
}
```

**Server parameters:**
```nginx
upstream backend {
    server backend1.example.com:8080 weight=3;          # Weighted
    server backend2.example.com:8080 weight=1;
    server backend3.example.com:8080 max_fails=3 fail_timeout=30s;
    server backend4.example.com:8080 backup;            # Backup server
    server backend5.example.com:8080 down;              # Temporarily disabled
}
```

**Parameters:**
- `weight=N` : Server weight (default 1)
- `max_fails=N` : Failed attempts before marking down (default 1)
- `fail_timeout=time` : Time server is marked down (default 10s)
- `backup` : Backup server (used when primaries are down)
- `down` : Permanently mark server as down
- `max_conns=N` : Max concurrent connections to server
- `slow_start=time` : Gradually ramp up connections after recovery

**Unix sockets:**
```nginx
upstream php_backend {
    server unix:/var/run/php-fpm.sock;
}
```

**Multiple upstreams:**
```nginx
upstream api_servers {
    server api1.example.com:3000;
    server api2.example.com:3000;
}

upstream static_servers {
    server static1.example.com:80;
    server static2.example.com:80;
}

server {
    location /api/ {
        proxy_pass http://api_servers;
    }
    
    location /static/ {
        proxy_pass http://static_servers;
    }
}
```

---

### 46. Load Balancing Algorithms

**1. Round Robin (default):**
```nginx
upstream backend {
    # No directive needed (default)
    server backend1.example.com;
    server backend2.example.com;
    server backend3.example.com;
}

# Distribution: 1 → 2 → 3 → 1 → 2 → 3 → ...
```

**2. Least Connections:**
```nginx
upstream backend {
    least_conn;
    
    server backend1.example.com;
    server backend2.example.com;
}

# Sends to server with fewest active connections
# Good for long-running requests
```

**3. IP Hash (sticky sessions):**
```nginx
upstream backend {
    ip_hash;
    
    server backend1.example.com;
    server backend2.example.com;
}

# Same client IP always goes to same server
# Good for session persistence
```

**4. Generic Hash:**
```nginx
upstream backend {
    hash $request_uri consistent;
    
    server backend1.example.com;
    server backend2.example.com;
}

# Hash any variable
# consistent: Uses consistent hashing (minimal redistribution on server changes)
```

**Hash examples:**
```nginx
# Hash by URI (cache efficiency)
hash $request_uri;

# Hash by cookie
hash $cookie_jsessionid;

# Hash by custom header
hash $http_x_user_id;

# Hash by combination
hash $remote_addr$uri;
```

**5. Random:**
```nginx
upstream backend {
    random two least_conn;  # Pick 2 random, use least_conn of those
    
    server backend1.example.com;
    server backend2.example.com;
    server backend3.example.com;
}
```

**6. Weighted round-robin:**
```nginx
upstream backend {
    server backend1.example.com weight=5;
    server backend2.example.com weight=2;
    server backend3.example.com weight=1;
}

# backend1 gets 5/8 of requests
# backend2 gets 2/8 of requests
# backend3 gets 1/8 of requests
```

---

### 47. Health Checks (Passive)

**Passive health checks (built-in):**
```nginx
upstream backend {
    server backend1.example.com max_fails=3 fail_timeout=30s;
    server backend2.example.com max_fails=5 fail_timeout=60s;
    
    # If server fails 3 times, mark down for 30 seconds
}
```

**Parameters:**
- `max_fails` : Failed attempts before marking down
- `fail_timeout` : How long to mark server down

**What counts as failure:**
- Connection refused
- Connection timeout
- HTTP 500, 502, 503, 504 errors (configurable)

**Configure error conditions:**
```nginx
upstream backend {
    server backend1.example.com;
}

server {
    location / {
        proxy_pass http://backend;
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503;
        proxy_next_upstream_tries 3;
        proxy_next_upstream_timeout 10s;
    }
}
```

**Slow start (gradual recovery):**
```nginx
upstream backend {
    server backend1.example.com slow_start=30s;
    server backend2.example.com slow_start=30s;
    
    # After recovery, gradually increase connections over 30s
}
```

**Note:** Active health checks require Nginx Plus (commercial) or third-party modules.

---

### 48. Upstream Keepalive

**Connection pooling to backends:**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    
    keepalive 32;  # Keep 32 idle connections per worker
    keepalive_timeout 60s;
    keepalive_requests 100;
}

server {
    location / {
        proxy_pass http://backend;
        
        # Required for keepalive
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**Benefits:**
- ✅ Reduces connection overhead
- ✅ Lower latency
- ✅ Better throughput
- ✅ Reduced backend load

**Calculating keepalive value:**
```
keepalive = (total_backend_connections / number_of_workers) * 1.5

Example:
- 4 workers
- Want 128 total connections
- keepalive = (128 / 4) * 1.5 = 48
```

**Monitor keepalive effectiveness:**
```bash
# Check active/idle connections to backend
ss -s | grep -i established
netstat -an | grep :8080 | grep ESTABLISHED | wc -l
```

---

### 49. Backup & Down Servers

**Backup servers:**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
    server backup1.example.com:8080 backup;
    server backup2.example.com:8080 backup;
}

# backup servers only receive traffic when primary servers are down
```

**Down servers (maintenance):**
```nginx
upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080 down;  # Temporarily disabled
    server backend3.example.com:8080;
}

# Reload to enable: remove 'down' and reload
```

**Draining connections (graceful removal):**
```nginx
# Step 1: Mark as down
upstream backend {
    server backend1.example.com down;  # No new connections
}

# Step 2: Wait for existing connections to finish
# Step 3: Remove from config
```

---

### 50. Sticky Sessions

**IP Hash (built-in):**
```nginx
upstream backend {
    ip_hash;
    
    server backend1.example.com;
    server backend2.example.com;
}

# Same client IP → same server
# Limitation: NAT/proxy can break this
```

**Cookie-based (Nginx Plus):**
```nginx
upstream backend {
    server backend1.example.com;
    server backend2.example.com;
    
    sticky cookie srv_id expires=1h domain=.example.com path=/;
}
```

**Workaround for open-source Nginx (use map):**
```nginx
map $cookie_backend_server $backend_pool {
    server1  backend1.example.com:8080;
    server2  backend2.example.com:8080;
    default  backend;
}

upstream backend {
    server backend1.example.com:8080;
    server backend2.example.com:8080;
}

server {
    location / {
        # If cookie exists, use specific server
        if ($cookie_backend_server) {
            proxy_pass http://$backend_pool;
        }
        
        # Otherwise, use load balancer
        proxy_pass http://backend;
        
        # Backend sets cookie
        # Set-Cookie: backend_server=server1; Path=/
    }
}
```

---

### 51. Lab: Multi-Backend Load Balancer

**Objective:** Create a load-balanced application with 3 backends

**Step 1: Create backend servers**
```bash
# Backend 1
docker run -d --name backend1 \
    -p 8081:80 \
    -e SERVER_NAME="Backend-1" \
    nginx

# Backend 2
docker run -d --name backend2 \
    -p 8082:80 \
    -e SERVER_NAME="Backend-2" \
    nginx

# Backend 3
docker run -d --name backend3 \
    -p 8083:80 \
    -e SERVER_NAME="Backend-3" \
    nginx
```

**Step 2: Create custom response**
```bash
for i in 1 2 3; do
    docker exec backend$i bash -c "echo 'Server: backend$i' > /usr/share/nginx/html/index.html"
done
```

**Step 3: Configure Nginx load balancer**
```nginx
# /etc/nginx/conf.d/load-balancer.conf

upstream backend_servers {
    least_conn;
    
    server localhost:8081 weight=2 max_fails=3 fail_timeout=30s;
    server localhost:8082 weight=1 max_fails=3 fail_timeout=30s;
    server localhost:8083 weight=1 max_fails=3 fail_timeout=30s backup;
    
    keepalive 32;
}

server {
    listen 80;
    server_name loadbalancer.local;
    
    location / {
        proxy_pass http://backend_servers;
        
        # Keepalive
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        
        # Failover
        proxy_next_upstream error timeout http_500 http_502 http_503;
        proxy_next_upstream_tries 2;
    }
    
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

**Step 4: Test load balancing**
```bash
# Test multiple requests
for i in {1..10}; do
    curl http://localhost
done

# Should see distribution based on weights
```

**Step 5: Test failover**
```bash
# Stop backend1
docker stop backend1

# Test requests (should go to backend2 and backup)
curl http://localhost

# Restart backend1
docker start backend1
```

**Step 6: Monitor**
```bash
# Watch logs
tail -f /var/log/nginx/access.log

# Check connections
ss -tn | grep :808[123]
```

---

## Section 9: Proxying & Headers

### 52. proxy_pass Configuration

**Basic proxy:**
```nginx
location / {
    proxy_pass http://backend:8080;
}
```

**URI handling:**
```nginx
# WITH trailing slash - strips location
location /api/ {
    proxy_pass http://backend/;
    # /api/users → http://backend/users
}

# WITHOUT trailing slash - keeps full path
location /api/ {
    proxy_pass http://backend;
    # /api/users → http://backend/api/users
}
```

**Dynamic proxy:**
```nginx
location ~ ^/proxy/(.+)$ {
    proxy_pass http://$1;
    # /proxy/example.com/path → http://example.com/path
}
```

**Unix socket:**
```nginx
location / {
    proxy_pass http://unix:/var/run/app.sock:/;
}
```

**Variables:**
```nginx
map $request_uri $backend_server {
    ~^/api/v1/  api-v1.backend.com;
    ~^/api/v2/  api-v2.backend.com;
    default     api.backend.com;
}

location /api/ {
    proxy_pass http://$backend_server;
}
```

---

### 53. Proxy Headers Management

**Essential headers:**
```nginx
location / {
    proxy_pass http://backend;
    
    # Host header (important!)
    proxy_set_header Host $host;
    # OR preserve original
    # proxy_set_header Host $proxy_host;
    
    # Client IP
    proxy_set_header X-Real-IP $remote_addr;
    
    # Proxy chain
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    
    # Protocol
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # Original host
    proxy_set_header X-Forwarded-Host $host;
    
    # Original port
    proxy_set_header X-Forwarded-Port $server_port;
}
```

**Complete proxy header setup:**
```nginx
# /etc/nginx/proxy_params

proxy_set_header Host $http_host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Port $server_port;

# Connection headers for keepalive
proxy_http_version 1.1;
proxy_set_header Connection "";
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

# Use in server blocks:
location / {
    include /etc/nginx/proxy_params;
    proxy_pass http://backend;
}
```

---

### 54. X-Real-IP & X-Forwarded Headers

**X-Real-IP:**
```nginx
proxy_set_header X-Real-IP $remote_addr;
# Single IP address of direct client
```

**X-Forwarded-For:**
```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
# Chain of IPs: client, proxy1, proxy2, ...
```

**Example flow:**
```
Client (1.2.3.4) → Cloudflare (5.6.7.8) → Nginx (10.0.0.1) → Backend

X-Real-IP: 5.6.7.8 (direct client to Nginx)
X-Forwarded-For: 1.2.3.4, 5.6.7.8 (full chain)
```

**Get real client IP behind proxy:**
```nginx
# Set real_ip from trusted proxy
set_real_ip_from 5.6.7.0/24;  # Cloudflare IP range
set_real_ip_from 10.0.0.0/8;  # Internal network
real_ip_header X-Forwarded-For;
real_ip_recursive on;

# Now $remote_addr contains real client IP
```

**Trusted proxy configuration:**
```nginx
http {
    # Trust Cloudflare IPs
    set_real_ip_from 103.21.244.0/22;
    set_real_ip_from 103.22.200.0/22;
    # ... (add all Cloudflare ranges)
    
    real_ip_header CF-Connecting-IP;
    real_ip_recursive on;
}
```

---

### 55. Host Header Handling

**Host header options:**
```nginx
# 1. Use client's Host header (default, recommended)
proxy_set_header Host $host;

# 2. Use proxy's hostname
proxy_set_header Host $proxy_host;

# 3. Use original HTTP host header
proxy_set_header Host $http_host;

# 4. Custom host
proxy_set_header Host custom.backend.com;
```

**Why Host header matters:**
```
Backend may:
- Use Host for virtual hosting
- Generate links/redirects
- Security checks (prevent host header attacks)
```

**Example:**
```nginx
# Bad: Doesn't set Host
location / {
    proxy_pass http://backend;
    # Backend receives Host: backend (proxy hostname)
}

# Good: Preserves original Host
location / {
    proxy_pass http://backend;
    proxy_set_header Host $host;
    # Backend receives Host: www.example.com (client request)
}
```

---

### 56. Proxy Buffering & Timeouts

**Buffering configuration:**
```nginx
location / {
    proxy_pass http://backend;
    
    # Enable/disable buffering
    proxy_buffering on;
    
    # Buffer sizes
    proxy_buffer_size 4k;           # Headers buffer
    proxy_buffers 8 4k;             # Response body buffers
    proxy_busy_buffers_size 8k;     # Busy buffers
    
    # Max temp file size (if response > buffers)
    proxy_max_temp_file_size 1024m;
    
    # Write to temp file when busy
    proxy_temp_file_write_size 8k;
}
```

**When to disable buffering:**
```nginx
# Streaming responses (SSE, long-polling)
location /stream {
    proxy_pass http://backend;
    proxy_buffering off;
    proxy_cache off;
    
    # Required for SSE
    proxy_set_header Connection '';
    proxy_http_version 1.1;
    chunked_transfer_encoding off;
}
```

**Timeouts:**
```nginx
location / {
    proxy_pass http://backend;
    
    # Connection timeout to backend
    proxy_connect_timeout 5s;
    
    # Timeout for sending request to backend
    proxy_send_timeout 10s;
    
    # Timeout for reading response from backend
    proxy_read_timeout 60s;
    
    # Combined example: API with long processing
    proxy_connect_timeout 5s;
    proxy_send_timeout 30s;
    proxy_read_timeout 300s;  # 5 minutes for long queries
}
```

**Timeout best practices:**
```nginx
# Fast APIs
proxy_connect_timeout 3s;
proxy_read_timeout 10s;

# Standard web apps
proxy_connect_timeout 5s;
proxy_read_timeout 60s;

# Long-running tasks (reports, exports)
proxy_connect_timeout 5s;
proxy_read_timeout 600s;  # 10 minutes

# Streaming
proxy_read_timeout 24h;  # Keep connection open
```

---

### 57. WebSocket Proxying

**WebSocket configuration:**
```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream websocket_backend {
    server backend1:8080;
    server backend2:8080;
    
    # Sticky sessions important for WebSocket
    ip_hash;
}

server {
    location /ws {
        proxy_pass http://websocket_backend;
        
        # WebSocket headers
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        
        # Standard headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts (long-lived connections)
        proxy_connect_timeout 7d;
        proxy_send_timeout 7d;
        proxy_read_timeout 7d;
        
        # Disable buffering
        proxy_buffering off;
    }
}
```

**Socket.io configuration:**
```nginx
location /socket.io/ {
    proxy_pass http://socketio_backend;
    
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    
    # Socket.io specific
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    
    # Important for Socket.io
    proxy_redirect off;
    proxy_buffering off;
}
```

**Test WebSocket:**
```javascript
// Client-side test
const ws = new WebSocket('ws://example.com/ws');

ws.onopen = () => {
    console.log('Connected');
    ws.send('Hello');
};

ws.onmessage = (event) => {
    console.log('Received:', event.data);
};
```

---

## 🎯 Key Takeaways - Module 3

✅ **Location matching:** Exact (=) > Prefix (^~) > Regex (~) > Prefix  
✅ **try_files:** Efficient file serving with fallbacks  
✅ **Load balancing:** Round-robin, least_conn, ip_hash, hash  
✅ **Health checks:** Passive monitoring with max_fails and fail_timeout  
✅ **Upstream keepalive:** Reduces latency and backend load  
✅ **Proxy headers:** Always set Host, X-Real-IP, X-Forwarded-For  
✅ **WebSocket:** Requires HTTP/1.1 and Upgrade headers  

---

**Next:** [Module 4 — HAProxy Deep Dive](module-04-haproxy-deep-dive.md)

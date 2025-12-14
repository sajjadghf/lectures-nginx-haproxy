# Module 4 — HAProxy Deep Dive

---

## Section 10: HAProxy Configuration Essentials

### 58. Configuration File Structure (haproxy.cfg)

**Main configuration file:** `/etc/haproxy/haproxy.cfg`

**Complete structure:**
```haproxy
#---------------------------------------------------------------------
# Global settings
#---------------------------------------------------------------------
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    
    # Default SSL material locations
    ca-base /etc/ssl/certs
    crt-base /etc/ssl/private
    
    # Performance tuning
    maxconn 4096
    nbthread 4
    cpu-map auto:1/1-4 0-3
    
    # SSL options
    ssl-default-bind-ciphers ECDHE-RSA-AES128-GCM-SHA256:...
    ssl-default-bind-options ssl-min-ver TLSv1.2
    ssl-default-server-ciphers ECDHE-RSA-AES128-GCM-SHA256:...
    ssl-default-server-options ssl-min-ver TLSv1.2

#---------------------------------------------------------------------
# Defaults (apply to all frontends/backends unless overridden)
#---------------------------------------------------------------------
defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    option  http-server-close
    option  forwardfor except 127.0.0.0/8
    option  redispatch
    retries 3
    
    # Timeouts
    timeout connect 5000ms
    timeout client  50000ms
    timeout server  50000ms
    timeout http-request 10s
    timeout queue 1m
    
    # Error handling
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http

#---------------------------------------------------------------------
# Frontend (entry point for clients)
#---------------------------------------------------------------------
frontend http_front
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/example.com.pem
    
    # ACLs (Access Control Lists)
    acl is_api path_beg /api
    acl is_static path_beg /static /images /css /js
    
    # Routing
    use_backend api_servers if is_api
    use_backend static_servers if is_static
    default_backend web_servers

#---------------------------------------------------------------------
# Backend (server pools)
#---------------------------------------------------------------------
backend web_servers
    balance roundrobin
    option httpchk GET /health
    
    server web1 192.168.1.10:8080 check inter 2s rise 2 fall 3
    server web2 192.168.1.11:8080 check inter 2s rise 2 fall 3
    server web3 192.168.1.12:8080 check inter 2s rise 2 fall 3 backup

backend api_servers
    balance leastconn
    option httpchk GET /api/health
    http-check expect status 200
    
    server api1 192.168.1.20:3000 check maxconn 100
    server api2 192.168.1.21:3000 check maxconn 100

backend static_servers
    balance roundrobin
    option httpchk HEAD /health.txt
    
    server static1 192.168.1.30:80 check
    server static2 192.168.1.31:80 check

#---------------------------------------------------------------------
# Listen (combined frontend + backend)
#---------------------------------------------------------------------
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 10s
    stats auth admin:password
    stats admin if TRUE

#---------------------------------------------------------------------
# Peer synchronization (for stick-tables, etc.)
#---------------------------------------------------------------------
peers mypeers
    peer haproxy1 192.168.1.100:1024
    peer haproxy2 192.168.1.101:1024
```

---

### 59. Global, Defaults, Frontend, Backend Sections

**Global section:**
```haproxy
global
    # Logging
    log /dev/log local0 info
    log 127.0.0.1:514 local1 notice
    
    # Process management
    daemon                          # Run as daemon
    user haproxy
    group haproxy
    pidfile /var/run/haproxy.pid
    
    # Performance
    maxconn 20000                   # Max concurrent connections
    nbthread 8                      # Number of threads
    cpu-map auto:1/1-8 0-7         # CPU affinity
    
    # Memory
    tune.bufsize 32768             # Buffer size (bytes)
    tune.maxrewrite 8192           # Max rewrite size
    
    # Stats socket
    stats socket /var/run/haproxy.sock mode 660 level admin
    stats timeout 2m
    
    # SSL/TLS
    ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
    ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets
    
    # Security
    chroot /var/lib/haproxy
    setenv MALLOC_ARENA_MAX 2      # Reduce memory fragmentation
```

**Defaults section:**
```haproxy
defaults
    log     global                  # Use global logging
    mode    http                    # http | tcp | health
    option  httplog                 # HTTP log format
    option  dontlognull            # Don't log null connections
    option  http-server-close      # Close backend connections
    option  forwardfor except 127.0.0.1  # Add X-Forwarded-For
    option  redispatch             # Retry on different server if down
    retries 3                      # Connection retry attempts
    
    # Compression
    compression algo gzip
    compression type text/html text/plain text/css application/javascript
    
    # Timeouts
    timeout connect 5s             # Backend connection timeout
    timeout client  30s            # Client inactivity timeout
    timeout server  30s            # Server inactivity timeout
    timeout http-request 10s       # HTTP request timeout
    timeout http-keep-alive 2s     # Keep-alive timeout
    timeout check 3s               # Health check timeout
    timeout tunnel 1h              # WebSocket/tunnel timeout
    
    # Error files
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 500 /etc/haproxy/errors/500.http
```

**Frontend section:**
```haproxy
frontend https_front
    bind *:443 ssl crt /etc/ssl/certs/site.pem alpn h2,http/1.1
    bind :::443 ssl crt /etc/ssl/certs/site.pem alpn h2,http/1.1  # IPv6
    
    # Logging
    log-format "%ci:%cp [%tr] %ft %b/%s %TR/%Tw/%Tc/%Tr/%Ta %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r"
    
    # ACLs
    acl is_websocket hdr(Upgrade) -i WebSocket
    acl is_admin path_beg /admin
    acl allowed_ips src 192.168.1.0/24 10.0.0.0/8
    
    # Request filtering
    http-request deny if is_admin !allowed_ips
    http-request set-header X-Forwarded-Proto https
    
    # Rate limiting
    stick-table type ip size 100k expire 30s store http_req_rate(10s)
    http-request track-sc0 src
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }
    
    # Routing
    use_backend websocket_servers if is_websocket
    use_backend admin_servers if is_admin
    default_backend web_servers
```

**Backend section:**
```haproxy
backend web_servers
    balance roundrobin              # Load balancing algorithm
    
    # Health checks
    option httpchk GET /health HTTP/1.1\r\nHost:\ www.example.com
    http-check expect status 200
    http-check expect string "healthy"
    
    # Backend options
    option http-keep-alive         # Keep connections alive
    option prefer-last-server      # Stick to last used server (soft affinity)
    
    # Cookie-based persistence
    cookie SERVERID insert indirect nocache
    
    # Compression
    compression algo gzip deflate
    compression type text/html text/plain application/json
    
    # Headers
    http-request set-header X-Client-IP %[src]
    http-response set-header X-Backend %s
    
    # Servers
    server web1 192.168.1.10:8080 check cookie web1 maxconn 500 weight 100
    server web2 192.168.1.11:8080 check cookie web2 maxconn 500 weight 100
    server web3 192.168.1.12:8080 check cookie web3 maxconn 300 weight 50 backup
```

---

### 60. Bind & Server Directives

**Bind directive (frontend):**
```haproxy
frontend myfront
    # Basic
    bind *:80                          # All IPv4 on port 80
    bind :80                           # Same as above
    bind 192.168.1.10:80              # Specific IP
    bind *:443 ssl crt /path/cert.pem  # HTTPS
    
    # IPv6
    bind :::80                         # All IPv6
    bind [::1]:80                      # IPv6 localhost
    
    # Multiple binds
    bind *:80
    bind *:443 ssl crt /etc/ssl/example.pem
    
    # Advanced options
    bind *:443 ssl crt /etc/ssl/cert.pem alpn h2,http/1.1  # HTTP/2
    bind *:80 name http                # Named bind
    bind *:443 ssl crt /etc/ssl/cert.pem no-tls-tickets    # Disable session tickets
    
    # Performance options
    bind *:80 maxconn 5000             # Max connections
    bind *:80 accept-proxy             # PROXY protocol
    bind *:443 ssl crt /etc/ssl/cert.pem curves secp384r1  # SSL curves
    
    # TCP options
    bind *:80 defer-accept             # Linux TCP_DEFER_ACCEPT
    bind *:80 tcp-ut 1000              # TCP user timeout
    
    # Unix socket
    bind unix@/var/run/haproxy.sock mode 600
```

**Server directive (backend):**
```haproxy
backend myback
    # Basic server
    server srv1 192.168.1.10:8080
    
    # With health check
    server srv1 192.168.1.10:8080 check
    
    # Full featured
    server srv1 192.168.1.10:8080 \
        check                          # Enable health checks
        inter 2s                       # Check interval
        rise 2                         # Consecutive successes to mark up
        fall 3                         # Consecutive failures to mark down
        weight 100                     # Load balancing weight
        maxconn 500                    # Max concurrent connections
        maxqueue 100                   # Max queued requests
        cookie srv1                    # Cookie value for persistence
        backup                         # Backup server
        disabled                       # Start in disabled state
        
    # Advanced options
    server srv2 192.168.1.11:8080 \
        check port 8888               # Health check on different port
        check-ssl                     # HTTPS health check
        check-sni example.com         # SNI for health check
        ssl verify none               # SSL without verification
        ca-file /etc/ssl/ca.crt       # CA certificate
        sni str(example.com)          # Server Name Indication
        
    # Connection behavior
    server srv3 192.168.1.12:8080 \
        check
        slowstart 30s                 # Gradually increase load over 30s
        maxconn 1000
        on-marked-down shutdown-sessions  # Drop sessions when marked down
        on-marked-up shutdown-backup-sessions # Drop backup sessions
        
    # Observability
    server srv4 192.168.1.13:8080 \
        check
        error-limit 10                # Mark down after 10 errors
        observe layer4                # Observe L4 errors
        observe layer7                # Observe L7 errors
        
    # Source IP
    server srv5 192.168.1.14:8080 \
        source 10.0.0.100             # Use specific source IP
        source 10.0.0.0/24 usesrc clientip  # Use client IP as source
```

---

### 61. Configuration Validation

**Test configuration:**
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg

# Output if OK:
# Configuration file is valid

# Output if error:
# [ALERT] 358/143000 (12345) : parsing [/etc/haproxy/haproxy.cfg:42] : 'server' expects <name> and <addr>[:<port>] as arguments.
```

**Check with verbose output:**
```bash
haproxy -c -V -f /etc/haproxy/haproxy.cfg
```

**Parse and display configuration:**
```bash
haproxy -f /etc/haproxy/haproxy.cfg -c -d

# Shows:
# - Parsed configuration
# - Warnings
# - Errors
```

**Common validation errors:**
```haproxy
# Error: Missing required parameter
backend myback
    balance roundrobin
    server srv1  # Missing address
# Fix: server srv1 192.168.1.10:8080

# Error: Invalid timeout
defaults
    timeout connect 5  # Missing unit
# Fix: timeout connect 5s

# Error: Duplicate frontend name
frontend http
    bind *:80
frontend http  # Duplicate!
# Fix: Use unique names

# Error: Unknown directive
frontend http
    bnd *:80  # Typo
# Fix: bind *:80
```

**Validation best practices:**
```bash
# 1. Always test before reload
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl reload haproxy

# 2. Keep backup
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak

# 3. Use configuration management
# Store configs in Git

# 4. Automated validation in CI/CD
#!/bin/bash
haproxy -c -f haproxy.cfg
if [ $? -ne 0 ]; then
    echo "Configuration invalid!"
    exit 1
fi
```

---

### 62. Logging Configuration

**Syslog logging:**
```haproxy
global
    # Send logs to syslog
    log /dev/log local0 info
    log /dev/log local1 notice
    log 127.0.0.1:514 local2 debug
    
    # Log format
    log-send-hostname                  # Include hostname in logs
    
defaults
    log global                         # Use global log settings
    option httplog                     # HTTP log format
    option tcplog                      # TCP log format (for mode tcp)
    option log-separate-errors         # Separate error logs
    option log-health-checks           # Log health checks
```

**Configure rsyslog (/etc/rsyslog.d/haproxy.conf):**
```
$ModLoad imudp
$UDPServerRun 514
$UDPServerAddress 127.0.0.1

local0.* /var/log/haproxy/haproxy.log
local1.* /var/log/haproxy/haproxy-admin.log

& stop
```

**Custom log format:**
```haproxy
defaults
    log-format "%ci:%cp [%tr] %ft %b/%s %TR/%Tw/%Tc/%Tr/%Ta %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r"
```

**Log format variables:**
```
%ci    - Client IP
%cp    - Client port
%tr    - Date/time of request
%ft    - Frontend name
%b     - Backend name
%s     - Server name
%ST    - HTTP status code
%B     - Bytes read from server
%Tw    - Time in queue
%Tc    - TCP connection time
%Tr    - Response time
%Ta    - Total time
```

**Structured logging (JSON):**
```haproxy
defaults
    log-format '{"timestamp":"%T","client":"%ci","frontend":"%ft","backend":"%b","server":"%s","status":%ST,"bytes":%B,"request":"%r","response_time":%Tr}'
```

**Conditional logging:**
```haproxy
frontend http_front
    # Don't log health checks
    option dontlog-normal
    
    # Don't log specific paths
    acl is_health_check path /health /ping
    http-request set-log-level silent if is_health_check
    
    # Log only errors
    log-format "%ci:%cp [%tr] %ST %{+Q}r" if { status ge 400 }
```

**Debug logging:**
```bash
# Enable debug mode (very verbose)
haproxy -d -f /etc/haproxy/haproxy.cfg

# Quiet mode (errors only)
haproxy -q -f /etc/haproxy/haproxy.cfg
```

---

### 63. Stats & Monitoring Interface

**Enable stats page:**
```haproxy
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 5s
    stats show-legends
    stats show-node
    
    # Authentication
    stats auth admin:password
    stats auth user:password
    
    # Admin access
    stats admin if TRUE
    
    # Hide version
    stats hide-version
    
    # Realm
    stats realm HAProxy\ Statistics
```

**Access stats:**
```bash
# Browser
http://localhost:8404/stats

# Username: admin
# Password: password
```

**Stats socket (runtime API):**
```haproxy
global
    stats socket /var/run/haproxy.sock mode 660 level admin
    stats timeout 2m
```

**Query stats socket:**
```bash
# Show info
echo "show info" | socat stdio /var/run/haproxy.sock

# Show stats
echo "show stat" | socat stdio /var/run/haproxy.sock

# Show current sessions
echo "show sess" | socat stdio /var/run/haproxy.sock

# Show backend servers
echo "show servers state" | socat stdio /var/run/haproxy.sock

# Disable server
echo "disable server mybackend/srv1" | socat stdio /var/run/haproxy.sock

# Enable server
echo "enable server mybackend/srv1" | socat stdio /var/run/haproxy.sock

# Set server weight
echo "set weight mybackend/srv1 50%" | socat stdio /var/run/haproxy.sock

# Drain server (soft stop - no new connections)
echo "set server mybackend/srv1 state drain" | socat stdio /var/run/haproxy.sock

# Ready server
echo "set server mybackend/srv1 state ready" | socat stdio /var/run/haproxy.sock
```

**Stats CSV export:**
```bash
# Export to CSV
echo "show stat" | socat stdio /var/run/haproxy.sock > haproxy-stats.csv

# Parse with awk
echo "show stat" | socat stdio /var/run/haproxy.sock | awk -F, '{print $1,$2,$5}'
```

**Prometheus exporter:**
```haproxy
frontend stats
    bind *:8405
    http-request use-service prometheus-exporter if { path /metrics }
    stats enable
    stats uri /stats
    stats refresh 10s
```

**Access metrics:**
```bash
curl http://localhost:8405/metrics

# Output:
# haproxy_frontend_http_requests_total{frontend="http_front"} 12345
# haproxy_backend_response_time_average_seconds{backend="web_servers"} 0.123
# ...
```

---

## Section 11: Load Balancing Algorithms

### 64. Round Robin & Weighted Round Robin

**Round Robin (default):**
```haproxy
backend web_servers
    balance roundrobin
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
    server srv3 192.168.1.12:8080 check
    
    # Distribution: srv1 → srv2 → srv3 → srv1 → srv2 → srv3 ...
```

**Characteristics:**
- ✅ Simple and fair
- ✅ Good for servers with equal capacity
- ❌ Doesn't consider server load
- ❌ Not ideal for long-lived connections

**Weighted Round Robin:**
```haproxy
backend web_servers
    balance roundrobin
    
    server srv1 192.168.1.10:8080 check weight 100
    server srv2 192.168.1.11:8080 check weight 50
    server srv3 192.168.1.12:8080 check weight 25
    
    # srv1 gets 100/175 = 57% of requests
    # srv2 gets 50/175 = 29% of requests
    # srv3 gets 25/175 = 14% of requests
```

**Use cases:**
- Servers with different capacities
- Gradual rollout (new server with low weight)
- Canary deployments

**Weight adjustment example:**
```haproxy
# Canary deployment
backend production
    balance roundrobin
    
    server prod-v1 192.168.1.10:8080 check weight 95
    server prod-v2 192.168.1.11:8080 check weight 5  # 5% traffic to new version
```

---

### 65. Least Connections

**Least connections:**
```haproxy
backend api_servers
    balance leastconn
    
    server api1 192.168.1.10:3000 check
    server api2 192.168.1.11:3000 check
    server api3 192.168.1.12:3000 check
    
    # Sends new connection to server with fewest active connections
```

**Characteristics:**
- ✅ Best for long-running connections
- ✅ Better load distribution than round-robin
- ✅ Considers current server load
- ⚠️ Slight overhead (connection counting)

**Weighted least connections:**
```haproxy
backend api_servers
    balance leastconn
    
    server api1 192.168.1.10:3000 check weight 100 maxconn 500
    server api2 192.168.1.11:3000 check weight 50 maxconn 250
    server api3 192.168.1.12:3000 check weight 25 maxconn 125
```

**Best for:**
- WebSocket connections
- Long-polling applications
- Database connections
- API servers with varying request durations

---

### 66. Source IP Hashing

**Source IP hash:**
```haproxy
backend web_servers
    balance source
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
    server srv3 192.168.1.12:8080 check
    
    # Same client IP always goes to same server
    # Hash(client_ip) % num_servers = server_index
```

**Characteristics:**
- ✅ Session persistence without cookies
- ✅ No state required in load balancer
- ❌ Uneven distribution if few clients
- ❌ Breaks if servers added/removed

**Use cases:**
- Session persistence
- Stateful applications
- WebSocket connections
- Applications without shared session storage

**With hash-type:**
```haproxy
backend web_servers
    balance source
    hash-type consistent    # Consistent hashing (better for scaling)
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
```

**Consistent hashing benefits:**
- ✅ Minimal disruption when adding/removing servers
- ✅ Better distribution
- ✅ Predictable behavior

---

### 67. URI Hashing

**URI hash:**
```haproxy
backend cache_servers
    balance uri
    hash-type consistent
    
    server cache1 192.168.1.10:8080 check
    server cache2 192.168.1.11:8080 check
    server cache3 192.168.1.12:8080 check
    
    # Same URL always goes to same server
    # Hash(request_uri) % num_servers = server_index
```

**Use cases:**
- **Cache efficiency:** Same content always hits same cache
- **Distributed caching:** Consistent cache key distribution
- **Content routing:** Route specific content to specific servers

**URI depth:**
```haproxy
backend cache_servers
    balance uri depth 3
    # Hash only first 3 path segments
    # /api/v1/users/123 → /api/v1/users
```

**URI whole:**
```haproxy
backend cache_servers
    balance uri whole
    # Hash including query parameters
    # /api/users?page=1 vs /api/users?page=2 → different servers
```

**Example: CDN-like setup:**
```haproxy
backend static_content
    balance uri
    hash-type consistent
    
    server cdn1 192.168.1.10:80 check
    server cdn2 192.168.1.11:80 check
    server cdn3 192.168.1.12:80 check
    
    # /images/logo.png always goes to same CDN node
    # Maximizes cache hit rate
```

---

### 68. Other Algorithms

**Random:**
```haproxy
backend web_servers
    balance random
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
    
    # Randomly selects server
```

**Random with draws:**
```haproxy
backend web_servers
    balance random(2)    # Pick 2 random servers, use least loaded
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
    server srv3 192.168.1.12:8080 check
```

**URL parameter:**
```haproxy
backend web_servers
    balance url_param userid
    hash-type consistent
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
    
    # Routes based on URL parameter
    # /api?userid=123 always goes to same server
```

**Header-based:**
```haproxy
backend web_servers
    balance hdr(X-User-ID)
    hash-type consistent
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
    
    # Routes based on HTTP header value
```

**RDP Cookie:**
```haproxy
backend rdp_servers
    balance rdp-cookie
    
    server rdp1 192.168.1.10:3389 check
    server rdp2 192.168.1.11:3389 check
    
    # For RDP (Remote Desktop Protocol) load balancing
```

**First:**
```haproxy
backend static_servers
    balance first
    
    server srv1 192.168.1.10:8080 check maxconn 100
    server srv2 192.168.1.11:8080 check maxconn 100
    server srv3 192.168.1.12:8080 check maxconn 100
    
    # Uses first server until maxconn, then next
    # Good for minimizing active servers (cost optimization)
```

---

### 69. Custom Load Balancing Logic

**Stick tables for persistence:**
```haproxy
backend web_servers
    balance roundrobin
    
    # Create stick table
    stick-table type ip size 100k expire 30m
    
    # Track client IP
    stick on src
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
```

**Cookie-based persistence:**
```haproxy
backend web_servers
    balance roundrobin
    
    # Insert cookie
    cookie SERVERID insert indirect nocache
    
    server srv1 192.168.1.10:8080 check cookie srv1
    server srv2 192.168.1.11:8080 check cookie srv2
    
    # HAProxy adds: Set-Cookie: SERVERID=srv1
    # Client sends back: Cookie: SERVERID=srv1
    # Always routes to srv1
```

**Advanced routing with ACLs:**
```haproxy
frontend http_front
    bind *:80
    
    # ACLs
    acl is_api path_beg /api
    acl is_premium_user hdr(X-User-Tier) -i premium
    acl is_mobile hdr_sub(User-Agent) -i mobile
    
    # Routing logic
    use_backend premium_servers if is_premium_user
    use_backend mobile_api if is_api is_mobile
    use_backend api_servers if is_api
    default_backend web_servers

backend premium_servers
    balance leastconn
    server prem1 192.168.1.50:8080 check
    server prem2 192.168.1.51:8080 check

backend mobile_api
    balance source
    server mobile1 192.168.1.60:8080 check

backend api_servers
    balance roundrobin
    server api1 192.168.1.20:8080 check
    server api2 192.168.1.21:8080 check
```

---

### 70. Lab: Compare Load Balancing Algorithms

**Objective:** Test different algorithms and measure distribution

**Setup:**
```bash
# Start 3 backend servers
for i in 1 2 3; do
    docker run -d --name backend$i \
        -p 808$i:80 \
        -e SERVER_NAME="Backend-$i" \
        nginx
done
```

**Test configurations:**
```haproxy
# Test 1: Round Robin
backend test_rr
    balance roundrobin
    server srv1 localhost:8081 check
    server srv2 localhost:8082 check
    server srv3 localhost:8083 check

# Test 2: Least Connections
backend test_lc
    balance leastconn
    server srv1 localhost:8081 check
    server srv2 localhost:8082 check
    server srv3 localhost:8083 check

# Test 3: Source Hash
backend test_sh
    balance source
    hash-type consistent
    server srv1 localhost:8081 check
    server srv2 localhost:8082 check
    server srv3 localhost:8083 check
```

**Load test:**
```bash
# Install wrk
apt-get install wrk

# Test round-robin
wrk -t4 -c100 -d30s http://localhost:8000/

# Analyze distribution
for i in 1 2 3; do
    echo "Backend $i:"
    docker logs backend$i 2>&1 | grep GET | wc -l
done
```

**Expected results:**
```
Round Robin:
srv1: ~33% of requests
srv2: ~33% of requests
srv3: ~33% of requests

Least Connections:
srv1: ~33% (balanced)
srv2: ~33%
srv3: ~33%

Source Hash:
Varies based on client IPs
Same client always hits same server
```

---

## Section 12: Health Checks & Monitoring

### 71. Layer 3/4 Health Checks

**TCP health check (default):**
```haproxy
backend tcp_servers
    mode tcp
    
    server srv1 192.168.1.10:3306 check
    # Default: TCP connect to port 3306
    # Success if connection established
```

**Check parameters:**
```haproxy
backend db_servers
    server db1 192.168.1.10:5432 \
        check                      # Enable health check
        inter 2s                   # Check interval (2 seconds)
        rise 2                     # Successes to mark UP
        fall 3                     # Failures to mark DOWN
        on-marked-down shutdown-sessions  # Drop connections when down
```

**Check timing:**
```
inter = Normal check interval
fastinter = Interval when server is transitioning state
downinter = Interval when server is down
```

**Example:**
```haproxy
backend web_servers
    server srv1 192.168.1.10:8080 \
        check inter 2s fastinter 1s downinter 5s rise 2 fall 3
    
    # Normal: Check every 2s
    # Transitioning: Check every 1s
    # Down: Check every 5s
    # 2 consecutive successes → UP
    # 3 consecutive failures → DOWN
```

---

### 72. Layer 7 HTTP Health Checks

**HTTP health check:**
```haproxy
backend web_servers
    option httpchk GET /health HTTP/1.1\r\nHost:\ www.example.com
    
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
```

**HTTP check with expectations:**
```haproxy
backend api_servers
    option httpchk GET /health
    http-check expect status 200
    http-check expect string "healthy"
    
    server api1 192.168.1.20:3000 check
```

**Advanced HTTP checks:**
```haproxy
backend web_servers
    # Method, URI, Version, Headers
    option httpchk GET /api/health HTTP/1.1\r\nHost:\ api.example.com\r\nAuthorization:\ Bearer\ secret
    
    # Multiple expectations
    http-check expect status 200
    http-check expect ! string error
    http-check expect rstring ^\\{\"status\":\"ok\"\\}
    
    server srv1 192.168.1.10:8080 check
```

**HTTP check on different port:**
```haproxy
backend web_servers
    option httpchk GET /health
    
    server srv1 192.168.1.10:8080 check port 8888
    # Application on 8080, health check on 8888
```

**Custom health check endpoint:**
```haproxy
backend web_servers
    option httpchk GET /haproxy/health HTTP/1.1\r\nHost:\ localhost
    http-check expect status 200
    http-check expect string "status\":\"healthy\"
    
    server srv1 192.168.1.10:8080 check inter 5s
```

---

### 73. Custom Health Check Scripts

**External check (agent-check):**
```haproxy
backend web_servers
    server srv1 192.168.1.10:8080 check agent-check agent-port 9999
    
    # Agent returns:
    # - "up" or "100%" → Server is UP
    # - "down" or "0%" → Server is DOWN
    # - "50%" → Server gets 50% of traffic
    # - "drain" → No new connections, finish existing
```

**Agent check script (on backend server):**
```python
#!/usr/bin/env python3
# /usr/local/bin/health-agent.py

import socket
import os
import psutil

def check_health():
    # Check CPU usage
    cpu = psutil.cpu_percent(interval=1)
    if cpu > 90:
        return "drain"  # Too high, drain connections
    
    # Check memory
    mem = psutil.virtual_memory().percent
    if mem > 90:
        return "down"
    
    # Check disk
    disk = psutil.disk_usage('/').percent
    if disk > 95:
        return "down"
    
    # Check if application is running
    if not os.path.exists('/var/run/app.pid'):
        return "down"
    
    # Dynamic weight based on load
    if cpu < 50:
        return "100%"  # Full traffic
    elif cpu < 70:
        return "75%"   # Reduced traffic
    else:
        return "50%"   # Half traffic
    
    return "up"

# Listen on port 9999
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind(('0.0.0.0', 9999))
server_socket.listen(5)

while True:
    client, addr = server_socket.accept()
    status = check_health()
    client.send(f"{status}\n".encode())
    client.close()
```

**Run agent:**
```bash
chmod +x /usr/local/bin/health-agent.py
/usr/local/bin/health-agent.py &
```

---

### 74. Check Intervals & Timeouts

**Timing parameters:**
```haproxy
backend web_servers
    server srv1 192.168.1.10:8080 \
        check \
        inter 2000           # Check every 2 seconds (normal)
        fastinter 1000       # Check every 1 second (during transition)
        downinter 5000       # Check every 5 seconds (when down)
        rise 3               # 3 successes → UP
        fall 2               # 2 failures → DOWN
```

**Check timeout:**
```haproxy
defaults
    timeout check 5s         # Health check timeout

backend web_servers
    option httpchk GET /health
    server srv1 192.168.1.10:8080 check
    # If health check takes > 5s, it's considered failed
```

**Calculate check frequency:**
```
Total checks per minute = 60 / inter
Example: inter 2s → 30 checks/minute

For 10 servers with inter 2s:
Total checks = 10 * 30 = 300 checks/minute
```

**Best practices:**
```haproxy
# Fast checks for critical services
server critical 192.168.1.10:8080 check inter 1s rise 2 fall 2

# Slower checks for non-critical
server batch 192.168.1.20:8080 check inter 10s rise 3 fall 3

# Very slow checks for expensive health checks
server db 192.168.1.30:5432 check inter 30s rise 2 fall 5
```

---

### 75. Rise & Fall Parameters

**State transitions:**
```
DOWN → (rise successes) → UP
UP → (fall failures) → DOWN
```

**Example:**
```haproxy
server srv1 192.168.1.10:8080 check inter 2s rise 3 fall 2

# DOWN → UP: Need 3 consecutive successful checks (6 seconds)
# UP → DOWN: Need 2 consecutive failed checks (4 seconds)
```

**Tuning guidelines:**
```haproxy
# Conservative (avoid flapping)
rise 5 fall 3
# Takes longer to bring server up, slower to mark down

# Aggressive (quick failover)
rise 2 fall 2
# Faster state changes, more sensitive to transient issues

# Balanced (recommended)
rise 2 fall 3
# Quick to bring up, slower to mark down
```

**Real-world scenarios:**
```haproxy
# Web servers (tolerate brief issues)
server web1 192.168.1.10:8080 check inter 2s rise 2 fall 3

# Database servers (avoid false positives)
server db1 192.168.1.20:5432 check inter 5s rise 3 fall 5

# Cache servers (quick failover)
server cache1 192.168.1.30:6379 check inter 1s rise 2 fall 2

# Batch servers (slow to mark down)
server batch1 192.168.1.40:8080 check inter 10s rise 2 fall 10
```

---

### 76. Observability & Stats Socket

**Stats socket configuration:**
```haproxy
global
    stats socket /var/run/haproxy.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
```

**Query commands:**
```bash
# Show general info
echo "show info" | socat stdio /var/run/haproxy.sock

# Show statistics
echo "show stat" | socat stdio /var/run/haproxy.sock

# Show frontend/backend details
echo "show stat" | socat stdio /var/run/haproxy.sock | grep -E "^(frontend|backend)"

# Show servers state
echo "show servers state" | socat stdio /var/run/haproxy.sock

# Show current sessions
echo "show sess" | socat stdio /var/run/haproxy.sock

# Show errors
echo "show errors" | socat stdio /var/run/haproxy.sock

# Show pools (memory)
echo "show pools" | socat stdio /var/run/haproxy.sock

# Show backend info
echo "show backend" | socat stdio /var/run/haproxy.sock
```

**Runtime management:**
```bash
# Disable server (no new connections, finish existing)
echo "disable server mybackend/srv1" | socat stdio /var/run/haproxy.sock

# Enable server
echo "enable server mybackend/srv1" | socat stdio /var/run/haproxy.sock

# Drain server (graceful shutdown)
echo "set server mybackend/srv1 state drain" | socat stdio /var/run/haproxy.sock

# Ready server
echo "set server mybackend/srv1 state ready" | socat stdio /var/run/haproxy.sock

# Set server weight
echo "set weight mybackend/srv1 50" | socat stdio /var/run/haproxy.sock

# Set server maxconn
echo "set maxconn server mybackend/srv1 1000" | socat stdio /var/run/haproxy.sock

# Show server state
echo "show servers state mybackend" | socat stdio /var/run/haproxy.sock
```

**Monitoring script:**
```bash
#!/bin/bash
# /usr/local/bin/haproxy-monitor.sh

SOCKET="/var/run/haproxy.sock"

# Get stats for all backends
echo "show stat" | socat stdio $SOCKET | \
    awk -F, '$1 !~ /^#/ && $2 != "BACKEND" && $2 != "FRONTEND" {
        printf "Backend: %-20s Server: %-15s Status: %-10s Active: %-5s Total: %-10s\\n",
               $1, $2, $18, $5, $8
    }'

# Check for DOWN servers
DOWN_SERVERS=$(echo "show stat" | socat stdio $SOCKET | \
    awk -F, '$1 !~ /^#/ && $18 == "DOWN" {print $1"/"$2}')

if [ -n "$DOWN_SERVERS" ]; then
    echo "WARNING: Servers are DOWN:"
    echo "$DOWN_SERVERS"
fi
```

---

## 🎯 Key Takeaways - Module 4

✅ **Configuration:** global → defaults → frontend → backend structure  
✅ **Load balancing:** roundrobin, leastconn, source, uri, hash algorithms  
✅ **Health checks:** L3/L4 (TCP), L7 (HTTP), custom agent checks  
✅ **Server parameters:** check, inter, rise, fall, weight, maxconn  
✅ **Stats interface:** Web UI and runtime API for monitoring  
✅ **Runtime management:** Enable/disable servers without reload  
✅ **Logging:** Comprehensive logging with custom formats  

---

**Next:** [Module 5 — Performance & Optimization](module-05-performance-optimization.md)

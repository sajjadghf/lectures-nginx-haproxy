# Module 9 — Advanced Patterns & Use Cases

---

## Section 23: API Gateway Patterns

### 148. API Gateway Architecture

**API Gateway responsibilities:**
```
┌──────────┐
│ Clients  │
└────┬─────┘
     │
     ▼
┌─────────────────────────────┐
│      API Gateway            │
│  ┌─────────────────────┐   │
│  │ Authentication      │   │
│  │ Rate Limiting       │   │
│  │ Request Transform   │   │
│  │ Response Transform  │   │
│  │ Caching             │   │
│  │ Logging             │   │
│  └─────────────────────┘   │
└────┬──────┬──────┬──────────┘
     │      │      │
     ▼      ▼      ▼
  ┌────┐ ┌────┐ ┌────┐
  │MS1 │ │MS2 │ │MS3 │
  └────┘ └────┘ └────┘
```

**Basic API Gateway:**
```nginx
http {
    # API key validation
    map $http_x_api_key $api_client {
        "key_abc123" "client1";
        "key_def456" "client2";
        "key_ghi789" "client3";
        default "invalid";
    }
    
    # Rate limiting per client
    limit_req_zone $api_client zone=api_limit:10m rate=100r/s;
    
    # Upstream services
    upstream user_service {
        server users.internal:8080;
        keepalive 32;
    }
    
    upstream order_service {
        server orders.internal:8080;
        keepalive 32;
    }
    
    upstream product_service {
        server products.internal:8080;
        keepalive 32;
    }
    
    server {
        listen 443 ssl http2;
        server_name api.example.com;
        
        # SSL config
        ssl_certificate /etc/ssl/certs/api.example.com.crt;
        ssl_certificate_key /etc/ssl/private/api.example.com.key;
        
        # Validate API key
        if ($api_client = "invalid") {
            return 401 '{"error": "Invalid API key"}';
        }
        
        # Apply rate limiting
        limit_req zone=api_limit burst=50 nodelay;
        
        # Common proxy settings
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Client-ID $api_client;
        proxy_set_header X-Request-ID $request_id;
        
        # User service
        location /api/v1/users {
            proxy_pass http://user_service/users;
        }
        
        # Order service
        location /api/v1/orders {
            proxy_pass http://order_service/orders;
        }
        
        # Product service
        location /api/v1/products {
            proxy_pass http://product_service/products;
        }
        
        # Health check
        location /health {
            access_log off;
            return 200 '{"status": "ok"}';
            add_header Content-Type application/json;
        }
    }
}
```

---

### 149. Request/Response Transformation

**URL rewriting:**
```nginx
# Strip /api/v1 prefix before proxying
location /api/v1/ {
    rewrite ^/api/v1/(.*)$ /$1 break;
    proxy_pass http://backend;
}

# Add prefix
location /legacy/ {
    rewrite ^/legacy/(.*)$ /api/v2/$1 break;
    proxy_pass http://backend;
}

# Version routing
location ~ /api/v([0-9]+)/ {
    set $version $1;
    proxy_pass http://backend_v$version;
}
```

**Header manipulation:**
```nginx
location /api/ {
    # Remove sensitive headers from request
    proxy_set_header Authorization "";
    proxy_set_header Cookie "";
    
    # Add custom headers
    proxy_set_header X-Gateway "nginx";
    proxy_set_header X-Request-Start $msec;
    proxy_set_header X-Request-ID $request_id;
    
    # Response headers
    proxy_hide_header X-Powered-By;
    proxy_hide_header Server;
    add_header X-Gateway-Version "1.0";
    add_header X-Response-Time $upstream_response_time;
    
    proxy_pass http://backend;
}
```

**Body transformation (using Lua):**
```nginx
location /api/transform {
    access_by_lua_block {
        ngx.req.read_body()
        local body = ngx.req.get_body_data()
        if body then
            -- Parse and modify JSON
            local cjson = require "cjson"
            local data = cjson.decode(body)
            data.timestamp = ngx.now()
            data.gateway = "nginx"
            ngx.req.set_body_data(cjson.encode(data))
        end
    }
    
    proxy_pass http://backend;
}
```

---

### 150. Aggregation & Composition

**Simple aggregation:**
```nginx
# Fetch from multiple backends
location /api/dashboard {
    content_by_lua_block {
        local http = require "resty.http"
        local cjson = require "cjson"
        local httpc = http.new()
        
        -- Fetch user info
        local res1, err1 = httpc:request_uri("http://user-service/api/user", {
            method = "GET",
            headers = {
                ["Authorization"] = ngx.var.http_authorization
            }
        })
        
        -- Fetch orders
        local res2, err2 = httpc:request_uri("http://order-service/api/orders", {
            method = "GET",
            headers = {
                ["Authorization"] = ngx.var.http_authorization
            }
        })
        
        -- Combine responses
        local response = {
            user = cjson.decode(res1.body),
            orders = cjson.decode(res2.body)
        }
        
        ngx.header.content_type = "application/json"
        ngx.say(cjson.encode(response))
    }
}
```

**GraphQL-style aggregation:**
```nginx
location /api/graphql {
    content_by_lua_block {
        local cjson = require "cjson"
        local http = require "resty.http"
        
        ngx.req.read_body()
        local body = ngx.req.get_body_data()
        local query = cjson.decode(body)
        
        local results = {}
        
        -- Resolve each field
        if query.fields.user then
            local httpc = http.new()
            local res = httpc:request_uri("http://user-service/api/user")
            results.user = cjson.decode(res.body)
        end
        
        if query.fields.posts then
            local httpc = http.new()
            local res = httpc:request_uri("http://post-service/api/posts")
            results.posts = cjson.decode(res.body)
        end
        
        ngx.header.content_type = "application/json"
        ngx.say(cjson.encode(results))
    }
}
```

---

### 151. Circuit Breaker Pattern

**Basic circuit breaker:**
```nginx
# Track failures in shared dict
lua_shared_dict circuit_breaker 10m;

upstream backend {
    server backend1.example.com:8080 max_fails=3 fail_timeout=30s;
    server backend2.example.com:8080 backup;
}

location /api/ {
    access_by_lua_block {
        local circuit = ngx.shared.circuit_breaker
        local key = "backend_circuit"
        local failures = circuit:get(key) or 0
        
        -- Circuit open (too many failures)
        if failures >= 10 then
            ngx.status = 503
            ngx.say('{"error": "Service temporarily unavailable"}')
            ngx.exit(503)
        end
    }
    
    proxy_pass http://backend;
    
    # Track failures
    log_by_lua_block {
        local circuit = ngx.shared.circuit_breaker
        local key = "backend_circuit"
        
        if ngx.status >= 500 then
            circuit:incr(key, 1, 0)
        else
            circuit:set(key, 0)
        end
    }
}
```

**Advanced circuit breaker with timeout:**
```nginx
location /api/ {
    access_by_lua_block {
        local circuit = ngx.shared.circuit_breaker
        local key = "circuit_state"
        local failures_key = "failures"
        local last_failure_key = "last_failure"
        
        local state = circuit:get(key) or "closed"
        local failures = circuit:get(failures_key) or 0
        local last_failure = circuit:get(last_failure_key) or 0
        local now = ngx.now()
        
        -- Circuit states: closed, open, half_open
        if state == "open" then
            -- Check if timeout has passed (30 seconds)
            if now - last_failure > 30 then
                circuit:set(key, "half_open")
                ngx.log(ngx.WARN, "Circuit breaker: half-open")
            else
                ngx.status = 503
                ngx.say('{"error": "Circuit breaker open"}')
                ngx.exit(503)
            end
        end
    }
    
    proxy_pass http://backend;
    
    log_by_lua_block {
        local circuit = ngx.shared.circuit_breaker
        local key = "circuit_state"
        local failures_key = "failures"
        local last_failure_key = "last_failure"
        
        local state = circuit:get(key) or "closed"
        local failures = circuit:get(failures_key) or 0
        
        if ngx.status >= 500 then
            failures = failures + 1
            circuit:set(failures_key, failures)
            circuit:set(last_failure_key, ngx.now())
            
            if failures >= 5 then
                circuit:set(key, "open")
                ngx.log(ngx.ERR, "Circuit breaker: opened")
            end
        else
            if state == "half_open" then
                -- Success, close circuit
                circuit:set(key, "closed")
                circuit:set(failures_key, 0)
                ngx.log(ngx.WARN, "Circuit breaker: closed")
            else
                circuit:set(failures_key, 0)
            end
        end
    }
}
```

---

### 152. Retry Logic & Timeout Strategies

**Configurable retries:**
```nginx
location /api/ {
    # Retry on errors
    proxy_next_upstream error timeout http_502 http_503 http_504;
    proxy_next_upstream_tries 3;
    proxy_next_upstream_timeout 10s;
    
    # Timeouts
    proxy_connect_timeout 3s;
    proxy_send_timeout 10s;
    proxy_read_timeout 10s;
    
    proxy_pass http://backend;
}
```

**Conditional retry:**
```nginx
# Only retry on GET/HEAD
map $request_method $retry_policy {
    GET "error timeout http_502 http_503 http_504";
    HEAD "error timeout http_502 http_503 http_504";
    default "off";
}

location /api/ {
    proxy_next_upstream $retry_policy;
    proxy_next_upstream_tries 3;
    proxy_pass http://backend;
}
```

**Exponential backoff (with Lua):**
```nginx
location /api/retry {
    content_by_lua_block {
        local http = require "resty.http"
        local httpc = http.new()
        
        local max_retries = 3
        local base_delay = 0.1  -- 100ms
        
        for attempt = 1, max_retries do
            local res, err = httpc:request_uri("http://backend/api/endpoint", {
                method = "GET",
                headers = {
                    ["Authorization"] = ngx.var.http_authorization
                }
            })
            
            if res and res.status < 500 then
                ngx.status = res.status
                ngx.say(res.body)
                return
            end
            
            if attempt < max_retries then
                -- Exponential backoff: 100ms, 200ms, 400ms
                local delay = base_delay * (2 ^ (attempt - 1))
                ngx.sleep(delay)
                ngx.log(ngx.WARN, "Retry attempt ", attempt, " after ", delay, "s")
            end
        end
        
        ngx.status = 503
        ngx.say('{"error": "Service unavailable after retries"}')
    }
}
```

---

## Section 24: Deployment Patterns

### 153. Blue-Green Deployments

**Setup:**
```nginx
# Define both environments
upstream blue {
    server blue-app1.internal:8080;
    server blue-app2.internal:8080;
}

upstream green {
    server green-app1.internal:8080;
    server green-app2.internal:8080;
}

# Map to select active environment
map $cookie_environment $backend {
    "green" green;
    default blue;
}

server {
    location / {
        proxy_pass http://$backend;
    }
}
```

**Switch traffic (reload config):**
```nginx
# Initial: blue is active
map $cookie_environment $backend {
    "green" green;
    default blue;  # 100% to blue
}

# Switch to green
map $cookie_environment $backend {
    "blue" blue;
    default green;  # 100% to green
}
```

**Gradual switch (with header):**
```nginx
map $http_x_version $backend {
    "green" green;
    default blue;
}

# Clients send X-Version: green to access new version
```

---

### 154. Canary Releases

**Percentage-based canary:**
```nginx
# 90% to stable, 10% to canary
split_clients "${remote_addr}${request_uri}" $variant {
    90%     stable;
    *       canary;
}

upstream stable {
    server stable-app1.internal:8080;
    server stable-app2.internal:8080;
}

upstream canary {
    server canary-app1.internal:8080;
}

server {
    location / {
        proxy_pass http://$variant;
        add_header X-Variant $variant;
    }
}
```

**Header-based canary:**
```nginx
map $http_x_canary $backend {
    "true" canary;
    default stable;
}

upstream stable {
    server stable-app1.internal:8080;
}

upstream canary {
    server canary-app1.internal:8080;
}

server {
    location / {
        proxy_pass http://$backend;
    }
}

# Usage:
# curl -H "X-Canary: true" https://example.com
```

**Cookie-based canary (sticky):**
```nginx
map $cookie_canary $backend {
    "true" canary;
    default stable;
}

upstream stable {
    server stable-app1.internal:8080;
}

upstream canary {
    server canary-app1.internal:8080;
}

server {
    location / {
        # Set cookie for canary users
        if ($backend = "canary") {
            add_header Set-Cookie "canary=true; Path=/; Max-Age=86400";
        }
        
        proxy_pass http://$backend;
        add_header X-Backend $backend;
    }
    
    # Endpoint to opt-in to canary
    location /canary/opt-in {
        add_header Set-Cookie "canary=true; Path=/; Max-Age=86400";
        return 302 /;
    }
    
    # Endpoint to opt-out
    location /canary/opt-out {
        add_header Set-Cookie "canary=false; Path=/; Max-Age=0";
        return 302 /;
    }
}
```

---

### 155. A/B Testing

**User-based A/B testing:**
```nginx
# Split based on user ID hash
map $cookie_user_id $ab_variant {
    ~^[0-4] "variant_a";
    ~^[5-9] "variant_b";
    default "variant_a";
}

upstream variant_a {
    server app-a1.internal:8080;
}

upstream variant_b {
    server app-b1.internal:8080;
}

server {
    location / {
        proxy_pass http://$ab_variant;
        add_header X-AB-Variant $ab_variant;
    }
}
```

**Geo-based A/B testing:**
```nginx
# Load GeoIP
geo $ab_variant {
    default "variant_a";
    
    # US users get variant B
    1.0.0.0/8 "variant_b";
    # Add US IP ranges
}

server {
    location / {
        proxy_pass http://$ab_variant;
    }
}
```

**Advanced A/B with tracking:**
```nginx
location / {
    access_by_lua_block {
        local ab_variant = ngx.var.cookie_ab_variant
        
        -- Assign variant if not set
        if not ab_variant then
            -- 50/50 split
            if math.random() < 0.5 then
                ab_variant = "a"
            else
                ab_variant = "b"
            end
            
            -- Set cookie
            ngx.header["Set-Cookie"] = "ab_variant=" .. ab_variant .. "; Path=/; Max-Age=2592000"
        end
        
        ngx.var.backend = "variant_" .. ab_variant
    }
    
    proxy_pass http://$backend;
    
    # Log for analytics
    log_by_lua_block {
        local variant = ngx.var.cookie_ab_variant
        local status = ngx.status
        -- Send to analytics service
        ngx.log(ngx.INFO, "AB_TEST: variant=", variant, " status=", status)
    }
}
```

---

### 156. Feature Flags

**Simple feature flags:**
```nginx
# Feature flag map
map $http_x_feature_flags $enable_new_api {
    ~*new_api "true";
    default "false";
}

server {
    location /api/users {
        if ($enable_new_api = "true") {
            proxy_pass http://new_api_backend;
            break;
        }
        
        proxy_pass http://old_api_backend;
    }
}
```

**User-based feature flags:**
```nginx
# Premium users get new features
map $cookie_user_tier $backend {
    "premium" "new_backend";
    default "old_backend";
}

server {
    location / {
        proxy_pass http://$backend;
    }
}
```

**External feature flag service:**
```nginx
location /api/ {
    access_by_lua_block {
        local http = require "resty.http"
        local cjson = require "cjson"
        local httpc = http.new()
        
        -- Check feature flag service
        local res, err = httpc:request_uri("http://feature-flags:8080/check", {
            method = "POST",
            body = cjson.encode({
                user_id = ngx.var.cookie_user_id,
                feature = "new_api"
            }),
            headers = {
                ["Content-Type"] = "application/json"
            }
        })
        
        local flags = cjson.decode(res.body)
        
        if flags.new_api then
            ngx.var.backend = "new_api_backend"
        else
            ngx.var.backend = "old_api_backend"
        end
    }
    
    proxy_pass http://$backend;
}
```

---

### 157. Shadow Traffic / Dark Launching

**Mirror requests to new backend:**
```nginx
location /api/ {
    # Serve from production
    proxy_pass http://production_backend;
    
    # Mirror to new backend (async, doesn't affect response)
    mirror /mirror;
    mirror_request_body on;
}

location = /mirror {
    internal;
    proxy_pass http://new_backend$request_uri;
    
    # Ignore response
    proxy_read_timeout 1s;
    proxy_connect_timeout 1s;
}
```

**Conditional mirroring:**
```nginx
# Mirror only POST requests
map $request_method $mirror_backend {
    POST /mirror;
    default "";
}

location /api/ {
    proxy_pass http://production_backend;
    
    if ($mirror_backend != "") {
        mirror $mirror_backend;
    }
}

location = /mirror {
    internal;
    proxy_pass http://new_backend$request_uri;
}
```

**Sample traffic (10%):**
```nginx
location /api/ {
    proxy_pass http://production_backend;
    
    # Mirror 10% of traffic
    access_by_lua_block {
        if math.random() < 0.1 then
            ngx.var.do_mirror = "1"
        end
    }
    
    mirror /mirror;
}

location = /mirror {
    internal;
    
    # Only mirror if flag is set
    if ($do_mirror != "1") {
        return 200;
    }
    
    proxy_pass http://new_backend$request_uri;
}
```

---

## Section 25: Edge Computing & CDN

### 158. Edge Caching Strategies

**Cache configuration:**
```nginx
proxy_cache_path /var/cache/nginx/edge 
    levels=1:2 
    keys_zone=edge_cache:100m 
    max_size=10g 
    inactive=60m 
    use_temp_path=off;

server {
    location / {
        proxy_cache edge_cache;
        
        # Cache successful responses
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;
        
        # Cache key
        proxy_cache_key "$scheme$request_method$host$request_uri";
        
        # Bypass cache for certain conditions
        proxy_cache_bypass $cookie_nocache $arg_nocache;
        
        # Cache headers
        add_header X-Cache-Status $upstream_cache_status;
        
        proxy_pass http://origin;
    }
}
```

**Cache purging:**
```nginx
# Cache purge endpoint
location ~ /purge(/.*) {
    allow 127.0.0.1;
    deny all;
    
    proxy_cache_purge edge_cache "$scheme$request_method$host$1";
}

# Usage:
# curl http://localhost/purge/api/users
```

**Cache warming:**
```bash
#!/bin/bash
# cache_warm.sh

URLS=(
    "https://example.com/"
    "https://example.com/api/products"
    "https://example.com/api/users"
)

for url in "${URLS[@]}"; do
    curl -s -o /dev/null "$url"
    echo "Warmed: $url"
done
```

---

### 159. CDN Integration

**CloudFlare setup:**
```nginx
# Detect CloudFlare
set $cf_visitor "";
if ($http_cf_visitor) {
    set $cf_visitor $http_cf_visitor;
}

server {
    # Trust CloudFlare IPs
    set_real_ip_from 103.21.244.0/22;
    set_real_ip_from 103.22.200.0/22;
    # ... (add all CloudFlare IPs)
    
    real_ip_header CF-Connecting-IP;
    
    location / {
        # Cache control for CloudFlare
        add_header Cache-Control "public, max-age=3600";
        add_header CDN-Cache-Control "public, max-age=7200";
        
        proxy_pass http://origin;
    }
    
    # Don't cache dynamic content
    location /api/ {
        add_header Cache-Control "private, no-cache";
        proxy_pass http://origin;
    }
}
```

**AWS CloudFront:**
```nginx
server {
    # Trust CloudFront IPs
    set_real_ip_from 0.0.0.0/0;  # Or specific CloudFront ranges
    real_ip_header X-Forwarded-For;
    
    location / {
        # Set cache headers for CloudFront
        expires 1h;
        add_header Cache-Control "public, immutable";
        
        # Vary header for CloudFront
        add_header Vary "Accept-Encoding";
        
        proxy_pass http://origin;
    }
    
    # API - no caching
    location /api/ {
        expires -1;
        add_header Cache-Control "no-store, no-cache, must-revalidate";
        proxy_pass http://origin;
    }
}
```

---

### 160. Geo-Routing

**Geo-based routing:**
```nginx
# Load GeoIP module
geo $geo_backend {
    default us_backend;
    
    # Europe
    2.16.0.0/13 eu_backend;
    2.24.0.0/13 eu_backend;
    
    # Asia
    1.0.0.0/8 asia_backend;
    14.0.0.0/8 asia_backend;
}

upstream us_backend {
    server us-east-1.example.com:8080;
}

upstream eu_backend {
    server eu-west-1.example.com:8080;
}

upstream asia_backend {
    server ap-east-1.example.com:8080;
}

server {
    location / {
        proxy_pass http://$geo_backend;
        add_header X-Region $geo_backend;
    }
}
```

**Country-specific content:**
```nginx
http {
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    
    map $geoip_country_code $redirect_url {
        US https://us.example.com;
        GB https://uk.example.com;
        FR https://fr.example.com;
        default https://www.example.com;
    }
    
    server {
        listen 80;
        server_name example.com;
        
        return 302 $redirect_url$request_uri;
    }
}
```

---

### 161. Multi-Region Failover

**Active-active multi-region:**
```nginx
# Primary region
upstream us_primary {
    server us-east-1a.example.com:8080 max_fails=3 fail_timeout=10s;
    server us-east-1b.example.com:8080 max_fails=3 fail_timeout=10s;
}

# Backup region
upstream us_backup {
    server us-west-2a.example.com:8080;
    server us-west-2b.example.com:8080;
}

server {
    location / {
        # Try primary, fallback to backup
        error_page 502 503 504 = @backup;
        proxy_pass http://us_primary;
        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
    }
    
    location @backup {
        proxy_pass http://us_backup;
    }
}
```

---

### 162. Lab: Build Multi-Region API Gateway

**Objective:** Create API gateway with geo-routing and caching

**Architecture:**
```
         ┌─────────┐
         │ Client  │
         └────┬────┘
              │
              ▼
       ┌────────────┐
       │ API Gateway│
       │   (Nginx)  │
       └──┬─────┬───┘
          │     │
    ┌─────┘     └─────┐
    │                 │
    ▼                 ▼
┌────────┐       ┌────────┐
│ US-EAST│       │ EU-WEST│
└────────┘       └────────┘
```

**Configuration:**
```nginx
# /etc/nginx/nginx.conf

http {
    # GeoIP
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    
    # Cache
    proxy_cache_path /var/cache/nginx/api 
        levels=1:2 
        keys_zone=api_cache:50m 
        max_size=5g 
        inactive=30m;
    
    # API key validation
    map $http_x_api_key $api_client {
        "demo_key_123" "demo_client";
        default "invalid";
    }
    
    # Rate limiting
    limit_req_zone $api_client zone=api_limit:10m rate=100r/s;
    
    # Geo routing
    map $geoip_country_code $geo_backend {
        default us_backend;
        
        GB eu_backend;
        FR eu_backend;
        DE eu_backend;
        IT eu_backend;
        ES eu_backend;
    }
    
    # Upstreams
    upstream us_backend {
        least_conn;
        server us-east-1.example.com:8080 max_fails=3 fail_timeout=10s;
        server us-west-1.example.com:8080 max_fails=3 fail_timeout=10s backup;
        keepalive 32;
    }
    
    upstream eu_backend {
        least_conn;
        server eu-west-1.example.com:8080 max_fails=3 fail_timeout=10s;
        server eu-central-1.example.com:8080 max_fails=3 fail_timeout=10s backup;
        keepalive 32;
    }
    
    # JSON logging
    log_format api_json escape=json '{'
        '"time":"$time_iso8601",'
        '"client":"$api_client",'
        '"region":"$geo_backend",'
        '"country":"$geoip_country_code",'
        '"method":"$request_method",'
        '"uri":"$request_uri",'
        '"status":$status,'
        '"response_time":$request_time,'
        '"cache":"$upstream_cache_status"'
    '}';
    
    server {
        listen 443 ssl http2;
        server_name api.example.com;
        
        ssl_certificate /etc/ssl/certs/api.example.com.crt;
        ssl_certificate_key /etc/ssl/private/api.example.com.key;
        
        access_log /var/log/nginx/api.log api_json;
        
        # Validate API key
        if ($api_client = "invalid") {
            return 401 '{"error": "Invalid API key"}';
        }
        
        # Rate limiting
        limit_req zone=api_limit burst=50 nodelay;
        limit_req_status 429;
        
        # Health check
        location /health {
            access_log off;
            return 200 '{"status":"ok"}';
            add_header Content-Type application/json;
        }
        
        # API endpoints
        location /api/v1/ {
            # Cache GET requests
            proxy_cache api_cache;
            proxy_cache_methods GET;
            proxy_cache_valid 200 5m;
            proxy_cache_key "$request_method$host$request_uri";
            proxy_cache_bypass $arg_nocache;
            
            # Headers
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Client-ID $api_client;
            proxy_set_header X-Request-ID $request_id;
            proxy_set_header X-Region $geo_backend;
            
            # Response headers
            add_header X-Cache-Status $upstream_cache_status;
            add_header X-Region $geo_backend;
            add_header X-Request-ID $request_id;
            
            # Timeouts
            proxy_connect_timeout 3s;
            proxy_send_timeout 10s;
            proxy_read_timeout 10s;
            
            # Retry logic
            proxy_next_upstream error timeout http_502 http_503 http_504;
            proxy_next_upstream_tries 2;
            
            # Route to region
            proxy_pass http://$geo_backend;
        }
    }
}
```

**Test:**
```bash
# Test from different regions
curl -H "X-API-Key: demo_key_123" https://api.example.com/api/v1/users

# Check headers
curl -I -H "X-API-Key: demo_key_123" https://api.example.com/api/v1/users

# Response:
# X-Cache-Status: MISS (first request)
# X-Region: us_backend
# X-Request-ID: 123abc...

# Second request should be cached
# X-Cache-Status: HIT
```

---

## 🎯 Key Takeaways - Module 9

✅ **API Gateway:** Centralize auth, rate limiting, routing, and transformation  
✅ **Circuit breaker:** Prevent cascading failures with automatic service isolation  
✅ **Blue-green deployments:** Zero-downtime releases with instant rollback  
✅ **Canary releases:** Gradual rollout to subset of users for risk mitigation  
✅ **A/B testing:** Route traffic variants for feature experimentation  
✅ **Shadow traffic:** Test new versions without affecting production responses  
✅ **Geo-routing:** Route users to nearest region for better latency  

---

**Next:** [Module 10 — Production Best Practices](module-10-production-best-practices.md)

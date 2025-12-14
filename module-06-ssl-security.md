# Module 6 — SSL/TLS & Security

---

## Section 16: SSL/TLS Configuration

### 98. Certificate Management

**Generate self-signed certificate (testing):**
```bash
# Generate private key and certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/nginx-selfsigned.key \
    -out /etc/ssl/certs/nginx-selfsigned.crt \
    -subj "/C=US/ST=State/L=City/O=Org/CN=example.com"

# Create Diffie-Hellman parameters
openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
```

**Let's Encrypt with Certbot:**
```bash
# Install certbot
apt-get install certbot python3-certbot-nginx

# Obtain certificate
certbot --nginx -d example.com -d www.example.com

# Auto-renewal (already set up by certbot)
certbot renew --dry-run

# Manual renewal cron
0 0,12 * * * certbot renew --quiet --post-hook "systemctl reload nginx"
```

**Certificate file structure:**
```
/etc/ssl/
├── certs/
│   ├── example.com.crt       # Certificate
│   ├── ca-bundle.crt         # CA chain
│   └── dhparam.pem           # DH parameters
└── private/
    └── example.com.key        # Private key (secure!)
```

**Nginx SSL configuration:**
```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    # Certificate and key
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
    
    # Intermediate certificates
    ssl_trusted_certificate /etc/ssl/certs/ca-bundle.crt;
    
    # DH parameters
    ssl_dhparam /etc/ssl/certs/dhparam.pem;
}
```

---

### 99. SSL Protocols & Cipher Suites

**Modern SSL configuration (recommended):**
```nginx
ssl_protocols TLSv1.2 TLSv1.3;

# Cipher suites for TLS 1.2
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';

# Prefer server ciphers
ssl_prefer_server_ciphers on;

# TLS 1.3 cipher suites (automatic)
ssl_conf_command Ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256;
```

**SSL configuration levels:**

**A+ Rating (strictest):**
```nginx
ssl_protocols TLSv1.3;  # TLS 1.3 only
ssl_prefer_server_ciphers off;  # TLS 1.3 doesn't need this
ssl_ecdh_curve X25519:secp384r1;
```

**A Rating (balanced):**
```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers on;
```

**Compatible (legacy support):**
```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'HIGH:!aNULL:!MD5';
ssl_prefer_server_ciphers on;
```

---

### 100. Perfect Forward Secrecy

**Enable PFS:**
```nginx
# Use ECDHE cipher suites (provides PFS)
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';

# Specify elliptic curves
ssl_ecdh_curve X25519:secp384r1:secp256k1;

# DH parameters (for DHE ciphers, less common now)
ssl_dhparam /etc/ssl/certs/dhparam.pem;
```

**What is PFS:**
```
Without PFS:
If private key is compromised, ALL past sessions can be decrypted

With PFS:
Each session uses unique ephemeral keys
Compromising private key doesn't reveal past sessions
```

**Verify PFS:**
```bash
# Test with openssl
openssl s_client -connect example.com:443 -cipher ECDHE

# Check cipher suite
curl -vI https://example.com 2>&1 | grep "SSL connection"
```

---

### 101. OCSP Stapling

**Enable OCSP stapling:**
```nginx
ssl_stapling on;
ssl_stapling_verify on;

# Resolver for OCSP requests
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;

# Trusted certificate for stapling verification
ssl_trusted_certificate /etc/ssl/certs/ca-bundle.crt;
```

**Benefits:**
- Faster SSL handshake (no OCSP lookup by client)
- Privacy (client doesn't contact CA)
- Reliability (works even if OCSP responder is down)

**Verify OCSP stapling:**
```bash
echo | openssl s_client -connect example.com:443 -status 2>&1 | grep "OCSP Response"
```

**Test OCSP manually:**
```bash
# Extract OCSP URL from certificate
openssl x509 -in cert.pem -noout -ocsp_uri

# Check OCSP status
openssl ocsp -issuer ca.pem -cert cert.pem -url http://ocsp.example.com
```

---

### 102. SSL Session Caching

**Session cache configuration:**
```nginx
# Session cache (reuse SSL session)
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;

# Session tickets (alternative to session cache)
ssl_session_tickets off;  # Disable for better security (breaks PFS)
```

**Cache types:**
```nginx
# Built-in cache (per worker, not shared)
ssl_session_cache builtin:1000;

# Shared cache (across workers, recommended)
ssl_session_cache shared:SSL:10m;  # 10MB = ~40,000 sessions

# Both
ssl_session_cache builtin:1000 shared:SSL:10m;

# Disable
ssl_session_cache off;
```

**Session resumption flow:**
```
First connection:
Client → Full SSL handshake → Server
(Expensive: 2 RTT + crypto)

Subsequent connections (with session cache):
Client → Session ID → Server → Resume
(Fast: 1 RTT)
```

**Monitor cache:**
```bash
# Check session cache stats
curl http://localhost/nginx_status

# Look for:
# ssl_session_cache_hits
# ssl_session_cache_misses
```

---

### 103. HTTP/2 & HTTP/3 Configuration

**HTTP/2 setup:**
```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
    
    # HTTP/2 settings
    http2_max_field_size 16k;
    http2_max_header_size 32k;
    http2_max_requests 1000;
    http2_recv_timeout 30s;
}
```

**HTTP/3 (QUIC) setup:**
```nginx
server {
    listen 443 ssl http2;
    listen 443 quic reuseport;  # HTTP/3
    
    server_name example.com;
    
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
    
    # Advertise HTTP/3
    add_header Alt-Svc 'h3=":443"; ma=86400';
}
```

**HTTP/2 push:**
```nginx
location / {
    # Push resources
    http2_push /css/style.css;
    http2_push /js/app.js;
    
    root /var/www/html;
}
```

**Verify HTTP/2:**
```bash
curl -I --http2 https://example.com

# Or use browser developer tools
# Protocol column should show "h2"
```

---

### 104. Let's Encrypt Integration

**Automated certificate management:**
```bash
# Install certbot
apt-get update
apt-get install certbot python3-certbot-nginx

# Obtain and install certificate
certbot --nginx -d example.com -d www.example.com \
    --non-interactive --agree-tos \
    --email admin@example.com \
    --redirect

# Certificate files location:
# /etc/letsencrypt/live/example.com/
```

**Nginx configuration (certbot auto-generated):**
```nginx
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
    
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
```

**Auto-renewal:**
```bash
# Test renewal
certbot renew --dry-run

# Cron job (already installed by certbot)
cat /etc/cron.d/certbot

# Manual cron
0 0,12 * * * certbot renew --quiet --deploy-hook "systemctl reload nginx"
```

**Wildcard certificates:**
```bash
# DNS challenge required for wildcard
certbot certonly --manual --preferred-challenges dns \
    -d example.com -d *.example.com

# Follow instructions to add TXT record to DNS
```

---

## Section 17: Security Hardening

### 105. Rate Limiting & DDoS Protection

**Request rate limiting:**
```nginx
http {
    # Define zones
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=login:10m rate=3r/m;
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;
    
    server {
        # General rate limit
        location / {
            limit_req zone=general burst=20 nodelay;
            limit_req_status 429;
        }
        
        # Strict limit for login
        location /login {
            limit_req zone=login burst=5;
            limit_req_status 429;
        }
        
        # Higher limit for API
        location /api/ {
            limit_req zone=api burst=50 nodelay;
        }
    }
}
```

**Connection limiting:**
```nginx
http {
    limit_conn_zone $binary_remote_addr zone=addr:10m;
    limit_conn_zone $server_name zone=perserver:10m;
    
    server {
        # Max 10 connections per IP
        limit_conn addr 10;
        
        # Max 100 connections per virtual host
        limit_conn perserver 100;
        
        location /downloads/ {
            # Stricter for downloads
            limit_conn addr 2;
            limit_rate 500k;  # 500KB/s per connection
        }
    }
}
```

**Bandwidth limiting:**
```nginx
location /videos/ {
    limit_rate 1m;           # 1MB/s
    limit_rate_after 10m;    # After sending 10MB
}
```

---

### 106. Request Filtering & Validation

**Block malicious requests:**
```nginx
# Block SQL injection attempts
if ($args ~* "union.*select|insert.*into|delete.*from") {
    return 403;
}

# Block file injection
if ($query_string ~* "(\.\./|\.\.\\|%2e%2e)") {
    return 403;
}

# Block common exploits
if ($http_user_agent ~* (nmap|nikto|wikto|sf|sqlmap|bsqlbf|w3af|acunetix|havij|appscan)) {
    return 403;
}
```

**Using map for cleaner blocking:**
```nginx
map $request_uri $is_malicious {
    ~*union.*select 1;
    ~*base64_encode 1;
    ~*concat.*\( 1;
    default 0;
}

server {
    if ($is_malicious) {
        return 403;
    }
}
```

**Request method filtering:**
```nginx
# Only allow GET, POST, HEAD
if ($request_method !~ ^(GET|POST|HEAD)$ ) {
    return 405;
}
```

**File extension blocking:**
```nginx
# Block access to sensitive files
location ~ /\.(git|svn|htaccess|htpasswd|env) {
    deny all;
    access_log off;
    log_not_found off;
}

# Block executable uploads
location ~* \.(sh|exe|bat|cmd|com)$ {
    deny all;
}
```

---

### 107. Security Headers (HSTS, CSP, etc.)

**Complete security headers:**
```nginx
# /etc/nginx/conf.d/security-headers.conf

# Prevent clickjacking
add_header X-Frame-Options "SAMEORIGIN" always;

# XSS protection
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;

# HSTS (force HTTPS for 1 year)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Content Security Policy
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.example.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self'; frame-ancestors 'none';" always;

# Referrer policy
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Permissions policy
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;

# Hide Nginx version
server_tokens off;
```

**CSP examples:**

**Strict CSP:**
```nginx
add_header Content-Security-Policy "default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; font-src 'self'; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self';" always;
```

**Relaxed CSP (with CDN):**
```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; img-src 'self' data: https:; font-src 'self' data: https://fonts.gstatic.com;" always;
```

**Test CSP:**
```nginx
# Report-only mode (doesn't block, just reports)
add_header Content-Security-Policy-Report-Only "default-src 'self'; report-uri /csp-report;" always;
```

---

### 108. Access Control (IP Whitelisting/Blacklisting)

**IP whitelisting:**
```nginx
# Allow specific IPs
location /admin/ {
    allow 192.168.1.0/24;
    allow 10.0.0.0/8;
    deny all;
    
    proxy_pass http://backend;
}
```

**IP blacklisting:**
```nginx
# Deny specific IPs
location / {
    deny 1.2.3.4;
    deny 5.6.7.0/24;
    allow all;
}
```

**GeoIP blocking:**
```nginx
# Install GeoIP module
# apt-get install libnginx-mod-http-geoip

http {
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    
    map $geoip_country_code $allowed_country {
        default no;
        US yes;
        CA yes;
        GB yes;
    }
    
    server {
        if ($allowed_country = no) {
            return 403 "Access denied from your country";
        }
    }
}
```

**Dynamic blacklist:**
```nginx
# /etc/nginx/conf.d/blacklist.conf
geo $blacklist {
    default 0;
    1.2.3.4 1;
    5.6.7.8 1;
    include /etc/nginx/blacklist-ips.conf;
}

server {
    if ($blacklist) {
        return 403;
    }
}
```

---

### 109. ModSecurity & WAF Integration

**Install ModSecurity:**
```bash
# Install dependencies
apt-get install libmodsecurity3 libnginx-mod-http-modsecurity

# Download OWASP Core Rule Set
cd /etc/nginx
git clone https://github.com/SpiderLabs/owasp-modsecurity-crs.git
cd owasp-modsecurity-crs
cp crs-setup.conf.example crs-setup.conf
```

**Nginx configuration:**
```nginx
http {
    # Enable ModSecurity
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/main.conf;
    
    server {
        location / {
            modsecurity on;
            proxy_pass http://backend;
        }
        
        # Disable for specific location
        location /public/ {
            modsecurity off;
        }
    }
}
```

**ModSecurity main config:**
```
# /etc/nginx/modsec/main.conf

# Load ModSecurity rules
Include /etc/nginx/modsec/modsecurity.conf
Include /etc/nginx/owasp-modsecurity-crs/crs-setup.conf
Include /etc/nginx/owasp-modsecurity-crs/rules/*.conf

# Custom rules
SecRule ARGS "@rx <script" "id:1001,phase:2,deny,status:403,msg:'XSS Attack'"
```

**Test ModSecurity:**
```bash
# Test XSS
curl "http://localhost/?param=<script>alert(1)</script>"

# Should return 403
```

---

### 110. Bot Protection

**Basic bot blocking:**
```nginx
# Block bad bots
map $http_user_agent $bad_bot {
    default 0;
    ~*malicious 1;
    ~*scrapy 1;
    ~*bot 1;
    ~*crawler 1;
}

server {
    if ($bad_bot) {
        return 403;
    }
}
```

**Advanced bot detection:**
```nginx
# Allow good bots, block bad bots
map $http_user_agent $bot_type {
    default "unknown";
    
    # Good bots
    ~*googlebot "good";
    ~*bingbot "good";
    ~*slurp "good";  # Yahoo
    
    # Bad bots
    ~*scrapy "bad";
    ~*python "bad";
    ~*curl "bad";
    ~*wget "bad";
}

server {
    if ($bot_type = "bad") {
        return 403;
    }
}
```

**Challenge-response for bots:**
```nginx
# Require cookie to access
map $cookie_bot_check $is_bot {
    default 1;
    "verified" 0;
}

server {
    if ($is_bot) {
        return 302 /bot-check?redirect=$request_uri;
    }
    
    location /bot-check {
        # Serve page with JavaScript that sets cookie
        add_header Set-Cookie "bot_check=verified; Path=/; Max-Age=3600";
        return 200 "<script>window.location='$arg_redirect';</script>";
    }
}
```

---

### 111. Lab: Implement Security Best Practices

**Objective:** Secure an Nginx server with all best practices

**Step 1: SSL/TLS hardening**
```nginx
# /etc/nginx/conf.d/ssl.conf
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers on;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets off;
ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;
```

**Step 2: Security headers**
```nginx
# /etc/nginx/conf.d/security-headers.conf
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
server_tokens off;
```

**Step 3: Rate limiting**
```nginx
# /etc/nginx/conf.d/rate-limit.conf
limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=login:10m rate=3r/m;
limit_conn_zone $binary_remote_addr zone=addr:10m;
```

**Step 4: Complete secure server**
```nginx
# /etc/nginx/sites-available/secure-site.conf
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com;
    
    # SSL
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
    include /etc/nginx/conf.d/ssl.conf;
    
    # Security headers
    include /etc/nginx/conf.d/security-headers.conf;
    
    # Rate limiting
    limit_req zone=general burst=20 nodelay;
    limit_conn addr 10;
    
    # Block malicious requests
    if ($request_method !~ ^(GET|POST|HEAD)$ ) {
        return 405;
    }
    
    # Block sensitive files
    location ~ /\.(git|svn|env) {
        deny all;
    }
    
    # Admin area - IP whitelist
    location /admin/ {
        allow 192.168.1.0/24;
        deny all;
        proxy_pass http://backend;
    }
    
    # Login - strict rate limit
    location /login {
        limit_req zone=login burst=5;
        proxy_pass http://backend;
    }
    
    # Main content
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Step 5: Test security**
```bash
# SSL test
curl -I https://example.com

# Rate limit test
for i in {1..20}; do curl https://example.com; done

# Security headers test
curl -I https://example.com | grep -E "X-Frame|X-Content|Strict-Transport"

# Online tools
# https://www.ssllabs.com/ssltest/
# https://securityheaders.com/
```

---

## Section 18: Authentication & Authorization

### 112. Basic Authentication

**Create password file:**
```bash
# Install apache2-utils
apt-get install apache2-utils

# Create user
htpasswd -c /etc/nginx/.htpasswd admin

# Add more users
htpasswd /etc/nginx/.htpasswd user1
```

**Nginx configuration:**
```nginx
location /admin/ {
    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    proxy_pass http://backend;
}
```

**Per-location auth:**
```nginx
server {
    # Public area
    location / {
        proxy_pass http://backend;
    }
    
    # Protected area
    location /admin/ {
        auth_basic "Admin Only";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://backend;
    }
    
    # Combine with IP whitelist
    location /super-admin/ {
        satisfy all;  # Require both
        
        allow 192.168.1.0/24;
        deny all;
        
        auth_basic "Super Admin";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        proxy_pass http://backend;
    }
}
```

---

### 113. JWT Validation

**JWT validation with Lua (requires lua-nginx-module):**
```nginx
location /api/ {
    access_by_lua_block {
        local jwt = require "resty.jwt"
        local secret = "your-secret-key"
        
        local auth_header = ngx.var.http_authorization
        if not auth_header then
            ngx.status = 401
            ngx.say("Missing authorization header")
            ngx.exit(401)
        end
        
        local token = auth_header:match("Bearer%s+(.+)")
        local jwt_obj = jwt:verify(secret, token)
        
        if not jwt_obj.verified then
            ngx.status = 401
            ngx.say("Invalid token")
            ngx.exit(401)
        end
    }
    
    proxy_pass http://backend;
}
```

**JWT validation with auth_request:**
```nginx
# Authentication service
location = /auth/jwt {
    internal;
    proxy_pass http://auth_service/validate;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
    proxy_set_header Authorization $http_authorization;
}

# Protected endpoint
location /api/ {
    auth_request /auth/jwt;
    auth_request_set $user $upstream_http_x_user;
    proxy_set_header X-User $user;
    proxy_pass http://backend;
}
```

---

### 114. OAuth2 Integration

**OAuth2 proxy pattern:**
```nginx
location /oauth2/ {
    proxy_pass http://oauth2_proxy;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}

location = /oauth2/auth {
    internal;
    proxy_pass http://oauth2_proxy;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
}

location / {
    auth_request /oauth2/auth;
    error_page 401 = /oauth2/sign_in;
    
    auth_request_set $user $upstream_http_x_auth_request_user;
    auth_request_set $email $upstream_http_x_auth_request_email;
    
    proxy_set_header X-User $user;
    proxy_set_header X-Email $email;
    proxy_pass http://backend;
}
```

---

### 115. Client Certificate Authentication

**Setup client certificates:**
```bash
# Create CA
openssl genrsa -out ca.key 2048
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt

# Create client certificate
openssl genrsa -out client.key 2048
openssl req -new -key client.key -out client.csr
openssl x509 -req -days 365 -in client.csr -CA ca.crt -CAkey ca.key -set_serial 01 -out client.crt

# Create PKCS12 for browser
openssl pkcs12 -export -out client.p12 -inkey client.key -in client.crt -certfile ca.crt
```

**Nginx configuration:**
```nginx
server {
    listen 443 ssl;
    server_name example.com;
    
    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;
    
    # Client certificate verification
    ssl_client_certificate /etc/ssl/certs/ca.crt;
    ssl_verify_client on;  # or 'optional'
    ssl_verify_depth 2;
    
    location / {
        # Client cert info in headers
        proxy_set_header X-Client-Cert $ssl_client_cert;
        proxy_set_header X-Client-DN $ssl_client_s_dn;
        proxy_set_header X-Client-Verify $ssl_client_verify;
        
        proxy_pass http://backend;
    }
}
```

---

### 116. API Gateway Patterns

**API key validation:**
```nginx
map $http_x_api_key $api_client {
    "key123" "client1";
    "key456" "client2";
    default "unknown";
}

server {
    location /api/ {
        if ($api_client = "unknown") {
            return 401 "Invalid API key";
        }
        
        proxy_set_header X-Client-ID $api_client;
        proxy_pass http://backend;
    }
}
```

**Rate limiting per API key:**
```nginx
limit_req_zone $http_x_api_key zone=api_key:10m rate=100r/s;

location /api/ {
    limit_req zone=api_key burst=50;
    proxy_pass http://backend;
}
```

---

### 117. Request/Response Modification

**Add/modify headers:**
```nginx
location /api/ {
    proxy_pass http://backend;
    
    # Add request headers
    proxy_set_header X-Custom-Header "value";
    proxy_set_header X-Request-ID $request_id;
    
    # Remove request headers
    proxy_set_header X-Sensitive-Data "";
    
    # Add response headers
    add_header X-Served-By $hostname;
    add_header X-Cache-Status $upstream_cache_status;
    
    # Remove response headers
    proxy_hide_header X-Powered-By;
    proxy_hide_header Server;
}
```

**Rewrite response body:**
```nginx
# Requires ngx_http_sub_module
location / {
    proxy_pass http://backend;
    
    # Replace text in response
    sub_filter 'old-domain.com' 'new-domain.com';
    sub_filter_once off;
    sub_filter_types text/html text/css application/javascript;
}
```

---

## 🎯 Key Takeaways - Module 6

✅ **SSL/TLS:** Use TLS 1.2+ with strong cipher suites, enable OCSP stapling  
✅ **Security headers:** HSTS, CSP, X-Frame-Options protect against common attacks  
✅ **Rate limiting:** Prevent abuse with limit_req and limit_conn  
✅ **Authentication:** Basic auth, JWT, OAuth2, client certificates  
✅ **WAF:** ModSecurity with OWASP CRS provides application firewall  
✅ **Bot protection:** Block malicious crawlers while allowing good bots  
✅ **Let's Encrypt:** Free automated certificate management with auto-renewal  

---

**Next:** [Module 7 — High Availability & Scaling](module-07-high-availability.md)

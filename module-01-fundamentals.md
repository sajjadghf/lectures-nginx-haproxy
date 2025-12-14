# Module 1 — Fundamentals

---

## Section 1: Introduction to Load Balancing & Reverse Proxies

### 1. What Is a Reverse Proxy?

A **reverse proxy** sits in front of backend servers and forwards client requests to them.

**Key characteristics:**
- Acts as an **intermediary** between clients and servers
- Clients don't directly communicate with backend servers
- **Centralizes** traffic management, security, and SSL termination
- Can serve **multiple backends** from a single entry point

**Simple Analogy:**
```
Client → Restaurant Host (Reverse Proxy) → Multiple Chefs (Backend Servers)
The host distributes orders to available chefs
```

**Architectural Flow:**
```
[Client] --Request--> [Reverse Proxy] --Request--> [Backend Server 1]
                                      --Request--> [Backend Server 2]
                                      --Request--> [Backend Server 3]
```

---

### 2. Load Balancing Fundamentals

**Load balancing** distributes incoming traffic across multiple servers to:
- **Prevent overload** on any single server
- **Improve availability** (failover to healthy servers)
- **Increase capacity** (horizontal scaling)
- **Optimize resource utilization**

**Core Benefits:**
- ✅ **High availability:** No single point of failure
- ✅ **Scalability:** Add/remove servers dynamically
- ✅ **Performance:** Distribute load evenly
- ✅ **Health monitoring:** Route traffic only to healthy servers

---

### 3. Why DevOps Engineers Need Nginx & HAProxy Knowledge

- **Deploy & maintain** critical infrastructure components
- **Troubleshoot** production issues (connection failures, slow responses)
- **Implement** blue-green deployments, canary releases
- **Secure** applications with SSL/TLS termination
- **Optimize** performance for high-traffic applications
- **Automate** configuration management and deployments
- **Monitor** and observe application health

**Real-world scenario:**
```
Traffic spike → Load balancer detects → Auto-scales backends → 
Distributes load → Maintains performance
```

---

### 4. Common Use Cases

**1. Web Application Load Balancing**
```
Users → Nginx → [App Server 1, App Server 2, App Server 3]
```

**2. API Gateway**
```
Mobile Apps → HAProxy → [Auth Service, User Service, Payment Service]
```

**3. SSL Termination**
```
HTTPS Client → Nginx (SSL decryption) → HTTP Backend
```

**4. Microservices Routing**
```
/api/users    → User Service
/api/orders   → Order Service
/api/payment  → Payment Service
```

**5. Static Content Serving + Caching**
```
Request → Nginx Cache → Backend (if cache miss)
```

**6. WebSocket Proxying**
```
WebSocket Client → HAProxy → WebSocket Server
```

---

### 5. Layer 4 vs Layer 7 Load Balancing

| **Layer 4 (Transport)** | **Layer 7 (Application)** |
|------------------------|--------------------------|
| **TCP/UDP level** | **HTTP/HTTPS level** |
| Routes based on IP & Port | Routes based on URL, headers, cookies |
| **Faster** (less processing) | **Smarter** (content-aware) |
| Cannot inspect HTTP content | Can modify headers, rewrite URLs |
| **Use case:** Database load balancing | **Use case:** API routing, microservices |

**Layer 4 Example (HAProxy):**
```haproxy
frontend tcp_frontend
    bind *:3306
    mode tcp
    default_backend mysql_servers
```

**Layer 7 Example (Nginx):**
```nginx
location /api/users {
    proxy_pass http://user_service;
}

location /api/orders {
    proxy_pass http://order_service;
}
```

---

### 6. Forward Proxy vs Reverse Proxy

**Forward Proxy:**
- Client uses proxy to **access external resources**
- Proxy acts **on behalf of clients**
- Use case: Corporate networks, content filtering

```
[Internal Client] → [Forward Proxy] → [External Internet]
```

**Reverse Proxy:**
- Proxy sits **in front of servers**
- Acts **on behalf of servers**
- Use case: Load balancing, SSL termination, caching

```
[External Client] → [Reverse Proxy] → [Backend Servers]
```

---

## Section 2: Nginx Basics

### 7. Nginx Architecture Overview

**Nginx = Engine X** (pronounced "engine-ex")

**Key characteristics:**
- **Event-driven** asynchronous architecture
- **Non-blocking** I/O model
- **Single-threaded** worker processes (handles thousands of connections per worker)
- **Low memory footprint**
- **High performance** under heavy load

**Why Nginx is fast:**
- Doesn't create a thread per connection (unlike Apache)
- Uses **epoll/kqueue** for efficient event handling
- Handles **10,000+ concurrent connections** with minimal resources

---

### 8. Master & Worker Process Model

**Nginx Process Architecture:**
```
Master Process (root)
├── Worker Process 1 (handles connections)
├── Worker Process 2 (handles connections)
├── Worker Process 3 (handles connections)
└── Cache Manager/Loader (optional)
```

**Master Process:**
- Reads & validates configuration
- Manages worker processes
- Handles signals (reload, restart)
- **Runs as root** (binds to privileged ports <1024)

**Worker Processes:**
- Handle actual client connections
- Process requests
- **Non-blocking** event loop
- **Runs as unprivileged user** (nginx/www-data)

**Check processes:**
```bash
ps aux | grep nginx
```

**Output:**
```
root       1234  nginx: master process
nginx      1235  nginx: worker process
nginx      1236  nginx: worker process
```

---

### 9. Event-Driven Architecture

**Traditional (Apache MPM prefork):**
```
One thread per connection
1000 connections = 1000 threads = High memory usage
```

**Nginx Event-Driven:**
```
One worker handles thousands of connections
Uses epoll (Linux) / kqueue (BSD) for event notifications
Worker sleeps until event occurs (new connection, data ready, etc.)
```

**Event Loop:**
```
1. Wait for events (epoll_wait)
2. Event occurs (new connection, data received)
3. Process event (non-blocking)
4. Return to step 1
```

**Benefits:**
- ✅ Low memory usage
- ✅ High concurrency
- ✅ Efficient CPU utilization
- ✅ Fast response times

---

### 10. Nginx vs Apache

| **Nginx** | **Apache** |
|----------|-----------|
| Event-driven | Thread/process-based |
| Non-blocking I/O | Blocking I/O (MPM prefork) |
| Low memory | Higher memory |
| Static files: **Excellent** | Static files: Good |
| Configuration: Simple | Configuration: Complex (.htaccess) |
| Dynamic content: via proxy | Dynamic content: native modules |
| **Best for:** High traffic, reverse proxy | **Best for:** Shared hosting, .htaccess |

**When to choose Nginx:**
- High-traffic websites
- Reverse proxy / load balancer
- Static content serving
- API gateway

**When to choose Apache:**
- Need .htaccess support
- Extensive module ecosystem
- Legacy applications

---

### 11. Installation Methods

**Method 1: Package Manager (Ubuntu/Debian)**
```bash
sudo apt update
sudo apt install nginx -y

# Start & enable
sudo systemctl start nginx
sudo systemctl enable nginx
```

**Method 2: Official Nginx Repository (Latest version)**
```bash
# Add Nginx official repo
sudo add-apt-repository ppa:nginx/stable
sudo apt update
sudo apt install nginx -y
```

**Method 3: Compile from Source (Custom modules)**
```bash
wget http://nginx.org/download/nginx-1.25.3.tar.gz
tar -xzf nginx-1.25.3.tar.gz
cd nginx-1.25.3

./configure --prefix=/etc/nginx \
            --with-http_ssl_module \
            --with-http_v2_module \
            --with-http_realip_module

make
sudo make install
```

**Method 4: Docker**
```bash
docker run -d -p 80:80 nginx:latest
```

**Verify installation:**
```bash
nginx -v
# Output: nginx version: nginx/1.25.3
```

---

### 12. Basic Configuration Structure

**Main configuration file:** `/etc/nginx/nginx.conf`

**Basic structure:**
```nginx
# Main context (global settings)
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;

# Events context (connection processing)
events {
    worker_connections 1024;
}

# HTTP context (web server settings)
http {
    include /etc/nginx/mime.types;
    
    # Server context (virtual host)
    server {
        listen 80;
        server_name example.com;
        
        # Location context (request routing)
        location / {
            root /var/www/html;
            index index.html;
        }
    }
}
```

**Configuration hierarchy:**
```
Main Context
└── Events Context
└── HTTP Context
    └── Server Context
        └── Location Context
```

**Test configuration:**
```bash
nginx -t
# Output: nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**Reload configuration:**
```bash
nginx -s reload
# OR
systemctl reload nginx
```

---

## Section 3: HAProxy Basics

### 13. HAProxy Architecture Overview

**HAProxy = High Availability Proxy**

**Key characteristics:**
- **Layer 4 & Layer 7** load balancing
- **Event-driven** architecture (similar to Nginx)
- **TCP & HTTP** protocol support
- **Advanced health checks**
- **Connection pooling** & persistence
- **Low latency** & high throughput

**Why HAProxy:**
- ✅ **Fastest** TCP/HTTP load balancer
- ✅ **Advanced** load balancing algorithms
- ✅ **Powerful** ACLs (Access Control Lists)
- ✅ **Built-in** stats & monitoring
- ✅ **Zero-downtime** reloads

---

### 14. HAProxy vs Nginx

| **HAProxy** | **Nginx** |
|------------|----------|
| **Focus:** Load balancing | **Focus:** Web server + proxy |
| Layer 4 + Layer 7 | Primarily Layer 7 |
| **Advanced** health checks | Basic health checks |
| TCP/HTTP/WebSocket | HTTP/WebSocket |
| No caching (native) | Built-in caching |
| **Best for:** Pure load balancing | **Best for:** Web serving + proxy |

**Rule of thumb:**
- Use **HAProxy** for pure load balancing (TCP/HTTP)
- Use **Nginx** for web serving + reverse proxy + caching

**Can you use both?**
```
Internet → Nginx (SSL, caching) → HAProxy (load balancing) → Backend
```

---

### 15. When to Use HAProxy

**✅ Use HAProxy when:**
- Need **TCP load balancing** (databases, message queues)
- Require **advanced health checks** (custom scripts)
- Need **sticky sessions** with persistence
- Want **built-in statistics** dashboard
- Layer 4 performance is critical

**Examples:**
- **Database load balancing:** PostgreSQL, MySQL, Redis
- **Message queue load balancing:** RabbitMQ, Kafka
- **WebSocket servers:** Real-time applications
- **API gateway:** High-performance HTTP load balancing

**❌ Don't use HAProxy when:**
- Need static file serving (use Nginx)
- Need built-in caching (use Nginx)
- Need to modify response content extensively

---

### 16. Installation Methods

**Method 1: Package Manager (Ubuntu/Debian)**
```bash
sudo apt update
sudo apt install haproxy -y

# Start & enable
sudo systemctl start haproxy
sudo systemctl enable haproxy
```

**Method 2: Latest Version from PPA**
```bash
sudo add-apt-repository ppa:vbernat/haproxy-2.8
sudo apt update
sudo apt install haproxy -y
```

**Method 3: Compile from Source**
```bash
wget https://www.haproxy.org/download/2.8/src/haproxy-2.8.3.tar.gz
tar -xzf haproxy-2.8.3.tar.gz
cd haproxy-2.8.3

make TARGET=linux-glibc \
     USE_OPENSSL=1 \
     USE_ZLIB=1 \
     USE_PCRE=1

sudo make install
```

**Method 4: Docker**
```bash
docker run -d -p 80:80 haproxy:latest
```

**Verify installation:**
```bash
haproxy -v
# Output: HAProxy version 2.8.3
```

---

### 17. Basic Configuration Structure

**Main configuration file:** `/etc/haproxy/haproxy.cfg`

**Basic structure:**
```haproxy
# Global settings
global
    log /dev/log local0
    maxconn 4096
    user haproxy
    group haproxy
    daemon

# Default settings
defaults
    log     global
    mode    http
    option  httplog
    timeout connect 5000ms
    timeout client  50000ms
    timeout server  50000ms

# Frontend (entry point)
frontend http_front
    bind *:80
    default_backend http_back

# Backend (servers)
backend http_back
    balance roundrobin
    server server1 192.168.1.10:80 check
    server server2 192.168.1.11:80 check
```

**Configuration sections:**
```
global     → Process-wide settings
defaults   → Default settings for frontends/backends
frontend   → Entry points (where clients connect)
backend    → Server pools (where requests are forwarded)
listen     → Combined frontend + backend
```

**Test configuration:**
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
# Output: Configuration file is valid
```

**Reload configuration:**
```bash
systemctl reload haproxy
```

---

### 18. HAProxy Process Model

**HAProxy Process Architecture:**
```
Master Process
├── Worker Process 1 (handles connections)
├── Worker Process 2 (handles connections - optional, with nbproc)
└── Stats Socket (optional)
```

**Single-process vs Multi-process:**

**Single-process (default, recommended):**
```haproxy
global
    nbthread 4  # Use threads instead of processes
```

**Multi-process (legacy):**
```haproxy
global
    nbproc 4    # 4 processes (deprecated in HAProxy 2.5+)
```

**Modern approach: Use threads, not processes**

**Check processes:**
```bash
ps aux | grep haproxy
```

---

### 19. Quick Comparison Table

| **Feature** | **Nginx** | **HAProxy** |
|------------|----------|------------|
| **Primary use** | Web server + reverse proxy | Load balancer |
| **Layer 4** | Limited | ✅ Excellent |
| **Layer 7** | ✅ Excellent | ✅ Excellent |
| **Static files** | ✅ Excellent | ❌ No |
| **Caching** | ✅ Built-in | ❌ No (use external) |
| **Health checks** | Basic | ✅ Advanced |
| **SSL termination** | ✅ Excellent | ✅ Excellent |
| **Stats UI** | ❌ No (use modules) | ✅ Built-in |
| **Configuration** | Declarative | Declarative |
| **Performance** | ✅ Excellent | ✅ Excellent |

---

### 20. First Configuration Example - Simple Load Balancer

**Nginx:**
```nginx
http {
    upstream backend {
        server 192.168.1.10:8080;
        server 192.168.1.11:8080;
    }
    
    server {
        listen 80;
        
        location / {
            proxy_pass http://backend;
        }
    }
}
```

**HAProxy:**
```haproxy
frontend http_front
    bind *:80
    default_backend http_back

backend http_back
    balance roundrobin
    server srv1 192.168.1.10:8080 check
    server srv2 192.168.1.11:8080 check
```

**Test the configuration:**
```bash
# Nginx
nginx -t && nginx -s reload

# HAProxy
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl reload haproxy
```

**Verify it's working:**
```bash
curl http://localhost
# Should return response from backend servers
```

---

## 🎯 Key Takeaways - Module 1

✅ **Reverse proxies** sit between clients and servers, providing load balancing, security, and caching  
✅ **Layer 4** operates at TCP/UDP level, **Layer 7** at HTTP level  
✅ **Nginx** excels at web serving, caching, and reverse proxying  
✅ **HAProxy** excels at pure load balancing with advanced health checks  
✅ Both use **event-driven** architectures for high performance  
✅ Configuration structure: **context-based** (Nginx) and **section-based** (HAProxy)  
✅ Master/worker process model provides **high availability** and **hot reloads**  

---

## 📝 Practice Exercise

**Task:** Set up a basic load balancer with 2 backend servers

1. **Install** Nginx or HAProxy
2. **Create** 2 simple backend servers (can use Docker)
   ```bash
   docker run -d -p 8081:80 --name backend1 nginx
   docker run -d -p 8082:80 --name backend2 nginx
   ```
3. **Configure** load balancer to distribute traffic
4. **Test** with curl: `curl http://localhost`
5. **Verify** requests are distributed across both backends

---

**Next:** [Module 2 — Nginx Deep Dive](module-02-nginx-deep-dive.md)

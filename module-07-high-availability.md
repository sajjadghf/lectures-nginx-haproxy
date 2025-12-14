# Module 7 — High Availability & Scaling

---

## Section 19: High Availability Patterns

### 118. Active-Active vs Active-Passive

**Active-Passive (Hot Standby):**
```
┌─────────┐
│ Client  │
└────┬────┘
     │
     ▼
┌─────────┐  VRRP   ┌─────────┐
│ Primary │◄────────┤ Backup  │
│  MASTER │         │  BACKUP │
└────┬────┘         └─────────┘
     │
     ▼
┌─────────┐
│ Backend │
└─────────┘

Pros:
- Simple failover
- No split-brain
- Clear state ownership

Cons:
- Wasted capacity (backup idle)
- Failover delay
```

**Active-Active (Both serving):**
```
┌─────────┐
│ Client  │
└────┬────┘
     │
┌────▼────┬────────┐
│         │        │
▼         ▼        ▼
┌────┐  ┌────┐  ┌────┐
│ LB1 │  │ LB2 │  │ LB3 │
└──┬─┘  └──┬─┘  └──┬─┘
   │       │       │
   └───────┴───────┘
          │
          ▼
    ┌─────────┐
    │ Backend │
    └─────────┘

Pros:
- Full capacity utilization
- Better performance
- No failover needed

Cons:
- Complex state sync
- Risk of split-brain
- Session persistence needed
```

---

### 119. Keepalived Setup (VRRP)

**Install Keepalived:**
```bash
apt-get update
apt-get install keepalived
```

**Master configuration:**
```bash
# /etc/keepalived/keepalived.conf (Master)

global_defs {
    router_id LB1
    enable_script_security
}

vrrp_script check_nginx {
    script "/usr/local/bin/check_nginx.sh"
    interval 2
    weight -20
    fall 2
    rise 2
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 101
    advert_int 1
    
    authentication {
        auth_type PASS
        auth_pass secret123
    }
    
    virtual_ipaddress {
        192.168.1.100/24
    }
    
    track_script {
        check_nginx
    }
    
    notify_master /usr/local/bin/notify_master.sh
    notify_backup /usr/local/bin/notify_backup.sh
    notify_fault /usr/local/bin/notify_fault.sh
}
```

**Backup configuration:**
```bash
# /etc/keepalived/keepalived.conf (Backup)

global_defs {
    router_id LB2
}

vrrp_script check_nginx {
    script "/usr/local/bin/check_nginx.sh"
    interval 2
    weight -20
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100  # Lower than master
    advert_int 1
    
    authentication {
        auth_type PASS
        auth_pass secret123
    }
    
    virtual_ipaddress {
        192.168.1.100/24
    }
    
    track_script {
        check_nginx
    }
}
```

**Health check script:**
```bash
#!/bin/bash
# /usr/local/bin/check_nginx.sh

if systemctl is-active --quiet nginx; then
    # Nginx is running, check if responding
    if curl -sf http://localhost/health > /dev/null; then
        exit 0
    fi
fi

exit 1
```

**Notification scripts:**
```bash
#!/bin/bash
# /usr/local/bin/notify_master.sh
echo "$(date) - Became MASTER" >> /var/log/keepalived-state.log
# Send alert, update monitoring, etc.

#!/bin/bash
# /usr/local/bin/notify_backup.sh
echo "$(date) - Became BACKUP" >> /var/log/keepalived-state.log

#!/bin/bash
# /usr/local/bin/notify_fault.sh
echo "$(date) - FAULT detected" >> /var/log/keepalived-state.log
# Send critical alert
```

**Start Keepalived:**
```bash
systemctl enable keepalived
systemctl start keepalived

# Check status
systemctl status keepalived
ip addr show eth0  # Should see VIP on master
```

---

### 120. Nginx + Keepalived HA Setup

**Nginx configuration (same on both nodes):**
```nginx
# /etc/nginx/nginx.conf

user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 10240;
    use epoll;
}

http {
    upstream backend {
        least_conn;
        server 10.0.0.10:8080 max_fails=3 fail_timeout=30s;
        server 10.0.0.11:8080 max_fails=3 fail_timeout=30s;
        server 10.0.0.12:8080 max_fails=3 fail_timeout=30s;
        
        keepalive 32;
    }
    
    server {
        listen 80;
        listen 443 ssl http2;
        
        # Health check endpoint
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
        
        location / {
            proxy_pass http://backend;
            proxy_next_upstream error timeout http_502 http_503 http_504;
            proxy_next_upstream_tries 3;
            
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

**Test failover:**
```bash
# On master, check VIP
ip addr show eth0 | grep 192.168.1.100

# Stop Nginx on master
systemctl stop nginx

# Wait 2-3 seconds, check backup
# Backup should now have VIP

# Restart Nginx on master
systemctl start nginx

# Master should reclaim VIP
```

---

### 121. HAProxy Peer Sync

**HAProxy stick-table synchronization:**
```cfg
# Node 1 (192.168.1.10)
global
    daemon
    maxconn 10000

peers mypeers
    peer node1 192.168.1.10:1024
    peer node2 192.168.1.11:1024

frontend http_in
    bind *:80
    default_backend servers
    
    # Stick table with peer sync
    stick-table type ip size 100k expire 30m peers mypeers
    stick on src

backend servers
    balance roundrobin
    
    # Sync stick table decisions
    stick-table type ip size 100k expire 30m peers mypeers
    stick on src
    
    server web1 10.0.0.10:8080 check
    server web2 10.0.0.11:8080 check
    server web3 10.0.0.12:8080 check
```

**Node 2 configuration (identical except peer order):**
```cfg
# Node 2 (192.168.1.11)
peers mypeers
    peer node1 192.168.1.10:1024
    peer node2 192.168.1.11:1024

# Rest is identical
```

**Verify peer sync:**
```bash
# On each node
echo "show peers" | socat stdio /var/run/haproxy.sock

# Should show:
# node1: active
# node2: active
```

---

### 122. DNS-Based Load Balancing

**Round-robin DNS:**
```
; Zone file
example.com.    IN    A    192.168.1.10
example.com.    IN    A    192.168.1.11
example.com.    IN    A    192.168.1.12

; TTL is important for failover speed
$TTL 60
```

**GeoDNS (location-based routing):**
```
; US traffic
us.example.com.    IN    A    192.168.1.10

; EU traffic
eu.example.com.    IN    A    192.168.2.10

; CNAME for main domain
example.com.    IN    CNAME    us.example.com.
```

**Health-checked DNS (using external service):**
```
AWS Route 53 health checks:
- Monitor each endpoint
- Remove failed endpoints from DNS
- Re-add when healthy

Cloudflare Load Balancing:
- Active health checks
- Geo steering
- Failover pools
```

---

### 123. Kubernetes Ingress Controllers

**Nginx Ingress Controller:**
```bash
# Install Nginx Ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

# Verify
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

**Ingress resource:**
```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - example.com
    secretName: tls-secret
  rules:
  - host: example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

**Advanced Ingress features:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: advanced-ingress
  annotations:
    # Load balancing
    nginx.ingress.kubernetes.io/load-balance: "ewma"
    
    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "100"
    nginx.ingress.kubernetes.io/limit-connections: "10"
    
    # Timeouts
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "3"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "30"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "30"
    
    # Custom headers
    nginx.ingress.kubernetes.io/configuration-snippet: |
      more_set_headers "X-Custom: value";
    
    # Canary deployment
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"
    
    # Authentication
    nginx.ingress.kubernetes.io/auth-url: "https://auth.example.com/oauth2/auth"
    nginx.ingress.kubernetes.io/auth-signin: "https://auth.example.com/oauth2/start"
spec:
  rules:
  - host: example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

---

### 124. Failover Strategies

**Health check based failover:**
```nginx
upstream backend {
    server 10.0.0.10:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.11:8080 max_fails=3 fail_timeout=30s backup;
    
    # Primary server
    # If 3 failures within 30s, use backup
}
```

**Geographic failover:**
```
Primary DC: us-east-1
Failover DC: us-west-2

DNS TTL: 60 seconds

Failover trigger:
1. Health check fails in primary DC
2. Update DNS to point to failover DC
3. Wait for TTL expiration
4. Traffic flows to failover DC

Failback:
1. Primary DC healthy
2. Gradually shift traffic back (50/50 → 100/0)
```

**Application-level failover:**
```nginx
# Circuit breaker pattern
upstream primary {
    server primary.example.com:80;
}

upstream fallback {
    server fallback.example.com:80;
}

server {
    location / {
        error_page 502 503 504 = @fallback;
        proxy_pass http://primary;
    }
    
    location @fallback {
        proxy_pass http://fallback;
    }
}
```

---

## Section 20: Scaling Strategies

### 125. Horizontal vs Vertical Scaling

**Vertical scaling (scale up):**
```
Before:
┌─────────────┐
│   4 CPU     │
│   8GB RAM   │
└─────────────┘

After:
┌─────────────┐
│   16 CPU    │
│   64GB RAM  │
└─────────────┘

Pros:
- Simple (no code changes)
- Lower latency (single machine)

Cons:
- Expensive
- Single point of failure
- Limited ceiling
```

**Horizontal scaling (scale out):**
```
Before:
┌─────────┐
│ Server  │
└─────────┘

After:
┌────┐  ┌────┐  ┌────┐  ┌────┐
│ S1 │  │ S2 │  │ S3 │  │ S4 │
└────┘  └────┘  └────┘  └────┘

Pros:
- Better fault tolerance
- Linear scaling
- Cost effective

Cons:
- Complex (state management)
- Network overhead
```

**Nginx worker scaling:**
```nginx
# Vertical: More workers
worker_processes 16;  # Match CPU cores

# Horizontal: More Nginx instances
# Run multiple Nginx nodes behind LB
```

---

### 126. Auto-Scaling Configuration

**AWS Auto Scaling Group:**
```json
{
  "AutoScalingGroupName": "nginx-asg",
  "MinSize": 2,
  "MaxSize": 10,
  "DesiredCapacity": 3,
  "HealthCheckType": "ELB",
  "HealthCheckGracePeriod": 300,
  "LaunchTemplate": {
    "LaunchTemplateId": "lt-xxx",
    "Version": "$Latest"
  },
  "TargetGroupARNs": ["arn:aws:elasticloadbalancing:..."],
  "VPCZoneIdentifier": "subnet-xxx,subnet-yyy"
}
```

**Scaling policies:**
```json
{
  "PolicyName": "scale-up-policy",
  "ScalingAdjustment": 2,
  "AdjustmentType": "ChangeInCapacity",
  "Cooldown": 300,
  "MetricAggregationType": "Average"
}

// Trigger
{
  "AlarmName": "high-cpu-alarm",
  "MetricName": "CPUUtilization",
  "Threshold": 70,
  "ComparisonOperator": "GreaterThanThreshold",
  "EvaluationPeriods": 2,
  "Period": 60
}
```

**Kubernetes HPA:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 30
```

---

### 127. Session Persistence in Scaled Environments

**Sticky sessions (IP hash):**
```nginx
upstream backend {
    ip_hash;  # Same IP → same server
    server 10.0.0.10:8080;
    server 10.0.0.11:8080;
    server 10.0.0.12:8080;
}
```

**Cookie-based persistence:**
```nginx
upstream backend {
    server 10.0.0.10:8080;
    server 10.0.0.11:8080;
    server 10.0.0.12:8080;
    
    # Commercial Nginx Plus
    sticky cookie srv_id expires=1h domain=.example.com path=/;
}

# Open source alternative with hash
map $cookie_route $backend_server {
    "~*server1" server1;
    "~*server2" server2;
    default server1;
}
```

**HAProxy sticky sessions:**
```cfg
backend servers
    balance roundrobin
    
    # Cookie-based
    cookie SERVERID insert indirect nocache
    server web1 10.0.0.10:8080 check cookie web1
    server web2 10.0.0.11:8080 check cookie web2
    server web3 10.0.0.12:8080 check cookie web3
```

**External session store (recommended):**
```
┌────────┐
│ Client │
└───┬────┘
    │
    ▼
┌─────────┐     ┌──────────┐
│  Nginx  │────►│  Redis   │
│   LB    │     │ Sessions │
└────┬────┘     └──────────┘
     │
   ┌─┴──┬──────┬──────┐
   ▼    ▼      ▼      ▼
┌────┐ ┌────┐ ┌────┐ ┌────┐
│App │ │App │ │App │ │App │
│  1 │ │  2 │ │  3 │ │  4 │
└────┘ └────┘ └────┘ └────┘

No sticky sessions needed!
All servers access same session store
```

---

### 128. Global Server Load Balancing (GSLB)

**Multi-region architecture:**
```
User → DNS (GSLB) → Closest region

Regions:
├── US-EAST
│   ├── LB1
│   └── LB2
├── US-WEST
│   ├── LB1
│   └── LB2
└── EU-WEST
    ├── LB1
    └── LB2
```

**DNS-based GSLB:**
```
; GeoDNS configuration

; US users
$ORIGIN example.com.
@    IN    A    us-east.example.com.  (for US IPs)
@    IN    A    us-west.example.com.  (for US IPs)

; EU users
@    IN    A    eu-west.example.com.  (for EU IPs)

; Subdomains
us-east    IN    A    192.168.1.10
us-east    IN    A    192.168.1.11

us-west    IN    A    192.168.2.10
us-west    IN    A    192.168.2.11

eu-west    IN    A    192.168.3.10
eu-west    IN    A    192.168.3.11
```

**Anycast routing:**
```
Same IP announced from multiple locations:

192.168.1.100:
├── US-EAST datacenter
├── US-WEST datacenter
└── EU-WEST datacenter

BGP routes traffic to nearest location
```

---

### 129. Service Mesh Integration

**Istio with Nginx:**
```yaml
# Deploy Nginx as Istio sidecar
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  ports:
  - port: 80
    name: http
  selector:
    app: nginx

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
      annotations:
        sidecar.istio.io/inject: "true"
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

**Istio VirtualService:**
```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: nginx-vs
spec:
  hosts:
  - nginx-service
  http:
  - match:
    - headers:
        canary:
          exact: "true"
    route:
    - destination:
        host: nginx-service
        subset: v2
      weight: 100
  - route:
    - destination:
        host: nginx-service
        subset: v1
      weight: 90
    - destination:
        host: nginx-service
        subset: v2
      weight: 10
```

---

### 130. Lab: Build HA Nginx Cluster

**Objective:** Create highly available Nginx cluster with Keepalived

**Architecture:**
```
         VIP: 192.168.1.100
               │
       ┌───────┴────────┐
       ▼                ▼
┌─────────────┐  ┌─────────────┐
│   LB1       │  │   LB2       │
│ 192.168.1.10│  │ 192.168.1.11│
│  (MASTER)   │  │  (BACKUP)   │
└──────┬──────┘  └──────┬──────┘
       │                │
       └────────┬───────┘
                ▼
        ┌───────────────┐
        │   Backend     │
        │ 10.0.0.10-12  │
        └───────────────┘
```

**Step 1: Install packages (both nodes)**
```bash
apt-get update
apt-get install nginx keepalived curl

# Set hostname
hostnamectl set-hostname lb1  # or lb2
```

**Step 2: Configure Nginx (both nodes)**
```nginx
# /etc/nginx/nginx.conf
user nginx;
worker_processes auto;

events {
    worker_connections 10240;
}

http {
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer"';
    
    access_log /var/log/nginx/access.log main;
    
    upstream backend {
        least_conn;
        server 10.0.0.10:8080 max_fails=3 fail_timeout=30s;
        server 10.0.0.11:8080 max_fails=3 fail_timeout=30s;
        server 10.0.0.12:8080 max_fails=3 fail_timeout=30s;
    }
    
    server {
        listen 80;
        
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
        
        location / {
            proxy_pass http://backend;
            proxy_next_upstream error timeout http_502 http_503;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-LB-Node $hostname;
        }
    }
}
```

**Step 3: Health check script (both nodes)**
```bash
cat > /usr/local/bin/check_nginx.sh << 'EOF'
#!/bin/bash
if systemctl is-active --quiet nginx; then
    if curl -sf http://localhost/health > /dev/null 2>&1; then
        exit 0
    fi
fi
exit 1
EOF

chmod +x /usr/local/bin/check_nginx.sh
```

**Step 4: Keepalived config (LB1 - Master)**
```bash
# /etc/keepalived/keepalived.conf
global_defs {
    router_id LB1
    enable_script_security
}

vrrp_script check_nginx {
    script "/usr/local/bin/check_nginx.sh"
    interval 2
    weight -20
    fall 2
    rise 2
}

vrrp_instance VI_1 {
    state MASTER
    interface eth0  # Adjust to your interface
    virtual_router_id 51
    priority 101
    advert_int 1
    
    authentication {
        auth_type PASS
        auth_pass ChangeMe123
    }
    
    virtual_ipaddress {
        192.168.1.100/24
    }
    
    track_script {
        check_nginx
    }
}
```

**Step 5: Keepalived config (LB2 - Backup)**
```bash
# /etc/keepalived/keepalived.conf
global_defs {
    router_id LB2
    enable_script_security
}

vrrp_script check_nginx {
    script "/usr/local/bin/check_nginx.sh"
    interval 2
    weight -20
    fall 2
    rise 2
}

vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100  # Lower than master
    advert_int 1
    
    authentication {
        auth_type PASS
        auth_pass ChangeMe123
    }
    
    virtual_ipaddress {
        192.168.1.100/24
    }
    
    track_script {
        check_nginx
    }
}
```

**Step 6: Start services (both nodes)**
```bash
systemctl enable nginx keepalived
systemctl start nginx keepalived

# Check status
systemctl status nginx
systemctl status keepalived
```

**Step 7: Verify (from LB1)**
```bash
# Check VIP assignment
ip addr show eth0 | grep 192.168.1.100

# Should show VIP on master
```

**Step 8: Test failover**
```bash
# From client machine
while true; do curl -s http://192.168.1.100 | grep LB-Node; sleep 1; done

# On LB1, stop Nginx
systemctl stop nginx

# Watch traffic shift to LB2
# VIP should move to LB2

# Restart Nginx on LB1
systemctl start nginx

# VIP should return to LB1 (higher priority)
```

**Step 9: Monitor**
```bash
# Check Keepalived logs
journalctl -u keepalived -f

# Check which node has VIP
ip addr show eth0 | grep 192.168.1.100

# Test from client
curl http://192.168.1.100 -H "X-Debug: true"
```

---

## 🎯 Key Takeaways - Module 7

✅ **Keepalived:** VRRP-based failover with health checks and VIP management  
✅ **Active-Active vs Active-Passive:** Choose based on traffic needs and complexity  
✅ **Peer sync:** HAProxy stick-tables sync across nodes for session consistency  
✅ **K8s Ingress:** Nginx Ingress Controller provides cloud-native load balancing  
✅ **Auto-scaling:** HPA scales based on CPU/memory metrics automatically  
✅ **Session persistence:** Use external stores (Redis) instead of sticky sessions  
✅ **GSLB:** Multi-region routing with GeoDNS or Anycast for global traffic  

---

**Next:** [Module 8 — Observability & Troubleshooting](module-08-observability-troubleshooting.md)

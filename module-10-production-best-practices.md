# Module 10 — Production Best Practices

---

## Section 26: Infrastructure as Code

### 163. Configuration Management with Ansible

**Ansible playbook for Nginx:**
```yaml
# nginx-setup.yml
---
- name: Deploy Nginx Load Balancer
  hosts: loadbalancers
  become: yes
  
  vars:
    nginx_version: "1.24.0"
    nginx_user: "nginx"
    worker_processes: "auto"
    worker_connections: 10240
    ssl_cert_path: "/etc/ssl/certs"
    backend_servers:
      - { host: "10.0.0.10", port: 8080, weight: 1 }
      - { host: "10.0.0.11", port: 8080, weight: 1 }
      - { host: "10.0.0.12", port: 8080, weight: 1 }
  
  tasks:
    - name: Install Nginx repository
      apt_repository:
        repo: "ppa:nginx/stable"
        state: present
      when: ansible_os_family == "Debian"
    
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
    
    - name: Create Nginx directories
      file:
        path: "{{ item }}"
        state: directory
        owner: "{{ nginx_user }}"
        group: "{{ nginx_user }}"
        mode: '0755'
      loop:
        - /etc/nginx/sites-available
        - /etc/nginx/sites-enabled
        - /var/log/nginx
        - /var/cache/nginx
    
    - name: Deploy main Nginx config
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
      notify: reload nginx
    
    - name: Deploy site config
      template:
        src: templates/site.conf.j2
        dest: /etc/nginx/sites-available/default
        owner: root
        group: root
        mode: '0644'
      notify: reload nginx
    
    - name: Enable site
      file:
        src: /etc/nginx/sites-available/default
        dest: /etc/nginx/sites-enabled/default
        state: link
      notify: reload nginx
    
    - name: Copy SSL certificates
      copy:
        src: "{{ item.src }}"
        dest: "{{ ssl_cert_path }}/{{ item.dest }}"
        mode: '0644'
      loop:
        - { src: "files/ssl/cert.pem", dest: "nginx.crt" }
        - { src: "files/ssl/key.pem", dest: "nginx.key" }
      notify: reload nginx
    
    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes
  
  handlers:
    - name: reload nginx
      service:
        name: nginx
        state: reloaded
```

**Jinja2 template:**
```jinja2
# templates/nginx.conf.j2
user {{ nginx_user }};
worker_processes {{ worker_processes }};
pid /var/run/nginx.pid;

events {
    worker_connections {{ worker_connections }};
    use epoll;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';
    
    access_log /var/log/nginx/access.log main;
    error_log /var/log/nginx/error.log warn;
    
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    
    upstream backend {
        least_conn;
        {% for server in backend_servers %}
        server {{ server.host }}:{{ server.port }} weight={{ server.weight }};
        {% endfor %}
        keepalive 32;
    }
    
    include /etc/nginx/sites-enabled/*;
}
```

**Run playbook:**
```bash
ansible-playbook -i inventory.ini nginx-setup.yml

# With specific hosts
ansible-playbook -i inventory.ini nginx-setup.yml --limit prod-lb-01

# Dry run
ansible-playbook -i inventory.ini nginx-setup.yml --check
```

---

### 164. Terraform for Cloud Infrastructure

**AWS infrastructure with ALB:**
```hcl
# main.tf
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = "nginx-vpc"
  }
}

# Subnets
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  
  tags = {
    Name = "public-subnet-${count.index + 1}"
  }
}

# Security Group for ALB
resource "aws_security_group" "alb" {
  name        = "nginx-alb-sg"
  description = "Security group for Application Load Balancer"
  vpc_id      = aws_vpc.main.id
  
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "nginx-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
  
  enable_deletion_protection = false
  
  tags = {
    Name = "nginx-alb"
  }
}

# Target Group
resource "aws_lb_target_group" "nginx" {
  name     = "nginx-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
  
  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 2
    timeout             = 5
    interval            = 30
    path                = "/health"
    matcher             = "200"
  }
}

# Listener
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.nginx.arn
  }
}

# Launch Template for Nginx
resource "aws_launch_template" "nginx" {
  name_prefix   = "nginx-"
  image_id      = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  
  user_data = base64encode(templatefile("${path.module}/user_data.sh", {
    backend_servers = var.backend_servers
  }))
  
  network_interfaces {
    associate_public_ip_address = true
    security_groups             = [aws_security_group.nginx.id]
  }
  
  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "nginx-instance"
    }
  }
}

# Auto Scaling Group
resource "aws_autoscaling_group" "nginx" {
  name                = "nginx-asg"
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.nginx.arn]
  health_check_type   = "ELB"
  min_size            = 2
  max_size            = 10
  desired_capacity    = 3
  
  launch_template {
    id      = aws_launch_template.nginx.id
    version = "$Latest"
  }
  
  tag {
    key                 = "Name"
    value               = "nginx-asg-instance"
    propagate_at_launch = true
  }
}

# Outputs
output "alb_dns_name" {
  value       = aws_lb.main.dns_name
  description = "DNS name of the load balancer"
}
```

**Variables:**
```hcl
# variables.tf
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "backend_servers" {
  description = "List of backend servers"
  type        = list(string)
  default     = ["10.0.0.10:8080", "10.0.0.11:8080"]
}
```

**Apply:**
```bash
terraform init
terraform plan
terraform apply

# Destroy
terraform destroy
```

---

### 165. Docker & Kubernetes Deployment

**Dockerfile for Nginx:**
```dockerfile
# Dockerfile
FROM nginx:1.24-alpine

# Install envsubst
RUN apk add --no-cache gettext

# Copy config template
COPY nginx.conf.template /etc/nginx/templates/default.conf.template

# Copy SSL certs
COPY ssl/ /etc/ssl/

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD wget --quiet --tries=1 --spider http://localhost/health || exit 1

EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
```

**Config template:**
```nginx
# nginx.conf.template
user nginx;
worker_processes ${WORKER_PROCESSES};

events {
    worker_connections ${WORKER_CONNECTIONS};
}

http {
    upstream backend {
        least_conn;
        ${BACKEND_SERVERS}
    }
    
    server {
        listen 80;
        
        location /health {
            access_log off;
            return 200 "healthy\n";
        }
        
        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

**Kubernetes deployment:**
```yaml
# nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-lb
  labels:
    app: nginx-lb
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-lb
  template:
    metadata:
      labels:
        app: nginx-lb
    spec:
      containers:
      - name: nginx
        image: myregistry/nginx-lb:latest
        ports:
        - containerPort: 80
          name: http
        - containerPort: 443
          name: https
        env:
        - name: WORKER_PROCESSES
          value: "auto"
        - name: WORKER_CONNECTIONS
          value: "10240"
        - name: BACKEND_SERVERS
          value: "server backend-1:8080; server backend-2:8080; server backend-3:8080;"
        resources:
          requests:
            memory: "128Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb-service
spec:
  type: LoadBalancer
  selector:
    app: nginx-lb
  ports:
  - name: http
    port: 80
    targetPort: 80
  - name: https
    port: 443
    targetPort: 443
```

**Deploy:**
```bash
# Build image
docker build -t myregistry/nginx-lb:latest .

# Push to registry
docker push myregistry/nginx-lb:latest

# Deploy to Kubernetes
kubectl apply -f nginx-deployment.yaml

# Check status
kubectl get deployments
kubectl get pods
kubectl get services

# Scale
kubectl scale deployment nginx-lb --replicas=5
```

---

### 166. Configuration Templating

**Consul Template:**
```hcl
# nginx.ctmpl
upstream backend {
    least_conn;
    {{ range service "backend" }}
    server {{ .Address }}:{{ .Port }} max_fails=3 fail_timeout=30s;
    {{ end }}
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
    }
}
```

**Run consul-template:**
```bash
consul-template \
    -template "nginx.ctmpl:/etc/nginx/conf.d/backend.conf:nginx -s reload" \
    -consul-addr "localhost:8500"
```

**Confd with etcd:**
```toml
# /etc/confd/conf.d/nginx.toml
[template]
src = "nginx.tmpl"
dest = "/etc/nginx/nginx.conf"
keys = [
    "/nginx/backend/servers",
    "/nginx/worker_processes"
]
reload_cmd = "nginx -s reload"
```

```
# /etc/confd/templates/nginx.tmpl
user nginx;
worker_processes {{ getv "/nginx/worker_processes" }};

http {
    upstream backend {
        {{ range getvs "/nginx/backend/servers/*" }}
        server {{ . }};
        {{ end }}
    }
}
```

---

## Section 27: Monitoring & Operations

### 167. Capacity Planning

**Resource requirements calculation:**
```
Concurrent connections: 10,000
Request rate: 1,000 req/s
Average request size: 10 KB
Average response size: 50 KB

Memory per connection: ~10 KB
Total memory for connections: 10,000 * 10 KB = 100 MB

Worker processes: # of CPU cores (e.g., 8)
Worker connections: 10,000 / 8 = 1,250 per worker

File descriptors: connections * 2 + 1024 = 21,024

Network bandwidth:
Incoming: 1,000 req/s * 10 KB = 10 MB/s = 80 Mbps
Outgoing: 1,000 req/s * 50 KB = 50 MB/s = 400 Mbps
```

**Sizing formula:**
```
CPU: 1 core per 1000-2000 req/s (depends on complexity)
Memory: 1 GB base + (connections * 10 KB)
Storage: Log volume * retention days
```

**Example for 100k concurrent connections:**
```
CPU: 16 cores (8 physical)
Memory: 16 GB (1 GB base + 1 GB for connections + buffer)
Network: 10 Gbps
Storage: 100 GB (for logs and cache)
```

---

### 168. Load Testing

**wrk (simple):**
```bash
# Install
apt-get install wrk

# Basic test
wrk -t 12 -c 400 -d 30s http://example.com

# Output:
# Running 30s test @ http://example.com
#   12 threads and 400 connections
#   Thread Stats   Avg      Stdev     Max   +/- Stdev
#     Latency    45.32ms   23.18ms 450.23ms   82.45%
#     Req/Sec     0.95k   120.45   2.11k    76.89%
#   342156 requests in 30.10s, 78.45MB read
# Requests/sec:  11369.45
# Transfer/sec:      2.61MB

# With custom Lua script
wrk -t 4 -c 100 -d 30s -s post.lua http://example.com
```

**Lua script for wrk:**
```lua
-- post.lua
wrk.method = "POST"
wrk.body   = '{"key": "value"}'
wrk.headers["Content-Type"] = "application/json"

response = function(status, headers, body)
    if status ~= 200 then
        print("Error: " .. status)
    end
end
```

**Apache Bench:**
```bash
# Install
apt-get install apache2-utils

# Basic test
ab -n 10000 -c 100 http://example.com/

# With POST
ab -n 1000 -c 100 -p data.json -T application/json http://example.com/api/

# Output report
ab -n 10000 -c 100 -g results.tsv http://example.com/
```

**Hey (modern alternative):**
```bash
# Install
go install github.com/rakyll/hey@latest

# Basic test
hey -n 10000 -c 100 http://example.com

# With rate limit
hey -n 10000 -c 100 -q 500 http://example.com

# POST request
hey -n 1000 -c 100 -m POST -H "Content-Type: application/json" \
    -d '{"key":"value"}' http://example.com/api/
```

**Locust (Python-based):**
```python
# locustfile.py
from locust import HttpUser, task, between

class WebsiteUser(HttpUser):
    wait_time = between(1, 3)
    
    @task(3)
    def index(self):
        self.client.get("/")
    
    @task(1)
    def api_users(self):
        self.client.get("/api/users")
    
    @task(1)
    def api_products(self):
        self.client.get("/api/products")

# Run
# locust -f locustfile.py --host=http://example.com
# Open web UI: http://localhost:8089
```

**K6 (modern load testing):**
```javascript
// script.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
    vus: 100,
    duration: '30s',
    thresholds: {
        http_req_duration: ['p(95)<500'],
        http_req_failed: ['rate<0.01'],
    },
};

export default function () {
    let response = http.get('http://example.com');
    check(response, {
        'is status 200': (r) => r.status === 200,
        'response time < 500ms': (r) => r.timings.duration < 500,
    });
    sleep(1);
}

// Run
// k6 run script.js
```

---

### 169. Disaster Recovery Planning

**Backup strategy:**
```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/backup/nginx"
DATE=$(date +%Y%m%d_%H%M%S)

# Backup configs
tar -czf "$BACKUP_DIR/nginx-config-$DATE.tar.gz" /etc/nginx/

# Backup SSL certs
tar -czf "$BACKUP_DIR/nginx-ssl-$DATE.tar.gz" /etc/ssl/

# Backup logs
tar -czf "$BACKUP_DIR/nginx-logs-$DATE.tar.gz" /var/log/nginx/

# Retention (keep last 30 days)
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +30 -delete

echo "Backup completed: $DATE"
```

**Restore procedure:**
```bash
#!/bin/bash
# restore.sh

BACKUP_FILE=$1

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup-file>"
    exit 1
fi

# Stop Nginx
systemctl stop nginx

# Restore config
tar -xzf "$BACKUP_FILE" -C /

# Test config
nginx -t

if [ $? -eq 0 ]; then
    systemctl start nginx
    echo "Restore successful"
else
    echo "Config test failed"
    exit 1
fi
```

**DR runbook:**
```markdown
# Disaster Recovery Runbook

## Scenario 1: Primary datacenter failure

1. Update DNS to point to DR datacenter
   - TTL: 60 seconds
   - Expected propagation: 5-10 minutes

2. Verify DR site health
   ```bash
   curl -I https://dr-lb.example.com/health
   ```

3. Monitor error rates
   - Threshold: < 1% 5xx errors

4. Communicate to stakeholders
   - Send status page update
   - Notify on-call team

## Scenario 2: Load balancer failure

1. Keepalived failover (automatic)
   - Backup node assumes VIP
   - Expected downtime: < 3 seconds

2. Verify failover
   ```bash
   ip addr show | grep <VIP>
   ```

3. Investigate primary failure
   - Check logs: `journalctl -u nginx -n 100`
   - Check system resources

## RTO/RPO

- RTO (Recovery Time Objective): 15 minutes
- RPO (Recovery Point Objective): 5 minutes
- Backup frequency: Hourly
- Backup retention: 30 days
```

---

### 170. Zero-Downtime Upgrades

**Rolling upgrade strategy:**
```bash
#!/bin/bash
# rolling-upgrade.sh

NODES=("lb-01" "lb-02" "lb-03")

for NODE in "${NODES[@]}"; do
    echo "Upgrading $NODE..."
    
    # Remove from load balancer pool
    ssh $NODE "echo 'down' > /var/www/html/health"
    
    # Wait for connections to drain (30s)
    sleep 30
    
    # Upgrade
    ssh $NODE "apt-get update && apt-get install -y nginx"
    
    # Test config
    ssh $NODE "nginx -t"
    
    # Reload
    ssh $NODE "nginx -s reload"
    
    # Re-enable health check
    ssh $NODE "echo 'ok' > /var/www/html/health"
    
    # Wait for node to be healthy
    sleep 10
    
    echo "$NODE upgraded successfully"
done
```

**Binary upgrade (hot swap):**
```bash
# Download new binary
wget http://nginx.org/download/nginx-1.24.0.tar.gz
tar -xzf nginx-1.24.0.tar.gz
cd nginx-1.24.0

# Compile with same options
./configure --prefix=/etc/nginx --with-http_ssl_module
make

# Backup old binary
mv /usr/sbin/nginx /usr/sbin/nginx.old

# Install new binary
cp objs/nginx /usr/sbin/nginx

# Test
nginx -t

# Hot upgrade (no downtime)
kill -USR2 $(cat /var/run/nginx.pid)

# Gracefully shutdown old workers
kill -QUIT $(cat /var/run/nginx.pid.oldbin)
```

**Kubernetes rolling update:**
```bash
# Update image
kubectl set image deployment/nginx-lb nginx=nginx:1.24-alpine

# Monitor rollout
kubectl rollout status deployment/nginx-lb

# Rollback if needed
kubectl rollout undo deployment/nginx-lb

# Pause/resume rollout
kubectl rollout pause deployment/nginx-lb
kubectl rollout resume deployment/nginx-lb
```

---

### 171. Incident Response

**Incident severity levels:**
```
SEV1 - Critical
- Complete outage
- Response time: Immediate
- Escalation: Page on-call

SEV2 - High
- Partial outage, degraded performance
- Response time: 15 minutes
- Escalation: Email on-call

SEV3 - Medium
- Minor issues, workaround available
- Response time: 4 hours
- Escalation: Create ticket

SEV4 - Low
- Cosmetic issues
- Response time: Next business day
```

**Incident checklist:**
```markdown
## Incident Response Checklist

### Detection (0-5 min)
- [ ] Alert received
- [ ] Severity classified
- [ ] Incident commander assigned
- [ ] Status page updated

### Triage (5-15 min)
- [ ] Check monitoring dashboards
- [ ] Review recent changes/deployments
- [ ] Check error logs
- [ ] Identify affected services/users

### Mitigation (15-30 min)
- [ ] Implement immediate fix or workaround
- [ ] Rollback recent changes if needed
- [ ] Scale resources if capacity issue
- [ ] Communicate ETA to stakeholders

### Resolution (30-60 min)
- [ ] Verify fix is working
- [ ] Monitor for recurrence
- [ ] Update status page (resolved)
- [ ] Document incident timeline

### Post-Mortem (1-3 days)
- [ ] Write incident report
- [ ] Identify root cause
- [ ] Create action items
- [ ] Review with team
```

**Debugging commands:**
```bash
# Quick health check
curl -I http://localhost/health

# Check if Nginx is running
systemctl status nginx

# Check error logs (last 100 lines)
tail -n 100 /var/log/nginx/error.log

# Check access logs for errors
tail -f /var/log/nginx/access.log | awk '$9 >= 500'

# Check connection count
netstat -an | grep :80 | wc -l

# Check upstream health
curl -v http://backend:8080/health

# Test config
nginx -t

# Reload config
nginx -s reload

# Check system resources
top
free -h
df -h

# Check network
netstat -tlnp | grep nginx
ss -tlnp | grep nginx
```

---

### 172. Documentation & Runbooks

**Configuration documentation template:**
```markdown
# Nginx Load Balancer Configuration

## Overview
- **Purpose**: Load balance traffic across backend web servers
- **Environment**: Production
- **Hostname**: lb-01.example.com
- **IP**: 192.168.1.10

## Architecture
```
       Internet
          │
          ▼
    ┌──────────┐
    │ Nginx LB │ (192.168.1.10)
    └─────┬────┘
          │
    ┌─────┴─────┬────────┐
    ▼           ▼        ▼
  Web1        Web2     Web3
```

## Configuration Files
- Main: `/etc/nginx/nginx.conf`
- Sites: `/etc/nginx/sites-available/default`
- SSL: `/etc/ssl/certs/example.com.crt`

## Key Settings
| Setting | Value | Reason |
|---------|-------|--------|
| worker_processes | auto | Match CPU cores |
| worker_connections | 10240 | Handle 10k concurrent |
| keepalive_timeout | 65 | Connection reuse |
| Load balancing | least_conn | Distribute load evenly |

## Backend Servers
| Host | IP | Port | Status |
|------|------|------|--------|
| web-01 | 10.0.0.10 | 8080 | Active |
| web-02 | 10.0.0.11 | 8080 | Active |
| web-03 | 10.0.0.12 | 8080 | Backup |

## Monitoring
- Metrics: Prometheus (http://lb-01:9113/metrics)
- Dashboards: Grafana (dashboard ID: 12708)
- Alerts: PagerDuty integration

## Common Operations

### Reload Configuration
```bash
nginx -t && nginx -s reload
```

### Add Backend Server
1. Edit `/etc/nginx/nginx.conf`
2. Add server line to upstream block
3. Test and reload

### View Logs
```bash
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

## Troubleshooting
See [Troubleshooting Runbook](runbook-troubleshooting.md)

## Change Log
| Date | Change | Author |
|------|--------|--------|
| 2024-01-15 | Initial setup | ops-team |
| 2024-01-20 | Added SSL | ops-team |
| 2024-02-01 | Increased workers to auto | ops-team |
```

**Operations runbook:**
```markdown
# Nginx Operations Runbook

## Daily Operations

### Morning Check (9 AM)
1. Check monitoring dashboards
2. Review error logs for anomalies
3. Verify backup completion
4. Check certificate expiry (within 30 days)

### Certificate Renewal
```bash
# Check expiry
openssl x509 -in /etc/ssl/certs/example.com.crt -noout -enddate

# Renew with Let's Encrypt
certbot renew --nginx

# Manual renewal
certbot certonly --nginx -d example.com
nginx -s reload
```

### Adding a Backend Server
```bash
# 1. Edit config
vi /etc/nginx/nginx.conf

# 2. Add server line
upstream backend {
    server 10.0.0.10:8080;
    server 10.0.0.11:8080;
    server 10.0.0.12:8080;  # NEW
}

# 3. Test and reload
nginx -t && nginx -s reload

# 4. Verify
curl http://10.0.0.12:8080/health
```

### Removing a Backend Server
```bash
# 1. Drain connections (mark as down)
# Edit config, add 'down' parameter
upstream backend {
    server 10.0.0.10:8080 down;
}

# 2. Reload
nginx -s reload

# 3. Wait 5 minutes for connections to drain

# 4. Remove server line from config

# 5. Reload
nginx -s reload
```

### Scaling Workers
```bash
# Check CPU cores
nproc

# Edit config
vi /etc/nginx/nginx.conf

# Set worker_processes
worker_processes 8;  # or 'auto'

# Reload
nginx -s reload
```

## Emergency Procedures

### Complete Outage
1. Check if Nginx is running: `systemctl status nginx`
2. If stopped, start: `systemctl start nginx`
3. If running, check error log: `tail -n 50 /var/log/nginx/error.log`
4. Test config: `nginx -t`
5. If config error, restore from backup
6. Escalate to SEV1 if not resolved in 5 minutes

### High CPU Usage
1. Check worker processes: `ps aux | grep nginx`
2. Check connection count: `netstat -an | grep :80 | wc -l`
3. Review access log for attack patterns
4. Consider rate limiting or temporary IP blocks
5. Scale horizontally if legitimate traffic

### High Memory Usage
1. Check Nginx memory: `ps aux | grep nginx`
2. Check cache size: `du -sh /var/cache/nginx`
3. Clear cache if needed: `rm -rf /var/cache/nginx/*`
4. Reload Nginx: `nginx -s reload`

### Certificate Expired
1. Immediate: Use HTTP instead of HTTPS (if applicable)
2. Renew certificate: `certbot renew --force-renewal`
3. Reload Nginx: `nginx -s reload`
4. Verify: `openssl s_client -connect example.com:443`

## Contacts
- On-Call: pagerduty.com/nginx-ops
- Team Lead: ops-lead@example.com
- Escalation: cto@example.com
```

---

## Section 28: Final Lab - Production Deployment

### 173. Capstone Project: Deploy Production-Grade Load Balancer

**Objective:** Deploy a complete production-ready Nginx load balancer with all best practices

**Requirements:**
- High availability (2+ nodes with Keepalived)
- SSL/TLS with Let's Encrypt
- Rate limiting and security hardening
- Monitoring with Prometheus & Grafana
- Logging with structured JSON
- Automated configuration management
- Load testing and capacity planning

**Architecture:**
```
           Internet
              │
              ▼
        VIP: 192.168.1.100
              │
      ┌───────┴────────┐
      ▼                ▼
┌──────────┐      ┌──────────┐
│  LB-01   │      │  LB-02   │
│ (Master) │◄────►│ (Backup) │
└────┬─────┘      └────┬─────┘
     │                 │
     └────────┬────────┘
              │
        Load Balance
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
┌────────┐┌────────┐┌────────┐
│ Web-01 ││ Web-02 ││ Web-03 │
└────────┘└────────┘└────────┘
```

**Implementation steps:** (See full implementation in repository)

---

## 🎯 Key Takeaways - Module 10

✅ **IaC:** Ansible and Terraform enable reproducible infrastructure  
✅ **Monitoring:** Prometheus + Grafana provide comprehensive observability  
✅ **Load testing:** wrk, k6, Locust help validate capacity and performance  
✅ **Zero-downtime:** Rolling upgrades and binary hot-swaps eliminate downtime  
✅ **Disaster recovery:** Documented runbooks and automated backups ensure reliability  
✅ **Capacity planning:** Calculate resources based on expected traffic patterns  
✅ **Documentation:** Runbooks and architecture docs are critical for operations  

---

## 🎓 Course Complete!

You've learned:
- ✅ Nginx and HAProxy fundamentals
- ✅ Advanced configuration and tuning
- ✅ Performance optimization and caching
- ✅ SSL/TLS and security best practices
- ✅ High availability patterns
- ✅ Observability and troubleshooting
- ✅ Advanced deployment patterns
- ✅ Production operations and IaC

**Next steps:**
1. Deploy your own production load balancer
2. Contribute to open-source Nginx modules
3. Obtain certifications (NGINX Professional, HAProxy ALOHA)
4. Explore advanced topics (service mesh, edge computing)

**Resources:**
- Nginx Documentation: https://nginx.org/en/docs/
- HAProxy Documentation: https://www.haproxy.org/
- Community: nginx-users mailing list, HAProxy Discourse
- GitHub: nginx/nginx, haproxy/haproxy

---

**Thank you for completing this course! 🚀**

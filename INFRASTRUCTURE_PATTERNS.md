# Infrastructure Management Patterns

## Current Architecture

You have a **shared infrastructure repository** that provides:
- Caddy reverse proxy (ports 80/443)
- Shared Docker network (`niabhail-tech-network`)
- SSL/TLS certificate management
- Request routing for dependent services

**Dependent Projects:**
- niabhail-tech-site (portfolio website)
- niabhail-tech-n8n (automation platform)
- Future services...

---

## 🎯 The Core Challenge

**Problem:** Multiple projects depend on this infrastructure, but there's no clear strategy for:
- Version management
- Configuration changes
- Deployment coordination
- Backward compatibility
- Testing infrastructure changes

---

## 🏗️ Recommended Patterns

### **1. Semantic Versioning + Git Tags**

**What:** Treat infrastructure as a versioned product

**Implementation:**
```bash
# Tag stable releases
git tag -a v1.0.0 -m "Initial stable: Caddy + shared network"
git tag -a v1.1.0 -m "Added n8n routing support"
git tag -a v2.0.0 -m "BREAKING: Changed network name"
git push origin --tags
```

**Benefits:**
- Dependent services know what version they're compatible with
- Clear changelog via git tags/releases
- Ability to rollback to known-good versions
- Breaking changes are obvious (major version bump)

**Usage in Dependent Projects:**
```yaml
# Document in dependent project README
## Infrastructure Requirements
- niabhail-tech-shared-infra: >= v1.1.0
- Requires: niabhail-tech-network (Docker network)
- Expected reverse proxy routes: site.domain.com -> :3000
```

---

### **2. Configuration Management with .env**

**What:** Externalize configuration so services can declare their routing needs

**Current Problem:** Caddyfile is manually edited for each new service

**Solution:** Dynamic configuration generation

**Implementation:**

Create `.env` file:
```bash
# .env
DOMAIN=niabhail.tech

# Service Routes (format: SUBDOMAIN:CONTAINER:PORT)
ROUTE_1=www:niabhail-tech-site:3000
ROUTE_2=n8n:n8n:5678
ROUTE_3=api:api-service:8080
```

Update `docker-compose.yml`:
```yaml
services:
  shared-caddy:
    image: caddy:2-alpine
    env_file:
      - .env
    # ... rest of config
```

Create `scripts/generate-caddyfile.sh`:
```bash
#!/bin/bash
# Generate Caddyfile from service registry

source .env

cat > Caddyfile << EOF
# Auto-generated Caddyfile - Do not edit manually
# Generated: $(date)

# Main domain
${DOMAIN} {
    reverse_proxy niabhail-tech-site:3000
    # ... security headers, logging
}

# Dynamic routes
EOF

# Parse ROUTE_* variables and generate Caddy blocks
env | grep "^ROUTE_" | while IFS='=' read -r key value; do
    IFS=':' read -r subdomain container port <<< "$value"
    cat >> Caddyfile << EOF

${subdomain}.${DOMAIN} {
    reverse_proxy ${container}:${port}
    # ... common config
}
EOF
done
```

**Benefits:**
- Single source of truth for routing
- Services can declare their routing needs
- Less manual Caddyfile editing
- Easier to validate configuration

---

### **3. Service Registry Pattern**

**What:** A structured way for services to register themselves with the infrastructure

**Implementation:**

Create `services.yml`:
```yaml
version: "1.0"
domain: niabhail.tech

services:
  portfolio:
    subdomain: www
    container: niabhail-tech-site
    port: 3000
    repo: https://github.com/niabhail/niabhail-tech-site
    healthcheck: /api/health

  n8n:
    subdomain: n8n
    container: n8n
    port: 5678
    repo: https://github.com/niabhail/niabhail-tech-n8n
    healthcheck: /healthz
    auth_required: true

  api:
    subdomain: api
    container: api-service
    port: 8080
    healthcheck: /health
```

Create `scripts/apply-services.sh`:
```bash
#!/bin/bash
# Reads services.yml and generates Caddyfile + validation

# 1. Parse YAML
# 2. Generate Caddyfile
# 3. Validate configuration
# 4. Test health checks
# 5. Reload Caddy
```

**Benefits:**
- Declarative service registration
- Easy to see all services at a glance
- Can add metadata (repo, owner, health checks)
- Foundation for automation

---

### **4. Infrastructure Testing**

**What:** Validate infrastructure changes before deploying

**Implementation:**

Create `tests/test-infra.sh`:
```bash
#!/bin/bash
# Test infrastructure deployment

set -e

echo "Testing infrastructure..."

# Test 1: Docker network exists
if ! docker network ls | grep -q niabhail-tech-network; then
    echo "❌ Network not found"
    exit 1
fi

# Test 2: Caddy is running
if ! docker ps | grep -q shared-caddy; then
    echo "❌ Caddy not running"
    exit 1
fi

# Test 3: Caddy config is valid
docker exec shared-caddy caddy validate --config /etc/caddy/Caddyfile
if [ $? -ne 0 ]; then
    echo "❌ Invalid Caddy configuration"
    exit 1
fi

# Test 4: Ports are accessible
nc -zv localhost 80 || exit 1
nc -zv localhost 443 || exit 1

# Test 5: Health endpoint
response=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/health)
if [ "$response" != "200" ]; then
    echo "❌ Health check failed"
    exit 1
fi

echo "✅ All infrastructure tests passed"
```

Create `tests/test-service-connectivity.sh`:
```bash
#!/bin/bash
# Test that services can reach each other through the network

# Requires services to be running
docker run --rm --network niabhail-tech-network \
    curlimages/curl:latest \
    curl -f http://shared-caddy:80/health
```

**Benefits:**
- Catch configuration errors before production
- Validate network connectivity
- Ensure services can communicate
- Run in CI/CD pipeline

---

### **5. Makefile for Common Operations**

**What:** Standardized commands for infrastructure management

**Implementation:**

Create `Makefile`:
```makefile
.PHONY: help deploy test validate reload status clean

help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

deploy: ## Deploy infrastructure
	@./deploy.sh $(DOMAIN)

test: ## Run infrastructure tests
	@./tests/test-infra.sh

validate: ## Validate Caddyfile without applying
	@docker exec shared-caddy caddy validate --config /etc/caddy/Caddyfile

reload: ## Reload Caddy configuration
	@docker exec shared-caddy caddy reload --config /etc/caddy/Caddyfile
	@echo "✅ Configuration reloaded"

status: ## Show infrastructure status
	@echo "=== Containers ==="
	@docker ps --filter "name=shared-caddy" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
	@echo "\n=== Network ==="
	@docker network inspect niabhail-tech-network --format '{{.Name}}: {{len .Containers}} containers connected'
	@echo "\n=== Disk Usage ==="
	@docker system df -v | grep -E "shared_caddy|niabhail"

logs: ## Tail Caddy logs
	@docker compose logs -f shared-caddy

clean: ## Stop and remove infrastructure (WARNING: destructive)
	@read -p "Remove all infrastructure? [y/N] " -n 1 -r; \
	echo; \
	if [[ $$REPLY =~ ^[Yy]$$ ]]; then \
		docker compose down -v; \
		docker network rm niabhail-tech-network 2>/dev/null || true; \
		echo "✅ Infrastructure removed"; \
	fi

backup: ## Backup Caddy data volume
	@mkdir -p backups
	@docker run --rm -v shared_caddy_data:/data -v $(PWD)/backups:/backup alpine tar czf /backup/caddy-data-$$(date +%Y%m%d-%H%M%S).tar.gz -C /data .
	@echo "✅ Backup created in backups/"

restore: ## Restore Caddy data from backup (use BACKUP=filename)
	@docker run --rm -v shared_caddy_data:/data -v $(PWD)/backups:/backup alpine tar xzf /backup/$(BACKUP) -C /data
	@echo "✅ Restored from $(BACKUP)"
```

**Usage:**
```bash
make help       # See all commands
make deploy     # Deploy infrastructure
make test       # Run tests
make validate   # Check config
make reload     # Apply config changes
make status     # See what's running
make backup     # Backup SSL certs
```

---

### **6. Multi-Environment Support**

**What:** Support dev/staging/prod environments

**Implementation:**

Create `.env.development`, `.env.staging`, `.env.production`:

```bash
# .env.development
DOMAIN=dev.niabhail.tech
ENVIRONMENT=development
SSL_MODE=internal  # Use self-signed certs

# .env.production
DOMAIN=niabhail.tech
ENVIRONMENT=production
SSL_MODE=letsencrypt
```

Update `deploy.sh`:
```bash
#!/bin/bash
ENV=${1:-production}

if [ -f ".env.${ENV}" ]; then
    cp ".env.${ENV}" .env
    echo "Using environment: ${ENV}"
else
    echo "Environment file not found: .env.${ENV}"
    exit 1
fi

# ... rest of deployment
```

**Usage:**
```bash
./deploy.sh development  # Deploy to dev
./deploy.sh staging      # Deploy to staging
./deploy.sh production   # Deploy to prod (or just ./deploy.sh)
```

---

### **7. Infrastructure Contracts (API Design Pattern)**

**What:** Document what the infrastructure provides and guarantees

**Implementation:**

Create `INFRASTRUCTURE_CONTRACT.md`:
```markdown
# Infrastructure Contract

This document defines what the shared infrastructure provides and guarantees.

## Version: 1.1.0

## Provided Resources

### 1. Docker Network
- **Name:** `niabhail-tech-network`
- **Type:** Bridge network
- **Guarantee:** Always available when infrastructure is running
- **Usage:** Add to your docker-compose.yml:
  ```yaml
  networks:
    niabhail-tech-network:
      external: true
  ```

### 2. Reverse Proxy (Caddy)
- **Ports:** 80 (HTTP), 443 (HTTPS)
- **SSL:** Automatic Let's Encrypt certificates
- **Features:**
  - Automatic HTTPS redirects
  - Security headers applied
  - Request logging (JSON format)
  - Health checks

### 3. Routing Rules
- **Pattern:** `{subdomain}.{domain}` → `{container}:{port}`
- **Example:** `n8n.niabhail.tech` → `n8n:5678`

## Service Requirements

To integrate with this infrastructure, your service must:

1. **Network:** Connect to `niabhail-tech-network`
2. **Container Name:** Use predictable, stable container names
3. **Port:** Expose a single HTTP port
4. **Health Check:** Provide a health endpoint (recommended)

## Adding a New Service

1. Add route to `services.yml` or `.env`
2. Run `make reload` to update Caddy
3. Deploy your service with `external: true` network
4. Test: `curl https://{subdomain}.{domain}`

## Breaking Changes Policy

- **Major version bump** for breaking changes:
  - Network name change
  - Port changes
  - Removal of features
- **Minor version bump** for new features:
  - New routes
  - New capabilities
  - Non-breaking config changes
- **Patch version bump** for fixes:
  - Bug fixes
  - Documentation updates
  - Security patches

## Support Matrix

| Infrastructure Version | Supported Services | Notes |
|------------------------|-------------------|-------|
| v1.x.x | site, n8n | Current stable |
| v2.x.x | TBD | Future: Auth integration |
```

**Benefits:**
- Clear expectations for service developers
- Documents breaking changes
- Defines support policy
- Acts as API documentation

---

## 🚀 **Recommended Implementation Order**

### **Phase 1: Foundation (Week 1)**
1. ✅ Add semantic versioning (git tags)
2. ✅ Create infrastructure contract document
3. ✅ Add basic testing scripts
4. ✅ Create Makefile for common operations

### **Phase 2: Configuration Management (Week 2)**
5. ✅ Implement .env based configuration
6. ✅ Create service registry (services.yml)
7. ✅ Build Caddyfile generation script

### **Phase 3: Automation (Week 3)**
8. ✅ Add comprehensive tests
9. ✅ Set up backup/restore procedures
10. ✅ Multi-environment support

### **Phase 4: Advanced (Future)**
11. ⚪ CI/CD pipeline for infrastructure changes
12. ⚪ Monitoring and alerting
13. ⚪ Automatic service discovery
14. ⚪ Blue-green deployment support

---

## 📋 **Alternative Patterns to Consider**

### **A. Monorepo Approach**
Move all services into a single repo with shared infra:
```
niabhail-tech/
├── infrastructure/
├── services/
│   ├── site/
│   ├── n8n/
│   └── api/
└── docker-compose.yml  # Orchestrates everything
```

**Pros:** Single source of truth, easier to coordinate changes
**Cons:** Larger repo, tighter coupling, harder to manage permissions

---

### **B. Terraform/Pulumi (Infrastructure as Code)**
Use proper IaC tools for DigitalOcean:
```typescript
// infrastructure/main.ts (Pulumi)
const droplet = new digitalocean.Droplet("web", {
    image: "ubuntu-22-04-x64",
    region: "nyc3",
    size: "s-1vcpu-1gb"
});

const domain = new digitalocean.DnsRecord("www", {
    domain: "niabhail.tech",
    type: "A",
    value: droplet.ipv4Address
});
```

**Pros:** Better state management, drift detection, cloud-native
**Cons:** More complex, requires Terraform/Pulumi knowledge

---

### **C. Kubernetes (If scaling significantly)**
Move to k8s for better orchestration:
```yaml
# infrastructure/ingress.yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: niabhail-ingress
spec:
  rules:
  - host: niabhail.tech
    http:
      paths:
      - path: /
        backend:
          service:
            name: site
            port: 3000
```

**Pros:** Industry standard, powerful features, auto-scaling
**Cons:** Overkill for small setups, steep learning curve, more expensive

---

### **D. Service Mesh (Advanced)**
Use Traefik or similar with service discovery:
```yaml
services:
  traefik:
    image: traefik:v2.10
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"

  site:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.site.rule=Host(`niabhail.tech`)"
```

**Pros:** Automatic service discovery, labels-based config
**Cons:** More moving parts, different from current Caddy setup

---

## 🎯 **My Recommendation for Your Setup**

Given your current architecture and scale, I recommend:

### **Start with Phase 1 + 2 (Quick Wins)**
1. **Add versioning** (30 min)
   - Start tagging releases
   - Document versions in dependent projects

2. **Create Makefile** (1 hour)
   - Standardize common operations
   - Makes infrastructure more accessible

3. **Write infrastructure contract** (1 hour)
   - Document expectations
   - Acts as API for services

4. **Implement .env + services.yml** (2-3 hours)
   - Makes adding services easier
   - Single source of truth for routing

### **Then evaluate:**
- If you stay at 3-5 services: Current Docker Compose + these patterns is fine
- If you grow to 10+ services: Consider Traefik for auto-discovery
- If you manage multiple servers: Consider Terraform/Pulumi
- If you need auto-scaling: Consider Kubernetes (but probably overkill)

---

## 📚 **Additional Resources**

- [12 Factor App Methodology](https://12factor.net/) - Config management
- [Semantic Versioning](https://semver.org/) - Version management
- [GitOps](https://www.gitops.tech/) - Git as source of truth
- [Infrastructure as Code](https://www.terraform.io/intro) - Terraform patterns

---

## 🤔 **Questions to Ask Yourself**

1. How many services will I have? (3-5 vs 20+)
2. How often do I add new services? (monthly vs weekly)
3. Do I need multi-environment support? (dev/staging/prod)
4. Do I manage multiple servers? (single droplet vs cluster)
5. What's my tolerance for complexity vs features?

Your answers will guide which patterns to adopt.

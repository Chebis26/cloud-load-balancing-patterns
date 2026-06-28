# Cloud Load Balancing Patterns — AWS & Azure

[![AWS](https://img.shields.io/badge/AWS-ELB_ALB_NLB-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Azure](https://img.shields.io/badge/Azure-LB_AppGW-0078D4?logo=microsoft-azure)](https://azure.microsoft.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-623CE4?logo=terraform)](https://www.terraform.io/)

> **JD Alignment:** "Proficiency in deploying, configuring, and managing cloud-native load balancing services, including AWS Elastic Load Balancing (ELB), Azure Load Balancer, and Azure Application Gateway"

Production load balancing implementations across AWS (ALB, NLB, GWLB) and Azure (Standard LB, Application Gateway, Front Door) with traffic routing policies, health checks, SSL termination, and WAF integration.

---

## Load Balancer Selection Guide

```
AWS DECISION TREE:
  Need HTTP/HTTPS routing (path, host, headers)?  → ALB (Application LB)
  Need TCP/UDP, ultra-low latency, static IP?     → NLB (Network LB)
  Need to insert traffic through NVA (firewall)?  → GWLB (Gateway LB)
  Legacy or simple TCP?                           → CLB (Classic — avoid)

AZURE DECISION TREE:
  Internal L4 TCP/UDP traffic?                    → Azure Load Balancer (Standard)
  HTTP/HTTPS with SSL offload + WAF?              → Application Gateway (WAF v2)
  Global HTTP routing with CDN?                   → Azure Front Door
  Global DNS-based routing?                       → Traffic Manager

AWS ALB ROUTING CAPABILITIES:
  /api/*            → ECS API service target group
  /static/*         → S3 bucket (Lambda target)
  Host: api.co.com  → API target group
  Host: app.co.com  → Web target group
  Header: X-Version: v2 → New version target group (canary)
  Weight: 90/10     → Blue/green deployment
```

---

## Architecture

```
INTERNET
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  AWS — Multi-tier Load Balancing                                     │
│                                                                      │
│  Route 53 (latency-based) → CloudFront (CDN/WAF)                   │
│                                     │                                │
│                            ┌────────▼────────┐                      │
│                            │  ALB (public)   │  ← HTTPS 443        │
│                            │  SSL terminated │  ← HTTP 80 → 443    │
│                            └────────┬────────┘                      │
│                   ┌─────────────────┼────────────────┐              │
│            /api/* │          /app/* │     /admin/* │              │
│         ┌─────────▼──┐   ┌──────────▼──┐   ┌──────▼──────┐       │
│         │ API Target  │   │ App Target  │   │ Admin TG    │       │
│         │ Group (ECS) │   │ Group (EKS) │   │ (10.x auth) │       │
│         └─────────────┘   └─────────────┘   └─────────────┘       │
│                                 │                                   │
│                            ┌────▼────────┐                         │
│                            │ NLB (int.)  │  ← TCP 5432 (DB proxy)  │
│                            │ static IPs  │  ← TCP 6379 (Redis)     │
│                            └────┬────────┘                         │
│                                 │                                   │
│                        ┌────────▼────────┐                         │
│                        │ GWLB (inspect.) │  ← NVA fleet            │
│                        │ Palo Alto VMs   │    (GENEVE port 6081)   │
│                        └─────────────────┘                         │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Step-by-Step Execution

### Phase 1 — AWS ALB with Advanced Routing

#### Step 1: Deploy ALB with listener rules

```bash
cd terraform/aws/

# Create ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name enterprise-alb \
  --subnets $PUBLIC_SUBNET_1 $PUBLIC_SUBNET_2 $PUBLIC_SUBNET_3 \
  --security-groups $ALB_SG_ID \
  --scheme internet-facing \
  --type application \
  --ip-address-type ipv4 \
  --query 'LoadBalancers[0].LoadBalancerArn' \
  --output text)

# Create target groups
API_TG=$(aws elbv2 create-target-group \
  --name tg-api-service \
  --protocol HTTP \
  --port 8080 \
  --vpc-id $VPC_ID \
  --target-type ip \
  --health-check-protocol HTTP \
  --health-check-path /health \
  --health-check-interval-seconds 10 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 2 \
  --query 'TargetGroups[0].TargetGroupArn' \
  --output text)

APP_TG=$(aws elbv2 create-target-group \
  --name tg-app-service \
  --protocol HTTP --port 3000 \
  --vpc-id $VPC_ID --target-type ip \
  --health-check-path /healthz \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# HTTPS Listener with path-based routing
LISTENER_ARN=$(aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTPS \
  --port 443 \
  --certificates CertificateArn=$ACM_CERT_ARN \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=fixed-response,FixedResponseConfig=\{StatusCode=404\} \
  --query 'Listeners[0].ListenerArn' \
  --output text)

# Path-based routing rules
# Rule 1: /api/* → API target group (priority 10)
aws elbv2 create-rule \
  --listener-arn $LISTENER_ARN \
  --conditions Field=path-pattern,Values='/api/*' \
  --priority 10 \
  --actions Type=forward,TargetGroupArn=$API_TG

# Rule 2: /app/* → App target group (priority 20)
aws elbv2 create-rule \
  --listener-arn $LISTENER_ARN \
  --conditions Field=path-pattern,Values='/app/*' \
  --priority 20 \
  --actions Type=forward,TargetGroupArn=$APP_TG

# HTTP → HTTPS redirect
aws elbv2 create-listener \
  --load-balancer-arn $ALB_ARN \
  --protocol HTTP \
  --port 80 \
  --default-actions \
    Type=redirect,\
    RedirectConfig='{Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'

echo "ALB deployed: $(aws elbv2 describe-load-balancers \
  --load-balancer-arns $ALB_ARN \
  --query 'LoadBalancers[0].DNSName' --output text)"
```

#### Step 2: Configure weighted target groups for blue/green deployment

```bash
# Weighted routing: 90% to v1, 10% to v2 (canary)
aws elbv2 create-rule \
  --listener-arn $LISTENER_ARN \
  --conditions Field=path-pattern,Values='/api/v2/*' \
  --priority 5 \
  --actions '[
    {
      "Type": "forward",
      "ForwardConfig": {
        "TargetGroups": [
          {"TargetGroupArn": "'$API_TG_V1'", "Weight": 90},
          {"TargetGroupArn": "'$API_TG_V2'", "Weight": 10}
        ],
        "TargetGroupStickinessConfig": {
          "Enabled": true,
          "DurationSeconds": 3600
        }
      }
    }
  ]'

echo "Canary routing: 90% → v1, 10% → v2 (sticky sessions 1hr)"
```

#### Step 3: Deploy NLB for TCP services

```bash
# NLB with static IPs (required for firewall whitelisting)
NLB_ARN=$(aws elbv2 create-load-balancer \
  --name enterprise-nlb-internal \
  --subnets $PRIVATE_SUBNET_1 $PRIVATE_SUBNET_2 $PRIVATE_SUBNET_3 \
  --scheme internal \
  --type network \
  --query 'LoadBalancers[0].LoadBalancerArn' \
  --output text)

# RDS Proxy target group (TCP 5432)
DB_TG=$(aws elbv2 create-target-group \
  --name tg-rds-proxy \
  --protocol TCP \
  --port 5432 \
  --vpc-id $VPC_ID \
  --target-type ip \
  --health-check-protocol TCP \
  --health-check-interval-seconds 10 \
  --query 'TargetGroups[0].TargetGroupArn' \
  --output text)

aws elbv2 create-listener \
  --load-balancer-arn $NLB_ARN \
  --protocol TCP \
  --port 5432 \
  --default-actions Type=forward,TargetGroupArn=$DB_TG

NLB_DNS=$(aws elbv2 describe-load-balancers \
  --load-balancer-arns $NLB_ARN \
  --query 'LoadBalancers[0].DNSName' --output text)
echo "NLB (internal): $NLB_DNS"
```

---

### Phase 2 — Azure Application Gateway with WAF

#### Step 4: Deploy Application Gateway WAF v2

```bash
cd terraform/azure/

# Create public IP for App Gateway
az network public-ip create \
  --name pip-appgw \
  --resource-group rg-networking \
  --sku Standard \
  --allocation-method Static \
  --zone 1 2 3

# Create Application Gateway with WAF v2
az network application-gateway create \
  --name appgw-enterprise \
  --resource-group rg-networking \
  --location eastus \
  --vnet-name vnet-spoke-prod \
  --subnet snet-appgw \
  --public-ip-address pip-appgw \
  --sku WAF_v2 \
  --capacity 2 \
  --http-settings-port 8080 \
  --http-settings-protocol Http \
  --frontend-port 443 \
  --routing-rule-type Basic \
  --priority 100

# Enable WAF with OWASP 3.2 rules
az network application-gateway waf-config set \
  --gateway-name appgw-enterprise \
  --resource-group rg-networking \
  --enabled true \
  --firewall-mode Prevention \
  --rule-set-type OWASP \
  --rule-set-version 3.2

echo "App Gateway deployed with WAF Prevention mode (OWASP 3.2)"
```

#### Step 5: Configure path-based routing on App Gateway

```bash
# Add backend pools
az network application-gateway address-pool create \
  --gateway-name appgw-enterprise \
  --resource-group rg-networking \
  --name pool-api \
  --servers 10.1.1.10 10.1.1.11 10.1.1.12

az network application-gateway address-pool create \
  --gateway-name appgw-enterprise \
  --resource-group rg-networking \
  --name pool-web \
  --servers 10.1.2.10 10.1.2.11 10.1.2.12

# Create HTTP settings with probe
az network application-gateway probe create \
  --gateway-name appgw-enterprise \
  --resource-group rg-networking \
  --name probe-api \
  --protocol Http \
  --host-name-from-http-settings true \
  --path /health \
  --interval 10 \
  --threshold 3 \
  --timeout 10

az network application-gateway http-settings create \
  --gateway-name appgw-enterprise \
  --resource-group rg-networking \
  --name settings-api \
  --port 8080 \
  --protocol Http \
  --probe probe-api \
  --timeout 30

# URL path map for routing
az network application-gateway url-path-map create \
  --gateway-name appgw-enterprise \
  --resource-group rg-networking \
  --name urlmap-main \
  --paths /api/* \
  --address-pool pool-api \
  --http-settings settings-api \
  --default-address-pool pool-web \
  --default-http-settings settings-api

echo "App Gateway URL routing: /api/* → pool-api, /* → pool-web"
```

#### Step 6: Validate load balancer health and routing

```bash
# AWS — Check ALB target health across all AZs
echo "=== AWS ALB HEALTH CHECK ==="
aws elbv2 describe-target-health \
  --target-group-arn $API_TG \
  --query 'TargetHealthDescriptions[*].{IP:Target.Id,Port:Target.Port,AZ:Target.AvailabilityZone,State:TargetHealth.State}' \
  --output table

# Test ALB path routing
echo "Testing path routing..."
curl -s -o /dev/null -w "%{http_code}" https://api.company.com/api/health
curl -s -o /dev/null -w "%{http_code}" https://api.company.com/app/health

# Azure — Check App Gateway backend health
echo "=== AZURE APP GATEWAY HEALTH ==="
az network application-gateway show-backend-health \
  --name appgw-enterprise \
  --resource-group rg-networking \
  --query 'backendAddressPools[*].backendHttpSettingsCollection[*].servers[*].{IP:address,State:health}' \
  --output table

# Check WAF is blocking test attack
echo "=== WAF VALIDATION ==="
curl -s "https://app.company.azure.com/api/?id=1' OR '1'='1" \
  | grep -E "403|Forbidden|blocked" && echo "WAF BLOCKING SQL INJECTION: PASS"
```

---

## Load Balancer Comparison Reference

| Feature | AWS ALB | AWS NLB | Azure App GW | Azure LB |
|---------|---------|---------|-------------|---------|
| Layer | 7 (HTTP) | 4 (TCP/UDP) | 7 (HTTP) | 4 (TCP/UDP) |
| SSL Termination | ✅ | ✅ | ✅ | ❌ |
| WAF | AWS WAF | ❌ | WAF v2 built-in | ❌ |
| Path-based routing | ✅ | ❌ | ✅ | ❌ |
| Static IPs | ❌ | ✅ | ✅ | ✅ |
| WebSocket | ✅ | ✅ | ✅ | ✅ |
| gRPC | ✅ | ✅ | ✅ | ✅ |
| Preserve client IP | ✅ | ✅ | ✅ | ✅ |

## License

MIT License

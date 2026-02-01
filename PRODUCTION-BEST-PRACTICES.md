# Istio Ambient Mesh - Production Best Practices

## 📋 Resource Configuration Summary

### Current Production Settings

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit | Replicas | Type |
|-----------|------------|-----------|----------------|--------------|----------|------|
| **Istiod** | 1000m (1 CPU) | 2000m (2 CPU) | 2Gi | 4Gi | 2-5 (HPA) | Deployment |
| **Ztunnel** | 200m | 500m | 512Mi | 1Gi | DaemonSet | DaemonSet |
| **Istio CNI** | 100m | 300m | 512Mi | 1Gi | DaemonSet | DaemonSet |

## 🎯 Key Production Improvements Applied

### 1. **Image Configuration**
- ✅ Using `-distroless` images for security (smaller attack surface)
- ✅ Explicit image tags (1.28.3-distroless) for version pinning
- ✅ ImagePullPolicy: IfNotPresent (reduce registry load)

**Why distroless?**
- Distroless images contain only the application and its runtime dependencies
- No shell, package manager, or unnecessary tools
- Reduces CVE vulnerabilities by 80%+
- Smaller image size = faster pulls

### 2. **High Availability (HA) for Istiod**

#### Replica Configuration:
```yaml
replicaCount: 2              # Minimum for HA
autoscaleMin: 2              # Never go below 2
autoscaleMax: 5              # Scale up to 5 during high load
```

#### Pod Disruption Budget (PDB):
```yaml
podDisruptionBudget:
  minAvailable: 1            # Always keep 1 replica running
```

#### Pod Anti-Affinity:
- Spreads istiod pods across different nodes
- Prevents single point of failure
- Ensures availability during node maintenance

### 3. **Resource Management**

#### Istiod (Control Plane):
- **CPU**: 1 core baseline, 2 cores max
  - Handles certificate generation, configuration distribution, service discovery
  - CPU-intensive during large config changes
  
- **Memory**: 2Gi baseline, 4Gi max
  - Stores mesh configuration in memory
  - Memory usage grows with number of services/endpoints

#### Ztunnel (Data Plane - L4 Proxy):
- **CPU**: 200m baseline, 500m max
  - Efficient Rust-based proxy
  - Lower overhead than Envoy sidecars
  
- **Memory**: 512Mi baseline, 1Gi max
  - Runs on every node (DaemonSet)
  - Minimal memory footprint

#### Istio CNI:
- **CPU**: 100m baseline, 300m max
  - Only runs during pod initialization
  - Minimal ongoing resource usage
  
- **Memory**: 512Mi baseline, 1Gi max
  - DaemonSet with small footprint

### 4. **Autoscaling Strategy**

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilization: 80%
  targetMemoryUtilization: 80%
```

**Scaling Triggers:**
- CPU > 80% → Scale up
- Memory > 80% → Scale up
- Handles traffic spikes automatically
- Prevents control plane bottlenecks

### 5. **Update Strategy**

#### Istiod (Deployment):
```yaml
rollingMaxSurge: 100%        # Add 100% more pods during update
rollingMaxUnavailable: 25%   # Keep 75% available during update
```

#### DaemonSets (Ztunnel, CNI):
```yaml
updateStrategy:
  type: RollingUpdate
  maxUnavailable: 1          # Update one node at a time
```

### 6. **Sync Waves & Dependencies**

```
Wave 0: root-app         → Bootstrap
Wave 1: istio-base       → CRDs and cluster resources
Wave 2: istiod           → Control plane
Wave 3: istio-cni        → CNI plugin
Wave 4: ztunnel          → Data plane proxies
Wave 5: kiali/prometheus → Observability
```

**Benefits:**
- Ensures proper installation order
- Prevents race conditions
- Handles dependencies automatically

### 7. **ArgoCD Sync Policies**

#### Automated Sync with Safety:
```yaml
syncPolicy:
  automated:
    prune: false           # Manual prune for safety
    selfHeal: true         # Auto-fix drift
  retry:
    limit: 3
    backoff:
      duration: 10s
      maxDuration: 5m
```

**Why not auto-prune?**
- Prevents accidental deletion of resources
- Requires manual confirmation for cleanup
- Safer for production environments

### 8. **Security Hardening**

#### Ztunnel Security Context:
```yaml
securityContext:
  privileged: false
  capabilities:
    add: [NET_ADMIN, NET_RAW]  # Only required capabilities
    drop: [ALL]                 # Drop all others
  readOnlyRootFilesystem: true
  runAsUser: 0                  # Required for network operations
```

#### Istio CNI Security:
```yaml
securityContext:
  privileged: true              # Required for CNI operations
  capabilities:
    add: [NET_ADMIN, NET_RAW]
```

### 9. **Observability**

#### Access Logging:
```yaml
meshConfig:
  accessLogFile: /dev/stdout
  accessLogEncoding: JSON      # Structured logging
```

#### Metrics:
```yaml
podAnnotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "15020"
```

#### Tracing:
```yaml
tracing:
  sampling: 1.0                # 100% sampling (adjust for production)
  max_path_tag_length: 256
```

### 10. **Priority Classes**

```yaml
priorityClassName: system-node-critical
```

- Ensures Istio components are not evicted during resource pressure
- Critical for CNI and Ztunnel (network functionality)

## 🔧 Recommended Adjustments by Cluster Size

### Small Cluster (< 50 nodes, < 200 services)
```yaml
istiod:
  replicaCount: 2
  autoscaleMax: 3
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
    limits:
      cpu: 2000m
      memory: 2Gi
```

### Medium Cluster (50-200 nodes, 200-1000 services)
```yaml
istiod:
  replicaCount: 2
  autoscaleMax: 5
  resources:
    requests:
      cpu: 1000m
      memory: 2Gi
    limits:
      cpu: 2000m
      memory: 4Gi
```

### Large Cluster (> 200 nodes, > 1000 services)
```yaml
istiod:
  replicaCount: 3
  autoscaleMax: 10
  resources:
    requests:
      cpu: 2000m
      memory: 4Gi
    limits:
      cpu: 4000m
      memory: 8Gi
```

## 📊 Monitoring & Alerting

### Key Metrics to Monitor

#### Istiod:
- `pilot_xds_pushes` - Configuration push rate
- `pilot_proxy_convergence_time` - Config propagation time
- `pilot_conflict_inbound_listener` - Configuration conflicts
- CPU/Memory usage vs limits

#### Ztunnel:
- `ztunnel_connections_opened_total` - Connection rate
- `ztunnel_bytes_transferred_total` - Traffic volume
- CPU/Memory per node

### Recommended Alerts

```yaml
# Istiod not ready
alert: IstiodNotReady
expr: kube_deployment_status_replicas_available{deployment="istiod"} < 2
for: 5m
severity: critical

# High memory usage
alert: IstiodHighMemory
expr: container_memory_usage_bytes{pod=~"istiod-.*"} / container_spec_memory_limit_bytes > 0.85
for: 10m
severity: warning

# High CPU usage
alert: IstiodHighCPU
expr: rate(container_cpu_usage_seconds_total{pod=~"istiod-.*"}[5m]) / container_spec_cpu_quota > 0.85
for: 10m
severity: warning
```

## 🚀 Deployment Strategy

### Pre-Production Checklist

- [ ] Resource requests/limits configured
- [ ] HPA enabled with appropriate thresholds
- [ ] PDB configured for HA
- [ ] Monitoring and alerting set up
- [ ] Backup and disaster recovery plan
- [ ] Namespace exclusions configured
- [ ] Node selectors and tolerations set
- [ ] Image pull secrets (if using private registry)
- [ ] Network policies reviewed
- [ ] Security contexts validated

### Rollout Plan

1. **Deploy to Staging First**
   - Test with production-like load
   - Validate resource usage
   - Monitor for 24-48 hours

2. **Canary Deployment**
   - Deploy to 10% of production nodes
   - Monitor for issues
   - Gradually increase to 100%

3. **Rollback Plan**
   - Keep previous ArgoCD application versions
   - Document rollback procedure
   - Test rollback in staging

## 🔒 Security Best Practices

### Network Policies
```yaml
# Restrict istiod ingress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: istiod-network-policy
spec:
  podSelector:
    matchLabels:
      app: istiod
  ingress:
  - from:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 15012  # XDS
    - protocol: TCP
      port: 443    # Webhook
```

### RBAC
- Review and minimize service account permissions
- Use separate service accounts for each component
- Enable RBAC auditing

### mTLS
```yaml
# Enforce strict mTLS
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

## 📝 Maintenance Guidelines

### Regular Tasks

#### Weekly:
- Review resource usage trends
- Check for configuration drift
- Review access logs for anomalies

#### Monthly:
- Review and update resource limits
- Check for new Istio versions
- Review security advisories
- Conduct chaos engineering tests

#### Quarterly:
- Major version upgrades
- Capacity planning review
- Disaster recovery drills

### Upgrade Strategy

1. **Review Release Notes**
   - Breaking changes
   - Deprecated features
   - New features

2. **Test in Non-Production**
   - Staging environment
   - Load testing
   - Integration testing

3. **Phased Rollout**
   - Update control plane first (istiod)
   - Then data plane (ztunnel, CNI)
   - Finally observability components

## 🎓 Key Differences: Ambient vs Sidecar

### Resource Efficiency
- **Ambient**: ~200m CPU, 512Mi RAM per node (Ztunnel)
- **Sidecar**: ~100m CPU, 128Mi RAM **per pod**

For 100 pods on 10 nodes:
- **Ambient**: ~2 CPU, 5Gi total
- **Sidecar**: ~10 CPU, 12.5Gi total

### Operational Benefits
- ✅ No pod restarts for Istio upgrades
- ✅ Faster pod startup times
- ✅ Lower resource overhead
- ✅ Simpler troubleshooting

## 📚 Additional Resources

- [Istio Performance Best Practices](https://istio.io/latest/docs/ops/best-practices/performance/)
- [Istio Production Checklist](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)
- [Ambient Mesh Architecture](https://istio.io/latest/docs/ambient/architecture/)

## 🆘 Troubleshooting

### Istiod not syncing configs
```bash
# Check pilot logs
kubectl logs -n istio-system -l app=istiod --tail=100

# Check XDS connections
istioctl proxy-status

# Verify config
istioctl analyze -A
```

### Ztunnel connectivity issues
```bash
# Check ztunnel logs
kubectl logs -n istio-system -l app=ztunnel --tail=100

# Verify DaemonSet status
kubectl get ds -n istio-system ztunnel

# Check node connectivity
kubectl exec -n istio-system -it ztunnel-xxxxx -- netstat -an
```

### Performance issues
```bash
# Check resource usage
kubectl top pods -n istio-system

# Review metrics in Prometheus
kubectl port-forward -n istio-system svc/prometheus 9090:9090

# Check for configuration conflicts
istioctl analyze --all-namespaces
```

---

**Last Updated**: February 1, 2026  
**Istio Version**: 1.28.3  
**Mode**: Ambient Mesh

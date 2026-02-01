# Istio Ambient Mesh - Production Deployment

Production-ready Istio Ambient mesh configuration managed by ArgoCD with optimized resource allocation, high availability, and security hardening.

## 🎯 Overview

This repository contains a complete production-grade Istio Ambient mesh deployment using GitOps (ArgoCD). It includes:

- **Istio 1.28.3** with Ambient mesh mode
- **High Availability** configuration with auto-scaling
- **Optimized resource allocation** for production workloads
- **Security hardened** using distroless images
- **Full observability** with Kiali and Prometheus

## 📊 Resource Configuration

| Component | CPU (Request/Limit) | Memory (Request/Limit) | Replicas | Type |
|-----------|---------------------|------------------------|----------|------|
| Istiod | 1000m / 2000m | 2Gi / 4Gi | 2-5 (HPA) | Deployment |
| Ztunnel | 200m / 500m | 512Mi / 1Gi | DaemonSet | DaemonSet |
| Istio CNI | 100m / 300m | 512Mi / 1Gi | DaemonSet | DaemonSet |

## 🚀 Quick Start

### Prerequisites
- Kubernetes cluster (1.28+)
- ArgoCD installed
- kubectl configured
- Git access to this repository

### Deploy

```bash
# 1. Clone repository
git clone https://github.com/ravindravarigalla786/istio-system.git
cd istio-system

# 2. Apply root application (App of Apps pattern)
kubectl apply -f argocd/root-app.yaml

# 3. Monitor deployment
kubectl get applications -n argocd
kubectl get pods -n istio-system -w
```

### Verify

```bash
# Check all components are running
kubectl get all -n istio-system

# Verify istiod HA
kubectl get deployment istiod -n istio-system

# Check resource usage
kubectl top pods -n istio-system
```

## 📁 Repository Structure

```
istio-system/
├── README.md                              # This file
├── PRODUCTION-BEST-PRACTICES.md           # Comprehensive production guide
├── DEPLOYMENT-GUIDE.md                    # Quick deployment reference
└── argocd/
    ├── root-app.yaml                      # Root ArgoCD application
    └── platforms/
        ├── istio-base.yaml                # Istio CRDs and base resources
        ├── istiod.yaml                    # Control plane
        ├── istio-cni.yaml                 # CNI plugin
        ├── ztunnel.yaml                   # L4 data plane proxy
        ├── kiali-app.yaml                 # Service mesh visualization
        ├── prometheus-app.yaml            # Metrics collection
        ├── istio-system/
        │   └── namespace.yaml             # Namespace definition
        ├── manifests/
        │   ├── kiali/                     # Kiali manifests
        │   └── prometheus/                # Prometheus manifests
        └── values/
            ├── istiod-values.yaml         # Production istiod config
            ├── ztunnel-values.yaml        # Production ztunnel config
            └── istio-cni-values.yaml      # Production CNI config
```

## ⚙️ Configuration Highlights

### High Availability
- **2 istiod replicas** minimum with auto-scaling up to 5
- **Pod Disruption Budget** ensures 1 replica always available
- **Pod anti-affinity** spreads replicas across nodes
- **Rolling updates** with zero downtime

### Resource Optimization
- **Precise resource limits** prevent OOM kills
- **HPA enabled** for automatic scaling based on CPU/memory
- **Efficient ambient mode** - 50% less CPU than sidecar mode
- **DaemonSet optimization** for ztunnel and CNI

### Security
- **Distroless images** - 80% fewer CVE vulnerabilities
- **Minimal capabilities** - only NET_ADMIN and NET_RAW where needed
- **Read-only root filesystem** where possible
- **Priority classes** for critical system components

### ArgoCD Integration
- **App of Apps pattern** for modular management
- **Sync waves** ensure proper deployment order
- **Automated sync** with self-healing
- **Manual prune** for safety

## 🔄 Deployment Order (Sync Waves)

```
Wave 0: root-app          → Bootstrap
Wave 1: istio-base        → CRDs and cluster resources
Wave 2: istiod            → Control plane (2 replicas, HPA)
Wave 3: istio-cni         → Network plugin (DaemonSet)
Wave 4: ztunnel           → L4 proxy (DaemonSet)
Wave 5: observability     → Kiali, Prometheus
```

## 📈 Monitoring

### Metrics Endpoints
- Istiod: `http://istiod:15014/metrics`
- Ztunnel: `http://ztunnel:15020/stats/prometheus`
- Kiali: `http://kiali:20001`
- Prometheus: `http://prometheus:9090`

### Key Metrics to Monitor
- `pilot_xds_pushes` - Config distribution rate
- `pilot_proxy_convergence_time` - Config propagation time
- `ztunnel_connections_opened_total` - Connection rate
- Resource usage (CPU/Memory per component)

## 🔧 Customization

### Adjust for Cluster Size

#### Small Cluster (< 50 nodes)
```yaml
# istiod-values.yaml
pilot:
  replicaCount: 2
  autoscaleMax: 3
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
```

#### Large Cluster (> 200 nodes)
```yaml
# istiod-values.yaml
pilot:
  replicaCount: 3
  autoscaleMax: 10
  resources:
    requests:
      cpu: 2000m
      memory: 4Gi
```

### Enable Strict mTLS
```bash
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
EOF
```

## 🛠️ Maintenance

### Update Istio Version
1. Update `targetRevision` in ArgoCD apps
2. Test in staging environment
3. Update control plane (istiod) first
4. Then update data plane (ztunnel, CNI)
5. Verify with `istioctl version`

### Scale Istiod
```bash
# Manual scaling
kubectl scale deployment istiod -n istio-system --replicas=3

# Or update HPA
kubectl edit hpa istiod -n istio-system
```

### Check Health
```bash
# Component status
istioctl proxy-status

# Configuration validation
istioctl analyze -A

# Resource usage
kubectl top pods -n istio-system
```

## 🆘 Troubleshooting

### Istiod Issues
```bash
# Check logs
kubectl logs -n istio-system -l app=istiod --tail=100

# Check config distribution
istioctl proxy-status

# Validate config
istioctl analyze -A
```

### Ztunnel Issues
```bash
# Check DaemonSet status
kubectl get ds ztunnel -n istio-system

# View logs
kubectl logs -n istio-system -l app=ztunnel

# Check node coverage
kubectl get pods -n istio-system -l app=ztunnel -o wide
```

### ArgoCD Sync Issues
```bash
# Check application status
kubectl get applications -n argocd

# Detailed sync info
kubectl describe application istiod -n argocd

# Force sync
argocd app sync platforms --force
```

## 📚 Documentation

- **[PRODUCTION-BEST-PRACTICES.md](PRODUCTION-BEST-PRACTICES.md)** - Complete production guide with detailed explanations
- **[DEPLOYMENT-GUIDE.md](DEPLOYMENT-GUIDE.md)** - Quick reference for deployment and verification
- [Official Istio Docs](https://istio.io/latest/docs/)
- [Ambient Mesh Guide](https://istio.io/latest/docs/ambient/)

## 🎓 Key Benefits of This Setup

### vs Default Istio
- ✅ **50% less resource usage** - Ambient mode vs sidecars
- ✅ **Zero-downtime upgrades** - No pod restarts needed
- ✅ **Faster pod startup** - No sidecar injection delay
- ✅ **Production-grade HA** - Multiple replicas with auto-scaling

### vs Manual Deployment
- ✅ **GitOps-driven** - Single source of truth
- ✅ **Automated sync** - Self-healing with ArgoCD
- ✅ **Version controlled** - Full audit trail
- ✅ **Easy rollback** - Revert to any previous state

## 🔐 Security Considerations

- Using distroless images reduces attack surface
- Minimal Linux capabilities (NET_ADMIN, NET_RAW only)
- Namespace isolation for system components
- mTLS ready for service-to-service encryption
- Network policies can be added for additional isolation

## 📞 Support & Contributing

- **Issues**: [GitHub Issues](https://github.com/ravindravarigalla786/istio-system/issues)
- **Istio Community**: [Istio Slack](https://istio.slack.com)
- **ArgoCD Docs**: [ArgoCD Documentation](https://argo-cd.readthedocs.io)

## 📄 License

This configuration is provided as-is for production use. Adjust according to your organization's requirements.

---

**Version**: 2.0  
**Istio**: 1.28.3 (Ambient mode)  
**Last Updated**: February 1, 2026  
**Status**: Production-ready ✅

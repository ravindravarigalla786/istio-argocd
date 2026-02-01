# Production Deployment Quick Reference

## 🚀 What Changed

### Resource Configurations Updated

#### ✅ Istiod (Control Plane)
**Before**: Not configured (using defaults ~500m CPU, 2Gi memory)
**After**: Production-ready with HA
- CPU: 1000m request, 2000m limit
- Memory: 2Gi request, 4Gi limit  
- Replicas: 2-5 (auto-scaling enabled)
- Pod Disruption Budget: minAvailable=1
- Pod Anti-Affinity: Spread across nodes

#### ✅ Ztunnel (L4 Data Plane Proxy)
**Before**: Empty configuration
**After**: Optimized for production
- CPU: 200m request, 500m limit
- Memory: 512Mi request, 1Gi limit
- DaemonSet with rolling updates (maxUnavailable=1)
- Priority class: system-node-critical

#### ✅ Istio CNI
**Before**: Basic config (100m CPU, 1Gi memory)
**After**: Enhanced production config
- CPU: 100m request, 300m limit
- Memory: 512Mi request, 1Gi limit
- Additional namespace exclusions
- CNI repair enabled
- Priority class: system-node-critical

### Image Configuration

**All components now use `-distroless` images:**
```
1.28.3 → 1.28.3-distroless
```

**Benefits:**
- 80%+ reduction in CVE vulnerabilities
- Smaller image size
- No shell or package managers
- Production security standard

### ArgoCD Improvements

#### Sync Waves Added:
```
Wave 0: root-app
Wave 1: istio-base (CRDs)
Wave 2: istiod (control plane)
Wave 3: istio-cni
Wave 4: ztunnel
Wave 5: kiali, prometheus
```

#### Automated Sync Enabled:
- Self-healing enabled
- Manual prune for safety
- Retry logic with exponential backoff
- Ignore differences for HPA metrics

## 📋 Deployment Steps

### 1. Review Changes
```bash
cd c:\Users\vravindrababu\argocd\istio-system
git diff
```

### 2. Commit and Push
```bash
git add .
git commit -m "feat: production-ready Istio configuration with HA and resource optimization"
git push origin main
```

### 3. Apply Root Application (if not already applied)
```bash
kubectl apply -f argocd/root-app.yaml
```

### 4. Monitor ArgoCD Sync
```bash
# Watch applications sync
kubectl get applications -n argocd -w

# Or use ArgoCD CLI
argocd app list
argocd app sync platforms
```

### 5. Verify Deployments
```bash
# Check istiod replicas
kubectl get deployment istiod -n istio-system

# Check DaemonSets
kubectl get ds -n istio-system

# Verify pods are running
kubectl get pods -n istio-system
```

### 6. Validate Resource Configuration
```bash
# Check istiod resources
kubectl get deployment istiod -n istio-system -o yaml | grep -A 6 resources:

# Check HPA
kubectl get hpa -n istio-system

# Check PDB
kubectl get pdb -n istio-system
```

## 🔍 Verification Commands

### Resource Usage
```bash
# Current resource usage
kubectl top pods -n istio-system

# Resource requests/limits
kubectl describe deployment istiod -n istio-system | grep -A 4 Limits
```

### High Availability
```bash
# Check replicas
kubectl get deployment istiod -n istio-system

# Check pod distribution across nodes
kubectl get pods -n istio-system -o wide

# Verify PDB
kubectl get pdb -n istio-system -o yaml
```

### Image Verification
```bash
# Check image tags
kubectl get pods -n istio-system -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
```

### ArgoCD Status
```bash
# Check sync status
kubectl get applications -n argocd

# Get detailed app info
kubectl describe application istiod -n argocd
```

## 📊 Expected Resource Footprint

### Control Plane (Istiod)
- **Idle**: ~800m CPU, 1.5Gi memory (per replica)
- **Active**: ~1.5 CPU, 3Gi memory (per replica)
- **Total** (2 replicas): 1.6-3 CPU, 3-6Gi memory

### Data Plane (per node)
- **Ztunnel**: ~150-300m CPU, 400-800Mi memory
- **Istio CNI**: ~50m CPU, 200Mi memory (during init only)

### Example: 10-node cluster
- **Control Plane**: ~3 CPU, ~6Gi
- **Data Plane**: ~2 CPU, ~5Gi
- **Total Istio**: ~5 CPU, ~11Gi

Compare to sidecar mode with 100 pods:
- **Sidecars**: ~10 CPU, ~12.5Gi
- **Savings**: 50% CPU, 12% memory

## ⚠️ Important Notes

### Before Deploying to Production

1. **Test in Staging First**
   - Deploy to non-production cluster
   - Run load tests
   - Monitor for 24-48 hours

2. **Adjust Resource Limits Based on Cluster Size**
   - Small cluster (< 50 nodes): Use lower limits
   - Large cluster (> 200 nodes): Use higher limits
   - See PRODUCTION-BEST-PRACTICES.md for specifics

3. **Monitoring Setup**
   - Ensure Prometheus is scraping metrics
   - Set up alerts for resource usage
   - Configure log aggregation

4. **Backup Current Config**
   ```bash
   # Export current istio configuration
   kubectl get all -n istio-system -o yaml > istio-backup.yaml
   ```

### Rollback Procedure

If issues occur:
```bash
# Rollback via ArgoCD
argocd app rollback platforms <REVISION>

# Or manual rollback
argocd app sync platforms --revision <PREVIOUS_COMMIT>

# Or from backup
kubectl apply -f istio-backup.yaml
```

## 🎯 Next Steps

### Immediate (Week 1)
- [ ] Review and test in staging
- [ ] Adjust resource limits for your cluster size
- [ ] Set up monitoring dashboards
- [ ] Configure alerts

### Short-term (Month 1)
- [ ] Implement network policies
- [ ] Set up mTLS enforcement
- [ ] Configure authorization policies
- [ ] Document runbooks

### Long-term (Quarter 1)
- [ ] Capacity planning based on actual usage
- [ ] Performance tuning
- [ ] Disaster recovery testing
- [ ] Upgrade planning

## 📞 Support

### Istio Issues
- Check logs: `kubectl logs -n istio-system -l app=istiod`
- Run diagnostics: `istioctl analyze -A`
- Bug tracker: https://github.com/istio/istio/issues

### ArgoCD Issues
- Check application status: `kubectl describe application <name> -n argocd`
- View sync errors: `argocd app get <name>`
- Logs: `kubectl logs -n argocd -l app.kubernetes.io/name=argocd-application-controller`

## 📚 Documentation Files

- **PRODUCTION-BEST-PRACTICES.md** - Comprehensive guide with all details
- **README.md** - Original project documentation
- **This file** - Quick reference for deployment

---

**Configuration Version**: 2.0  
**Last Updated**: February 1, 2026  
**Status**: Production-ready ✅

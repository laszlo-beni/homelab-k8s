# homelab-k8s

Kubernetes cluster for my home lab, built from scratch with kubeadm on Proxmox VE. I use it to run self-hosted services and to practise for the CKA exam. The services were migrated here from a Docker/Portainer setup.

## Architecture

```
Proxmox VE host ("power")
├── k8s-cp   control plane  (VM, Ubuntu)
└── k8s-w1   worker         (VM, Ubuntu)

Cluster
├── CNI:            Cilium 1.19 (Helm)
├── Load balancer:  MetalLB, L2 mode, pool 192.168.21.210-220
├── Ingress:        Traefik v3 (Helm)
├── Storage:        local-path-provisioner (default StorageClass)
└── Apps
    ├── it-tools   stateless, 2 replicas          → 192.168.21.210
    ├── homebox    Deployment + PVC + Secret      → 192.168.21.212
    └── tandoor    Deployment + PostgreSQL StatefulSet + 3 PVCs + Secret → 192.168.21.213
```

Kubernetes v1.35, provisioned with kubeadm.

## Repository layout

```
apps/<app>/        Namespace, Deployment/StatefulSet, Service, PVC, ConfigMap manifests
                   secret-*.example.yaml: Secret templates with placeholder values
infra/metallb/     IPAddressPool and L2Advertisement
infra/cilium/      Helm values
infra/traefik/     Helm values
cluster/           kubeadm ClusterConfiguration, node list, versions
```

## Deploying an app

Secrets are not stored in this repository. Copy the example, fill in real values, then apply:

```bash
cp apps/tandoor/secret-tandoor-secrets.example.yaml /tmp/tandoor-secret.yaml
# edit /tmp/tandoor-secret.yaml and replace every CHANGE_ME
kubectl apply -f apps/tandoor/namespace.yaml
kubectl apply -f /tmp/tandoor-secret.yaml
kubectl apply -f apps/tandoor/
```

## Migration from Docker/Portainer

| App | Notes |
| --- | --- |
| it-tools | Stateless smoke test for the cluster, MetalLB and networking |
| homebox | Single container with persistent volume; auth pepper moved into a Kubernetes Secret |
| tandoor | Django app + PostgreSQL. Database moved to a StatefulSet with its own PVC; media copied over with `kubectl cp` |

Services that depend on custom ARM64 images (my own apps) are next, once a container registry is in place (planned: GitHub Container Registry with a GitHub Actions build).

## Troubleshooting notes

**Pods could not complete TLS handshakes to the internet.** Plain HTTP and DNS worked, HTTPS hung. Cause: MTU mismatch. The path MTU to the internet is about 1460 bytes (double NAT behind the ISP router), smaller than the 1500 the nodes and the CNI assumed, so large TLS packets were dropped. Fix: measured the path MTU with DF-bit pings, set the WAN MTU on the MikroTik router and added MSS clamping.

**Broken IPv6 from router advertisements.** Nodes picked up IPv6 addresses and routes from router advertisements that had no working upstream, so some connections tried IPv6 first and timed out. Fixed with sysctl and netplan settings on the nodes.

**Service link environment variables broke Tandoor.** Kubernetes injects variables such as `TANDOOR_PORT=tcp://…` for every Service in the namespace, which clashed with the app's own `TANDOOR_PORT` setting. Fixed with `enableServiceLinks: false` on the Deployment.

## Roadmap

- [ ] Local or GHCR-based container registry for my own images
- [ ] Migrate drive-vault and dzsipster
- [ ] GitOps (Argo CD or Flux) instead of manual `kubectl apply`
- [ ] Monitoring with Prometheus and Grafana
- [ ] Sealed Secrets or SOPS so encrypted secrets can live in Git

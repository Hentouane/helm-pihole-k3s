# helm-pihole-k3s
A simple helm chart to deploy a pihole inside a k3s cluster. Can be used as an external DNS server.

## Pre-requesite
Uses traefik for it's ingress. Leave value piHoleHostname empty if not needed.

### Web password (optional)
Store it in a Secret and point `webPassword.existingSecret` at it (sets `FTLCONF_webserver_api_password`, Pi-hole v6):
```
kubectl -n pihole create secret generic pihole-web --from-literal=password=<PASSWORD>
helm -n pihole install pihole . --set webPassword.existingSecret=pihole-web
```
If unset, Pi-hole keeps the password already stored in its PVC.

## Installation
Run command:
``` 
helm -n pihole install pihole . --create-namespace
```

## Upgrade
```
helm -n pihole upgrade pihole .
```

## Homelab deployment (ArgoCD)
On the homelab cluster this chart is deployed by ArgoCD from
[hentouane-k3s-homelab-gitops](https://github.com/Hentouane/hentouane-k3s-homelab-gitops) (`apps/pihole.yaml`, `values/pihole.yaml`).
Don't `helm upgrade`/`helm uninstall` it there; change the gitops repo instead.
The pihole PVC carry `helm.sh/resource-policy: keep` and ArgoCD `Prune=false,Delete=false`, so they survive uninstall/prune.
Images are pinned; bump them deliberately in `values.yaml`.

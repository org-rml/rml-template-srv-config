# rml-template-srv-config

Template de repositório de configuração GitOps para serviços `rml-srv-*`.  
Usado em conjunto com ArgoCD para deploy em múltiplos environments (DEV / HOM / PRD).

---

## Estrutura

```
dev/
  deployment.yaml   ← image tag atualizada pelo CI automaticamente
  service.yaml
  configmap.yaml    ← variáveis não-sensíveis por env
hom/
  deployment.yaml
  service.yaml
  configmap.yaml
prd/
  deployment.yaml
  service.yaml
  configmap.yaml
argocd/
  app-dev.yaml      ← ArgoCD Application por environment
  app-hom.yaml
  app-prd.yaml
```

## Como usar

1. Use este repositório como template no GitHub
2. Renomeie para `SERVICE_NAME-config` (ex: `rml-srv-auth-sovarais-config`)
3. Substitua `SERVICE_NAME`, `SERVICE_PORT`, `DB_NAME` nos manifests
4. Configure secrets K8s fora do repositório (Vault / Sealed Secrets / External Secrets)
5. Aplique os ArgoCD Applications no cluster

## Convenção de namespaces

| Environment | Namespace K8s        |
|-------------|----------------------|
| DEV         | `sovarais-dev`       |
| HOM         | `sovarais-hom`       |
| PRD         | `sovarais-prd`       |

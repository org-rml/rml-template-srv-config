# rml-template-srv-config

Template de repositório de configuração para serviços `rml-srv-*`.  
Fluxo padrão: `sandbox` (homologação) e `production` (produção), com opção de evoluir para GitOps/ArgoCD no futuro.

---

## Estrutura

```
values.yaml          ← parâmetros de ambiente (defaults para sandbox)
values-version.yaml  ← tag da imagem atualizada pelo CI
.github/workflows/
  check-config.yaml  ← valida chart em PR para sandbox/production
  triggerapp.yaml    ← dispara evento para o repositório da aplicação
```

## Como usar

1. Use este repositório como template no GitHub
2. Renomeie para `SERVICE_NAME-config` (ex: `rml-srv-auth-sovarais-config`)
3. Substitua `SERVICE_NAME`, `SERVICE_PORT`, `DB_NAME` nos arquivos de values
4. Mantenha branch `sandbox` para validação e `production` para produção
5. (Opcional) Quando evoluir para GitOps, adicione a pasta `argocd/` com as Applications

## Convenção de namespaces

| Environment | Namespace K8s        |
|-------------|----------------------|
| HOM         | `sovarais-hom`       |
| PRD         | `sovarais-prd`       |

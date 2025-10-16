
### Comandos importantes (usados em ambas as vertentes)

- Deleção de custer
```
kind delete cluster --name certmanager-demo
```

- Criação de cluster
```
kind create cluster --config kind-config.yaml
```

- Configuração do cluster
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.yaml
kubectl wait --for=condition=Ready pod --all -n cert-manager --timeout=20s
kubectl apply -f cluster-issuer.yaml
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl apply -f nginx-ingress.yaml
kubectl apply -f certificate.yaml
```

**Este é o estado atual do cluster, até o momento.**

- Backup das configurações
```
mkdir backup
kubectl get crd -o name | grep cert-manager | xargs -I {} kubectl get {} -o yaml > backup/crds-backup.yaml
kubectl get issuers,clusterissuers -A -o yaml > backup/issuers-backup.yaml
kubectl get certificates -A -o yaml > backup/certificates-backup.yaml
kubectl get secrets -A -o yaml > backup/secrets-backup.yaml
<!-- kubectl get orders.acme.cert-manager.io -A -o yaml > backup/orders-backup.yaml -->
<!-- kubectl get challenges.acme.cert-manager.io -A -o yaml > backup/challenges-backup.yaml -->
<!-- kubectl get namespace cert-manager -o yaml > backup/namespace-backup.yaml -->
```

- Deleção do namespace
```
kubectl delete namespace cert-manager
```

- Resolução dos erros (ClusterRoles, ClusterRoleBidings, etc)
```
# 1. Apagar recursos de cluster (ClusterRoles, ClusterRoleBindings)
echo "Limpando ClusterRoles e ClusterRoleBindings..."
kubectl delete clusterrole -l 'app.kubernetes.io/instance in (cert-manager)'
kubectl delete clusterrolebinding -l 'app.kubernetes.io/instance in (cert-manager)'

# 2. Apagar recursos no namespace kube-system
echo "Limpando Role e RoleBinding no kube-system..."
kubectl delete role -n kube-system -l 'app.kubernetes.io/instance in (cert-manager)'
kubectl delete rolebinding -n kube-system -l 'app.kubernetes.io/instance in (cert-manager)'

# 3. Apagar Webhooks de mutação e validação
echo "Limpando Webhooks..."
kubectl delete mutatingwebhookconfiguration -l 'app.kubernetes.io/instance in (cert-manager)'
kubectl delete validatingwebhookconfiguration -l 'app.kubernetes.io/instance in (cert-manager)'
```

- Instalação customizada de CRDs
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.crds.yaml
```

- Reinstalação do cert-manager via Helm
```
helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.18.2 \
  --values ./helm/values.yaml
```

- Validação de funcionamento da infraestrutura do cert-manager
```
kubectl get all -n cert-manager
```

- Validação de funcionamento de certificado
```
kubectl apply -f certificate.yaml

kubectl get challenges # deve-se pegar o nome do challenge advindo desta etapa

kubectl describe <nome da challenge> -n default
```

**Com isso, espera-se que em determinado momento a challenge deixe de existir, uma vez que o procedimento de verificação tenha sido bem sucedido e ela seja apagada. Em caso de erro, deve-se executar o último comando de forma a fazer um debug para melhor entendimento.**

pendências:
- adicionar o cloudflare-api-token no procedimento (estudar passar por values do helm)
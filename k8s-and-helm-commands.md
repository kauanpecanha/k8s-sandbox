
### Comandos importantes

- Deleção de custer
```
kind delete cluster --name certmanager-demo
```

- Criação de cluster
```
cd kind-cluster-helm && kind create cluster --config kind-config.yaml
```

- Configuração do cluster
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.15.0/cert-manager.yaml
kubectl wait --for=condition=Ready pod --all -n cert-manager --timeout=20s
kubectl apply -f cluster-issuer.yaml
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl apply -f nginx-ingress.yaml
```

- Resolução dos erros (ClusterRoles, ClusterRoleBidings, etc)
```
echo "--- Iniciando limpeza completa dos recursos órfãos do cert-manager ---"

# 1. Apagar recursos de cluster (ClusterRoles, ClusterRoleBindings)
echo "Limpando ClusterRoles e ClusterRoleBindings..."
kubectl delete clusterrole -l 'app in (cert-manager, cainjector, webhook)'
kubectl delete clusterrolebinding -l 'app in (cert-manager, cainjector, webhook)'

# 2. Apagar Webhooks de mutação e validação
echo "Limpando Webhooks..."
kubectl delete mutatingwebhookconfiguration -l 'app in (cert-manager, cainjector, webhook)'
kubectl delete validatingwebhookconfiguration -l 'app in (cert-manager, cainjector, webhook)'

# 3. Apagar recursos no namespace kube-system
echo "Limpando Role e RoleBinding no kube-system..."
kubectl delete role -n kube-system -l 'app in (cert-manager, cainjector, webhook)'
kubectl delete rolebinding -n kube-system -l 'app in (cert-manager, cainjector, webhook)'

# 4. Apagar o namespace do cert-manager para limpar todo o resto
echo "Limpando o namespace cert-manager (se existir)..."
kubectl delete namespace cert-manager --ignore-not-found=true
```

- Implementando labels e annotations nos CRDs
```
# Listar todos os CRDs do cert-manager
CRDS=$(kubectl get crd -l app=cert-manager -o name)

# Iterar sobre cada CRD e aplicar a label e as annotations do Helm
for crd in $CRDS; do
  echo "Etiquetando e anotando $crd..."
  
  # Adicionar a label obrigatória
  kubectl label --overwrite $crd app.kubernetes.io/managed-by=Helm
  
  # Adicionar as annotations obrigatórias
  kubectl annotate --overwrite $crd meta.helm.sh/release-name=cert-manager
  kubectl annotate --overwrite $crd meta.helm.sh/release-namespace=cert-manager
done

echo "Todos os CRDs foram preparados para o Helm com sucesso!"
```

- Atualização do cert-manager via helm upgrade
```
helm upgrade cert-manager jetstack/cert-manager \
  --install \
  --namespace cert-manager \
  --version v1.15.0 \
  --set installCRDs=false \
  --set webhook.timeoutSeconds=30 \
  --set prometheus.enabled=false
```

- desinstalação do cert-manager via kubectl
```
kubectl delete -f https://github.com/cert-manager/cert-manager/releases/download/v1.15.0/cert-manager.yaml
```

- instalar cert-manager via helm no namespace cert-manager-helm
```
# Certifique-se de estar no namespace correto (geralmente cert-manager)
# Se o namespace não existir, o Helm pode criá-lo com --create-namespace
helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager-helm \
  --create-namespace \
  --version v1.15.0 \
  --values ./helm/values.yaml
```

- Verificação de pods
```
kubectl get pods -n cert-manager-helm
```

- fazer upgrade do cert-manager via helm, de forma que se utilize os CRDs e a última versão do cert-manager disponível
```
helm upgrade \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager-helm \
  --values ./helm/values.yaml
```
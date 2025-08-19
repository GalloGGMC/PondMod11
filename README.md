# Ponderada Escalabilidade

Você precisa ter o docker instalado e rodando na máquina, além de instalar o k3s com:

```
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$USER":"$USER" ~/.kube/config
kubectl get nodes
```

Para rodar, entre na pasta app, abra um terminal e siga os passos:

1. **Instalar a imagem:**

    `docker build -t ping-server .`

2. **Carregue a imagem no cluster:**

    ```
    docker save ping-server -o ping-server.tar

    sudo k3s ctr -n k8s.io images import ping-server.tar

    sudo k3s crictl images | grep ping-server
    ```

3. **Faça o deploy:**

    ```
    kubectl apply -f deploy.yaml
    kubectl rollout status deploy/ping-server
    ```

4. **Aplique o auto scaling (HPA):**

    ```
    kubectl apply -f hpa.yaml
    kubectl get hpa ping-server -w
    ```

Verifique se os passos foram aplicados corretamente com:

1. **Verifique o deploy:**

    ```
    kubectl top nodes
    kubectl top pods
    ```

2. **Faça o teste de auto scaling:**

    ```
    kubectl run -it --rm loadgen --restart=Never --image=alpine \
    -- sh -c 'apk add --no-cache curl >/dev/null && while true; do curl -s http://ping-server:5000/ >/dev/null; done'

    kubectl get hpa
    kubectl get deploy ping-server
    kubectl get pods -l app=ping-server -w
    ```

**OBS:** este projeto foi feito utilizando a documentação disponível no site oficial do k3s e com o uso de ferramentas generativas
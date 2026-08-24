# Kubernetes Study - Phase 3

Next.jsアプリケーションを題材に、Docker ImageをKubernetes上で実行し、Pod
/ Deployment / ReplicaSet / Service / Self-healing / Rolling
Updateなど、Kubernetesの基本を実際に操作しながら学習したリポジトリです。

Phase 2で作成したDocker
Imageを利用し、最終的に以下の構成を構築・検証しました。

``` text
Docker Image
    ↓
Kubernetes Deployment
    ↓
ReplicaSet
    ↓
Pod × 3
    ↓
Next.js Container
    ↑
Service
    ↑
kubectl port-forward
    ↑
localhost:8080
    ↑
Browser
```

------------------------------------------------------------------------

# 1. 学習目的

Phase 2では、Next.jsアプリケーションをDocker
Image化し、Containerとして実行するところまで学習しました。

Phase 3では、そのDocker
ImageをKubernetes上で実行し、以下の基本概念を実際の操作と結びつけて理解することを目的としました。

-   Pod
-   Deployment
-   ReplicaSet
-   Replica
-   Self-healing
-   Service
-   Label / Selector
-   Rolling Update
-   Rollback
-   Kubernetes YAML

------------------------------------------------------------------------

# 2. 学習環境

-   Windows 11
-   Docker Desktop
-   WSL2
-   Kubernetes v1.36.1
-   kubectl v1.36.1
-   Docker
-   Next.js
-   PowerShell

Kubernetes ClusterにはDocker
DesktopのローカルKubernetes環境を使用しました。

``` text
Windows 11
    ↓
Docker Desktop / WSL2
    ↓
Kubernetes Cluster
    ↓
Node : docker-desktop
```

------------------------------------------------------------------------

# 3. Kubernetes Clusterの確認

``` powershell
kubectl version --client
kubectl cluster-info
kubectl get nodes
```

Docker Desktop上のKubernetes Clusterが正常に起動し、Node
`docker-desktop` が `Ready` であることを確認しました。

------------------------------------------------------------------------

# 4. Podの基本

最初にnginx Imageを使用してPodを直接作成しました。

``` powershell
kubectl run nginx --image=nginx
kubectl get pods
kubectl describe pod nginx
```

PodのIP、Node、Container、Docker
Image、Container状態、Eventsなどを確認しました。

PodはKubernetesにおける最小の実行単位で、今回の構成ではPodの中でnginx
Containerが1つ動作しました。

``` text
Pod
└─ Container
```

実際のContainer起動にはNode上のkubeletやContainer Runtimeが関わります。

------------------------------------------------------------------------

# 5. Podへのアクセス

``` powershell
kubectl port-forward pod/nginx 8080:80
```

ブラウザから `http://localhost:8080`
へアクセスし、nginxが表示されることを確認しました。

------------------------------------------------------------------------

# 6. Pod単体とSelf-healing

``` powershell
kubectl delete pod nginx
kubectl get pods
```

Podを直接作成した場合、削除後にPodは復活しませんでした。

この結果から、Pod単体では削除されたPodを自動復旧する管理主体が存在しないことを確認しました。

------------------------------------------------------------------------

# 7. Deployment / ReplicaSet / Self-healing

``` powershell
kubectl create deployment nginx-deployment --image=nginx
kubectl get replicasets
```

Deploymentを作成すると、以下の構成になります。

``` text
Deployment
    ↓
ReplicaSet
    ↓
Pod
```

Deployment配下のPodを意図的に削除すると、新しいPodが自動作成されました。

``` text
Desired State
    ↓
Pod削除
    ↓
Actual Stateとの差分を検知
    ↓
新Pod作成
```

これによってSelf-healingを確認しました。

------------------------------------------------------------------------

# 8. Replica

``` powershell
kubectl scale deployment nginx-deployment --replicas=3
kubectl get pods
```

同じ役割を持つPodを3個起動しました。

Replicaとは、同じ役割を持つPodを複数個稼働させることと理解しました。

------------------------------------------------------------------------

# 9. Pod IPとService

``` powershell
kubectl get pods -o wide
```

各Podが異なるIPを持つことを確認しました。Podは再作成によってIPが変わる可能性があるため、安定した入口としてServiceを利用します。

``` powershell
kubectl expose deployment nginx-deployment --type=NodePort --port=80
kubectl get services
kubectl get endpoints nginx-deployment
```

Serviceが3つのPodを接続先として認識していることを確認しました。

※ Kubernetes v1.33以降ではv1
Endpointsはdeprecatedとなっており、EndpointSliceの利用が推奨されています。

------------------------------------------------------------------------

# 10. LabelとSelector

``` powershell
kubectl get pods --show-labels
kubectl describe service nginx-deployment
```

Podには `app=nginx-deployment`
というLabelが設定され、Service側のSelectorも `app=nginx-deployment`
となっていました。

-   Label = リソースにつける名札
-   Selector = Labelを利用して対象を選択する条件

ServiceはPod名やPod IPを直接指定するのではなく、Label /
Selectorによって接続先を特定します。

------------------------------------------------------------------------

# 11. Rolling Update

``` powershell
kubectl get deployment nginx-deployment -o wide
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
kubectl get pods
kubectl get replicasets
```

Image変更によって新しいReplicaSetが作成され、新しいPodへ段階的に入れ替わるRolling
Updateを確認しました。

``` text
Deployment
    ↓
旧ReplicaSet
    ↓
旧Pod × 3

      ↓ Rolling Update

新ReplicaSet
    ↓
新Pod × 3
```

------------------------------------------------------------------------

# 12. Rollback

``` powershell
kubectl get pods -w
kubectl rollout undo deployment/nginx-deployment
kubectl rollout status deployment/nginx-deployment
```

`kubectl get pods -w`
でPodの状態変化をリアルタイム監視し、Rollback時に新しいPodが
`Pending → ContainerCreating → Running` となり、不要になったPodが
`Terminating` となる様子を確認しました。

------------------------------------------------------------------------

# 13. Kubernetes YAML

次に、kubectlのコマンド操作だけではなくDesired
StateをYAMLとして管理しました。

``` text
k8s/
├─ deployment.yaml
└─ service.yaml
```

YAML化することで、Gitによるバージョン管理、構成レビュー、環境再現、手作業削減、Desired
Stateの明文化が可能になります。

------------------------------------------------------------------------

# 14. Next.js Deployment

Phase 2で作成したDocker Image `docker-study:latest`
をKubernetesから利用しました。

`k8s/deployment.yaml`

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nextjs-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nextjs
  template:
    metadata:
      labels:
        app: nextjs
    spec:
      containers:
        - name: nextjs
          image: docker-study:latest
          imagePullPolicy: Never
          ports:
            - containerPort: 3000
```

事前確認：

``` powershell
kubectl apply -f k8s\deployment.yaml --dry-run=client
```

Clusterへ反映：

``` powershell
kubectl apply -f k8s\deployment.yaml
```

------------------------------------------------------------------------

# 15. ImagePullBackOffのトラブルシュート

最初のDeploymentではPodが `ImagePullBackOff` になりました。

``` powershell
kubectl describe pod <Pod名>
```

Eventsから、`docker-study:latest`
のImage取得に失敗していることを確認しました。

原因は、ローカルで作成したImageを利用したかったものの、KubernetesがRegistryからImageを取得しようとしていたことでした。

そこでDeployment YAMLに、

``` yaml
imagePullPolicy: Never
```

を追加し、RegistryからPullせずNode上に存在するローカルImageを使用するよう変更しました。

再度 `kubectl apply` を実行するとNext.js Pod × 3がすべて `Running`
になりました。

このトラブルを通して、Kubernetesがソースコードのフォルダを直接実行するのではなく、Docker
ImageからContainerを起動していることを理解しました。

------------------------------------------------------------------------

# 16. Next.js Service

`k8s/service.yaml`

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: nextjs-service
spec:
  selector:
    app: nextjs
  type: NodePort
  ports:
    - port: 80
      targetPort: 3000
```

通信経路は以下です。

``` text
Service :80
    ↓
targetPort :3000
    ↓
Next.js Pod
    ↓
Next.js Container :3000
```

事前確認・反映：

``` powershell
kubectl apply -f k8s\service.yaml --dry-run=client
kubectl apply -f k8s\service.yaml
kubectl get services
kubectl get endpoints nextjs-service
```

3つのNext.js
PodがServiceの接続先として認識されていることを確認しました。

------------------------------------------------------------------------

# 17. Next.jsへブラウザアクセス

``` powershell
kubectl port-forward service/nextjs-service 8080:80
```

ブラウザから `http://localhost:8080` へアクセスし、Phase
2でDocker化したNext.jsアプリケーションがKubernetes上で正常に動作していることを確認しました。

``` text
Browser
   ↓
localhost:8080
   ↓
kubectl port-forward
   ↓
nextjs-service :80
   ↓
Next.js Pod :3000
   ↓
Next.js Container
```

------------------------------------------------------------------------

# 18. Next.js環境でSelf-healingを再確認

``` powershell
kubectl get pods
kubectl delete pod <Next.js Pod名>
kubectl get pods
```

3Podのうち1Podを意図的に削除すると、新しいPodが自動作成され、再びReplica数3へ戻りました。

``` text
deployment.yaml
replicas: 3
       ↓
Pod × 3
       ↓
1Pod削除
       ↓
Actual State = 2
       ↓
ReplicaSetが差分を検知
       ↓
新Pod作成
       ↓
Actual State = 3
```

------------------------------------------------------------------------

# 19. 主な実施コマンド

  -------------------------------------------------------------------------------------------------------------------------------------
                           No. Command                                                                  内容
  ---------------------------- ------------------------------------------------------------------------ -------------------------------
                             1 `kubectl version --client`                                               kubectlバージョン確認

                             2 `kubectl cluster-info`                                                   Cluster接続確認

                             3 `kubectl get nodes`                                                      Node確認

                             4 `kubectl run nginx --image=nginx`                                        Pod作成

                             5 `kubectl get pods`                                                       Pod確認

                             6 `kubectl describe pod nginx`                                             Pod詳細確認

                             7 `kubectl port-forward pod/nginx 8080:80`                                 Podへport-forward

                             8 `kubectl delete pod nginx`                                               Pod単体を削除

                             9 `kubectl create deployment nginx-deployment --image=nginx`               Deployment作成

                            10 `kubectl get replicasets`                                                ReplicaSet確認

                            11 `kubectl delete pod <Pod名>`                                             Self-healing確認

                            12 `kubectl scale deployment nginx-deployment --replicas=3`                 Replicaを3へ変更

                            13 `kubectl get pods -o wide`                                               Pod IPなどを確認

                            14 `kubectl expose deployment nginx-deployment --type=NodePort --port=80`   Service作成

                            15 `kubectl get services`                                                   Service確認

                            16 `kubectl get nodes -o wide`                                              Node IPなどを確認

                            17 `kubectl get endpoints nginx-deployment`                                 Service接続先確認

                            18 `kubectl port-forward service/nginx-deployment 8080:80`                  Service経由アクセス

                            19 `kubectl get pods --show-labels`                                         Label確認

                            20 `kubectl describe service nginx-deployment`                              Selector / Endpoint確認

                            21 `kubectl get deployment nginx-deployment -o wide`                        Deployment詳細確認

                            22 `kubectl set image deployment/nginx-deployment nginx=nginx:1.28`         Rolling Update

                            23 `kubectl get replicasets`                                                新旧ReplicaSet確認

                            24 `kubectl get pods -w`                                                    Podをリアルタイム監視

                            25 `kubectl rollout undo deployment/nginx-deployment`                       Rollback

                            26 `kubectl rollout status deployment/nginx-deployment`                     Rollout完了確認

                            27 `docker images`                                                          ローカルDocker Image確認

                            28 `kubectl apply -f k8s\deployment.yaml --dry-run=client`                  Deployment YAML事前確認

                            29 `kubectl apply -f k8s\deployment.yaml`                                   Deployment YAML反映

                            30 `kubectl describe pod <Pod名>`                                           ImagePullBackOff調査

                            31 `kubectl apply -f k8s\service.yaml --dry-run=client`                     Service YAML事前確認

                            32 `kubectl apply -f k8s\service.yaml`                                      Service YAML反映

                            33 `kubectl get endpoints nextjs-service`                                   Next.js Service接続先確認

                            34 `kubectl port-forward service/nextjs-service 8080:80`                    Next.jsへアクセス

                            35 `kubectl delete pod <Next.js Pod名>`                                     Next.js環境でSelf-healing確認
  -------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 20. DockerとKubernetesの関係

Phase 2では、

``` text
Source Code
    ↓
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
Container
```

までを実施しました。

Phase 3では、そのDocker Imageを利用して、

``` text
Docker Image
    ↓
Kubernetes
    ↓
Deployment
    ↓
ReplicaSet
    ↓
Pod
    ↓
Container
```

として管理しました。

DockerがImage /
Containerを作成・実行する技術であるのに対し、Kubernetesは複数のContainerをPod単位で配置・維持・更新するためのオーケストレーション基盤であると理解しました。

------------------------------------------------------------------------

# 21. VMwareとの比較

VMware環境では、

``` text
Physical Server
    ↓
Hypervisor
    ↓
VM
    ↓
Guest OS
    ↓
Application
```

という構成になります。

ContainerではGuest
OSをContainerごとに持たず、ホスト側のKernelを共有するため、VMより軽量で高速に起動できます。

Kubernetesは、この軽量なContainerを複数起動、自動復旧、更新、ネットワーク接続、Desired
State維持などを含めて管理します。

VMwareで複数WebサーバーVMを冗長化し、ロードバランサ配下で運用する考え方と似ている部分がありますが、KubernetesではPodの生成・削除・Replica管理・Rolling
Updateなどを宣言的に自動管理できます。

------------------------------------------------------------------------

# 22. Phase 3で理解したこと

-   PodはKubernetesの最小実行単位
-   Podの中でContainerが動作する
-   Containerの実際の起動にはNode上のkubelet / Container Runtimeが関わる
-   DeploymentはPodのDesired Stateを管理する
-   ReplicaSetは指定されたReplica数を維持する
-   Pod単体では削除後に自動復旧しない
-   Deployment配下ではSelf-healingによってPodが再作成される
-   PodはそれぞれIPを持つが、再作成によってIPが変わる可能性がある
-   ServiceはPod群への安定した入口を提供する
-   LabelとSelectorによってServiceやDeploymentが対象Podを特定する
-   Rolling Updateではサービスを維持しながらPodを段階的に入れ替えられる
-   以前のRevisionへRollbackできる
-   Kubernetes YAMLによってDesired Stateをコードとして管理できる
-   `kubectl apply`によってYAMLのDesired StateをClusterへ反映できる
-   Docker ImageをKubernetesから利用してPod内のContainerを起動できる
-   ImagePullBackOffではPodのEventsから原因を切り分けられる
-   Docker
    Desktopのローカル学習環境では`imagePullPolicy: Never`を利用してローカルImageを使用できる
-   DockerとKubernetesは競合する技術ではなく、Docker Image /
    Containerの知識の上にKubernetesによるオーケストレーションが加わる

------------------------------------------------------------------------

# 23. Phase 3 最終成果

Phase 2で作成したNext.js Docker Imageを利用し、

``` text
Docker Image
    ↓
Kubernetes
    ↓
Deployment
    ↓
ReplicaSet
    ↓
Pod × 3
    ↓
Next.js Container
    ↑
Service
    ↑
Browser
```

という構成を構築しました。

また、Replica管理、Self-healing、ServiceによるPodへの接続、Label /
Selector、Rolling
Update、Rollback、YAMLによる宣言的管理、ImagePullBackOffのトラブルシュートまで実際に検証しました。

Phase 3を通して、

> Docker
> Imageを利用してKubernetes上にNext.jsアプリケーションをPodとして起動し、Deployment
> /
> ReplicaSetによるReplica管理とSelf-healing、Serviceによるネットワーク公開、Rolling
> Update / Rollback、YAMLによるDesired State管理を構築・検証した。

と説明できる状態を目標としました。

------------------------------------------------------------------------

# Next Phase

## Phase 4：Terraform

次はTerraformによるInfrastructure as Code（IaC）を実践し、Terraform /
HCL / Provider / Resource / State / Plan / Apply / Destroy / Desired
State / CloudFormationとの違いなどを学習します。

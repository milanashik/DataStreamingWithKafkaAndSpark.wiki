> Important: This chart repo https://github.com/confluentinc/cp-helm-charts/issues/334 is outdated. And we got different issues to install this with Kubernetes

> https://github.com/confluentinc/cp-helm-charts/issues/336 

> For now, we are just using docker for our project.

Let's start from the beginning (fresh installation if not installed already):
Check virtualization is enabled in BIOS in OSX / macOS
```
Milans-MacBook-Air:etc milanbhandari$ sysctl -a | grep machdep.cpu.features | grep VMX
machdep.cpu.features: FPU VME DE PSE TSC MSR PAE MCE CX8 APIC SEP MTRR PGE MCA CMOV PAT PSE36 CLFSH DS ACPI MMX FXSR SSE SSE2 SS HTT TM PBE SSE3 PCLMULQDQ DTES64 MON DSCPL VMX SMX EST TM2 SSSE3 FMA CX16 TPR PDCM SSE4.1 SSE4.2 x2APIC MOVBE POPCNT AES PCID XSAVE OSXSAVE SEGLIM64 TSCTMR AVX1.0 RDRAND F16C
```

Install the following items:

- docker for mac

- VM Box

- kubectl

- minikube

```
brew update && brew install kubectl && brew cask install docker minikube virtualbox
```
This quick installation is obtained from https://gist.github.com/kevin-smets/b91a34cea662d0c523968472a81788f7.

verify:
```
Milans-MacBook-Air:etc milanbhandari$ docker --version
Docker version 19.03.2, build 6a30dfc
Milans-MacBook-Air:etc milanbhandari$ docker-compose --version 
docker-compose version 1.24.1, build 4667896b
Milans-MacBook-Air:etc milanbhandari$ docker-machine --version
docker-machine version 0.16.2, build bd45ab13
Milans-MacBook-Air:etc milanbhandari$ minikube version
minikube version: v1.4.0
commit: 7969c25a98a018b94ea87d949350f3271e9d64b6
Milans-MacBook-Air:etc milanbhandari$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"16", GitVersion:"v1.16.0", GitCommit:"2bd9643cee5b3b3a5ecbd3af49d09018f0773c77", GitTreeState:"clean", BuildDate:"2019-09-19T13:57:45Z", GoVersion:"go1.12.9", Compiler:"gc", Platform:"darwin/amd64"}
```

```
Milans-MacBook-Air:etc milanbhandari$ minikube start --vm-driver=hyperkit
😄  minikube v1.4.0 on Darwin 10.14.6
💾  Downloading driver docker-machine-driver-hyperkit:
    > docker-machine-driver-hyperkit.sha256: 65 B / 65 B [---] 100.00% ? p/s 0s
    > docker-machine-driver-hyperkit: 28.85 MiB / 28.85 MiB  100.00% 7.77 MiB p
🔑  The 'hyperkit' driver requires elevated permissions. The following commands will be executed:

    $ sudo chown root:wheel /Users/milanbhandari/.minikube/bin/docker-machine-driver-hyperkit 
    $ sudo chmod u+s /Users/milanbhandari/.minikube/bin/docker-machine-driver-hyperkit 


Password:
💿  Downloading VM boot image ...
    > minikube-v1.4.0.iso.sha256: 65 B / 65 B [--------------] 100.00% ? p/s 0s
    > minikube-v1.4.0.iso: 135.73 MiB / 135.73 MiB [-] 100.00% 6.95 MiB p/s 20s
🔥  Creating hyperkit VM (CPUs=2, Memory=2000MB, Disk=20000MB) ...
🐳  Preparing Kubernetes v1.16.0 on Docker 18.09.9 ...
💾  Downloading kubelet v1.16.0
💾  Downloading kubeadm v1.16.0
🚜  Pulling images ...
🚀  Launching Kubernetes ... 
⌛  Waiting for: apiserver proxy etcd scheduler controller dns
🏄  Done! kubectl is now configured to use "minikube"

Milans-MacBook-Air:etc milanbhandari$ kubectl version
Client Version: version.Info{Major:"1", Minor:"16", GitVersion:"v1.16.0", GitCommit:"2bd9643cee5b3b3a5ecbd3af49d09018f0773c77", GitTreeState:"clean", BuildDate:"2019-09-19T13:57:45Z", GoVersion:"go1.12.9", Compiler:"gc", Platform:"darwin/amd64"}
Server Version: version.Info{Major:"1", Minor:"16", GitVersion:"v1.16.0", GitCommit:"2bd9643cee5b3b3a5ecbd3af49d09018f0773c77", GitTreeState:"clean", BuildDate:"2019-09-18T14:27:17Z", GoVersion:"go1.12.9", Compiler:"gc", Platform:"linux/amd64"}
```

```
Milans-MacBook-Air:etc milanbhandari$ kubectl get nodes
NAME       STATUS   ROLES    AGE    VERSION
minikube   Ready    master   5m9s   v1.16.0
```


```
Milans-MacBook-Air:etc milanbhandari$ kubectl config use-context minikube
Switched to context "minikube".
Milans-MacBook-Air:etc milanbhandari$ 
Milans-MacBook-Air:etc milanbhandari$ 
Milans-MacBook-Air:etc milanbhandari$ minikube status
host: Running
kubelet: Running
apiserver: Running
kubectl: Correctly Configured: pointing to minikube-vm at 192.168.64.2
Milans-MacBook-Air:etc milanbhandari$ 
```

```
eval $(minikube docker-env)
```
Now, let's use a docker-compose file from confluent and deploy it in Kubernetes.

### Kompose
Kompose is a conversion tool for Docker Compose to container orchestrators such as Kubernetes.

http://kompose.io/

https://kubernetes.io/docs/tasks/configure-pod-container/translate-compose-kubernetes/

Installation:
```
Milans-MacBook-Air:cp-all-in-one milanbhandari$ brew install kompose
```

Go to the directory that has .yml file and enter following command:
```
Milans-MacBook-Air:cp-all-in-one milanbhandari$ kompose convert
WARN Unsupported depends_on key - ignoring        
WARN Volume mount on the host "/Users/milanbhandari/Documents/GrandChallenge/jars" isn't supported - ignoring path on the host 
INFO Kubernetes file "broker-service.yaml" created 
INFO Kubernetes file "connect-service.yaml" created 
INFO Kubernetes file "control-center-service.yaml" created 
INFO Kubernetes file "ksql-server-service.yaml" created 
INFO Kubernetes file "rest-proxy-service.yaml" created 
INFO Kubernetes file "schema-registry-service.yaml" created 
INFO Kubernetes file "zookeeper-service.yaml" created 
INFO Kubernetes file "broker-deployment.yaml" created 
INFO Kubernetes file "connect-deployment.yaml" created 
INFO Kubernetes file "connect-claim0-persistentvolumeclaim.yaml" created 
INFO Kubernetes file "control-center-deployment.yaml" created 
INFO Kubernetes file "kafka-cryptocoin-deployment.yaml" created 
INFO Kubernetes file "ksql-cli-deployment.yaml" created 
INFO Kubernetes file "ksql-datagen-deployment.yaml" created 
INFO Kubernetes file "ksql-server-deployment.yaml" created 
INFO Kubernetes file "rest-proxy-deployment.yaml" created 
INFO Kubernetes file "schema-registry-deployment.yaml" created 
INFO Kubernetes file "zookeeper-deployment.yaml" created 
```

Modify all  deploment.yaml file from this list. It should look like (check bold texts which are modified one)
```
apiVersion: apps/v1  //modified here
kind: Deployment
metadata:
  annotations:
    kompose.cmd: kompose convert
    kompose.version: 1.18.0 ()
  creationTimestamp: null
  labels:
    io.kompose.service: zookeeper
  name: zookeeper
spec:
  replicas: 1
  strategy: {}
 //added selector
  selector:
    matchLabels:
      io.kompose.service: zookeeper
  template:
    metadata:
      creationTimestamp: null
      labels:
        io.kompose.service: zookeeper
    spec:
      containers:
      - env:
        - name: ZOOKEEPER_CLIENT_PORT
          value: "2181"
        - name: ZOOKEEPER_TICK_TIME
          value: "2000"
        image: confluentinc/cp-zookeeper:5.3.0
        name: zookeeper
        ports:
        - containerPort: 2181
        resources: {}
      hostname: zookeeper
      restartPolicy: Always
status: {}

``` 

After updating every deployment.yaml file, run the following command
```
kubectl apply -f zookeeper-service.yaml
kubectl apply -f broker-service.yaml
kubectl apply -f schema-registry-service.yaml
kubectl apply -f rest-proxy-service.yaml
kubectl apply -f ksql-server-service.yaml
kubectl apply -f control-center-service.yaml
kubectl apply -f connect-service.yaml
kubectl apply -f zookeeper-deployment.yaml
kubectl apply -f broker-deployment.yaml
kubectl apply -f schema-registry-deployment.yaml
kubectl apply -f rest-proxy-deployment.yaml
kubectl apply -f ksql-server-deployment.yaml
kubectl apply -f schema-registry-deployment.yaml
kubectl apply -f control-center-deployment.yaml
kubectl apply -f connect-deployment.yaml
kubectl apply -f ksql-cli-deployment.yaml
kubectl apply -f connect-claim0-persistentvolumeclaim.yaml
```

Launch `minikube dashboard` and see deployments, pods, and services there.

To get information about space
```
Milans-MacBook-Air:cp-all-in-one milanbhandari$ minikube ssh
                         _             _            
            _         _ ( )           ( )           
  ___ ___  (_)  ___  (_)| |/')  _   _ | |_      __  
/' _ ` _ `\| |/' _ `\| || , <  ( ) ( )| '_`\  /'__`\
| ( ) ( ) || || ( ) || || |\`\ | (_) || |_) )(  ___/
(_) (_) (_)(_)(_) (_)(_)(_) (_)`\___/'(_,__/'`\____)

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           1.8G  430M  1.3G  25% /
devtmpfs        907M     0  907M   0% /dev
tmpfs           972M     0  972M   0% /dev/shm
tmpfs           972M   30M  942M   4% /run
tmpfs           972M     0  972M   0% /sys/fs/cgroup
tmpfs           972M  280K  972M   1% /tmp
/dev/vda1        17G  5.5G  9.8G  37% /mnt/vda1
```




***



***

### Helm (Alternative way)

We tried this as Confluent is suggesting to use it. Some reference sites for this:

https://www.confluent.io/confluent-operator

https://www.confluent.io/blog/getting-started-apache-kafka-kubernetes/

https://helm.sh/docs/using_helm/#installing-helm

Helm is an open source packaging tool that helps you install applications and services on Kubernetes.

```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ kubectl config current-context
minikube
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ brew install kubernetes-helm
Updating Homebrew...
==> Auto-updated Homebrew!
Updated 2 taps (homebrew/core and homebrew/cask).
==> Updated Formulae
angular-cli ✔         cake                  doctl                 go                    gst-plugins-good      jenkins               mono                  telegraf              wtf
mosquitto ✔           calicoctl             erlang                godep                 gst-plugins-ugly      jfrog-cli-go          paket                 terraformer           yarn
afl-fuzz              cimg                  evince                grakn                 gst-python            knot                  php-code-sniffer      ucloud                youtube-dl
ammonite-repl         cocoapods             exploitdb             gst-editing-services  gst-rtsp-server       kops                  rabbitmq              wabt                  zola
aws-okta              crystal               ffmpeg                gst-libav             gst-validate          maxwell               recon-ng              webpack
azure-cli             dbmate                geographiclib         gst-plugins-bad       gstreamer             micronaut             sonobuoy              wiremock-standalone
bit                   devspace              git-annex             gst-plugins-base      istioctl              minio                 src                   wskdeploy

==> Downloading https://homebrew.bintray.com/bottles/kubernetes-helm-2.14.3.mojave.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/35/35424b638f34e451a572959e2548c97a18589a97e997053f4c25e39511e17ac8?__gda__=exp=1569809130~hmac=c77f9ce2f97828a03d060c8f3d7d403e3aca206452eafe1a7a3e58ade5c9
######################################################################## 100.0%
==> Pouring kubernetes-helm-2.14.3.mojave.bottle.tar.gz
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d

zsh completions have been installed to:
  /usr/local/share/zsh/site-functions
==> Summary
🍺  /usr/local/Cellar/kubernetes-helm/2.14.3: 51 files, 91.6MB
```
From the tutorial: https://docs.confluent.io/current/installation/operator/co-deployment.html
Create an RBAC service account.
```
kubectl create serviceaccount tiller -n kube-system
```
Bind the cluster-admin role to the service account.
```
kubectl create clusterrolebinding tiller --clusterrole=cluster-admin --serviceaccount kube-system:tiller
```
Install Tiller with the service account enabled.
```
helm init --service-account tiller
(if you get an error, try this instead)
helm init --service-account tiller --output yaml | sed 's@apiVersion: extensions/v1beta1@apiVersion: apps/v1@' | sed 's@  replicas: 1@  replicas: 1\n  selector: {"matchLabels": {"app": "helm", "name": "tiller"}}@' | kubectl apply -f -

```

```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm repo add confluent https://confluentinc.github.io/cp-helm-charts/
"confluent" has been added to your repositories
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Skip local chart repository
...Successfully got an update from the "confluent" chart repository
...Successfully got an update from the "confluentinc" chart repository
...Successfully got an update from the "stable" chart repository
Update Complete.
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm search cp-helm-charts
NAME                       	CHART VERSION	APP VERSION	DESCRIPTION                           
confluent/cp-helm-charts   	0.1.0        	1.0        	A Helm chart for Confluent Open Source
confluentinc/cp-helm-charts	0.1.0        	1.0        	A Helm chart for Confluent Open Source
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm install confluent/cp-helm-charts
NAME:   melting-wasp
LAST DEPLOYED: Sun Sep 29 22:33:23 2019
NAMESPACE: default
STATUS: DEPLOYED
```

```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm ls
NAME        	REVISION	UPDATED                 	STATUS  	CHART               	APP VERSION	NAMESPACE
melting-wasp	1       	Sun Sep 29 22:33:23 2019	DEPLOYED	cp-helm-charts-0.1.0	1.0        	default  
```

```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ kubectl get pods
NAME                                               READY   STATUS              RESTARTS   AGE
hello-minikube-64c7df9db-ks94g                     1/1     Running             0          4d8h
melting-wasp-cp-kafka-0                            0/2     ContainerCreating   0          4m24s
melting-wasp-cp-kafka-connect-6d88f56f87-2p42r     0/2     ContainerCreating   0          4m25s
melting-wasp-cp-kafka-rest-75d6fd7dfb-9nzjq        0/2     ContainerCreating   0          4m25s
melting-wasp-cp-ksql-server-5fcf9c4b7f-rjxjh       0/2     ContainerCreating   0          4m25s
melting-wasp-cp-schema-registry-69747847f9-cxzn5   0/2     ContainerCreating   0          4m25s
melting-wasp-cp-zookeeper-0                        0/2     ContainerCreating   0          4m23s
```

We realized our pods are not in the ready state. This was because the ports were used by docker containers. So, we stopped the docker container first. Then we reset the helm which we should not have done.

We got this error.
```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm ls
Error: could not find a ready tiller pod
```
Solved it by:
```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ minikube addons disable registry-creds
✅  "registry-creds" was successfully disabled
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm ls
NAME        	REVISION	UPDATED                 	STATUS  	CHART               	APP VERSION	NAMESPACE
melting-wasp	1       	Sun Sep 29 22:33:23 2019	DEPLOYED	cp-helm-charts-0.1.0	1.0        	default 
```
So, instead wait for some time, the pod will restart its containers again.




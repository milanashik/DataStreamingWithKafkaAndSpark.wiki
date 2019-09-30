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
```
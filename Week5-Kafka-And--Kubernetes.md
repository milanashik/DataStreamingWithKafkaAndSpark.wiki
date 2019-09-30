https://helm.sh/docs/using_helm/#installing-helm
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

```
Milans-MacBook-Air:DataStreamingWithKafkaAndSpark milanbhandari$ helm init --history-max 200
Creating /Users/milanbhandari/.helm 
Creating /Users/milanbhandari/.helm/repository 
Creating /Users/milanbhandari/.helm/repository/cache 
Creating /Users/milanbhandari/.helm/repository/local 
Creating /Users/milanbhandari/.helm/plugins 
Creating /Users/milanbhandari/.helm/starters 
Creating /Users/milanbhandari/.helm/cache/archive 
Creating /Users/milanbhandari/.helm/repository/repositories.yaml 
Adding stable repo with URL: https://kubernetes-charts.storage.googleapis.com 
Adding local repo with URL: http://127.0.0.1:8879/charts 
$HELM_HOME has been configured at /Users/milanbhandari/.helm.

Tiller (the Helm server-side component) has been installed into your Kubernetes Cluster.

Please note: by default, Tiller is deployed with an insecure 'allow unauthenticated users' policy.
To prevent this, run `helm init` with the --tiller-tls-verify flag.
For more information on securing your installation see: https://docs.helm.sh/using_helm/#securing-your-helm-installation
```
brew install kubernetes-helm
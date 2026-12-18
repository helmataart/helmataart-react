# GitHub Actions configuration

## Kubernetes API server URL

Get the API server URL for the current Kubernetes context:

```shell
kubectl config view --minify -o 'jsonpath={.clusters[0].cluster.server}'
```

Set this value as the GitHub Actions secret `KUBERNETES_URL`.
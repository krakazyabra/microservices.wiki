## Local

```bash
$ helm repo add krakazyabra https://krakazyabra.github.io/microservices/
"krakazyabra" has been added to your repositories
$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "krakazyabra" chart repository
Update Complete. ⎈Happy Helming!⎈
# From the chartname directory
# Update the dependencies
$ helm dependency update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "krakazyabra" chart repository
Update Complete. ⎈Happy Helming!⎈
Saving 1 charts
Downloading common from repo https://krakazyabra.github.io/microservices/
Deleting outdated charts
# Test the chart output
$ helm install mychart . --dry-run --debug
install.go:173: [debug] Original chart version: ""
install.go:190: [debug] CHART PATH: microservices/charts/chartname
...
a bunch of yaml stuff
...
```

## Remote
```bash
$ helm repo add krakazyabra https://krakazyabra.github.io/microservices/
"krakazyabra" has been added to your repositories
$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "krakazyabra" chart repository
Update Complete. ⎈Happy Helming!⎈
# Test the chart output
$ helm install mychart krakazyabra/chartname --dry-run --debug
install.go:173: [debug] Original chart version: ""
install.go:190: [debug] CHART PATH: microservices/charts/chartname
...
a bunch of yaml stuff
...
```

## Troubleshooting

See [Troubleshooting](./Troubleshooting)
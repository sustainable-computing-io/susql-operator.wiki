# Random notes on developing for SusQL Operator

(Work in progress)

- Operator build has been verified on RHEL and Ubuntu.
- docker.io and quay.io have been used for container image storage.
- Runtime environments include Kind Clusters, OpenShift local, and full multi-node OpenShift clusters.
- `podman`, `docker` or other compatible container tool and `go` are required to build. 

Changes to the `main` branch automatically rebuild and push the container image via github action, but non-main branches or forked repos need to be hand-built and pushed to a developer specific location to avoid overwriting the official images.

- Sample steps to build and push image:

```
export IMG=REGISTRYURL/REPOSITORYNAME/susql-controller:latest
podman login
make build && make docker-build && make docker-push
```

If using `docker` then run `export CONTAINER_TOOL=docker` before building.

To use a development container image, the following environment variables can be specified at deploy time.
```
SUSQL_REGISTRY
SUSQL_IMAGE_NAME
SUSQL_IMAGE_TAG
```

- Troubleshooting

Log output is useful:
```
kubectl logs -n openshift-kepler-operator $( kubectl get pod -n openshift-kepler-operator | grep susql-controller | cut -f 1 -d" " )
```
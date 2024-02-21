# Random notes on developing for SusQL Operator

(Work in progress)

- Operator build has been verified on RHEL and Ubuntu.
- docker.io and quay.io have been used for container image storage.
- Runtime environments include Kind Clusters, OpenShift local, and full multi-node OpenShift clusters.

Changes to the `main` branch automatically rebuild and push the container image via github action, but non-main branches or forked repos need to be hand-built and pushed to a developer specific location to avoid overwriting the official images.

- Sample steps to build and push image:

```
export IMG=REGISTRYURL/REPOSITORYNAME/susql-controller:latest
podman login
make build && make docker-build
podman push ${IMG}
```

And likewise, when using a development container image, the same `IMG` needs to be specified at deploy time.

- Troubleshooting

Log output is useful:
```
kubectl logs -n openshift-kepler-operator $( kubectl get pod -n openshift-kepler-operator | grep susql-controller | cut -f 1 -d" " )
```
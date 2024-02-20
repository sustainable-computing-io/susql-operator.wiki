(Work in progress)

# Random notes on developing for SusQL Operator

- Operator build has been verified on RHEL and Ubuntu.
- docker.io and quay.io have been used for container image storage.
- Runtime environments include Kind Clusters, OpenShift local, and full multi-node OpenShift clusters.

Changes to the `main` branch automatically rebuild and push the container image via github action, but non-main or forked branch need to be hand-built and pushed to a developer specific location to avoid overwriting the official images.

- Sample steps to build and push image:

```
export IMG=REGISTRYURL/REPOSITORYNAME/susql-controller:latest
podman login
make build && make docker-build
podman push ${IMG}
```
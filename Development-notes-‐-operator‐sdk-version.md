# Random notes on developing for SusQL Operator -- recent operator sdk version

(ALWAYS UPDATING!!!!!!)

Changes to the `main` branch automatically rebuild and push the container image via github action, but non-main branches or forked repos need to be hand-built and pushed to a developer specific location to avoid overwriting the official images.

## Sample steps to build and push image

As desired, export `CONTAINER_TOOL` to `docker` or `podman` before building. (Default is `docker`.)

```
export IMG=REGISTRYURL/REPOSITORYNAME/susql-controller
export IMAGE_TAG_BASE=${IMG}
export CONTAINER_TOOL=podman
podman login
make operator-build && make operator-push
```

## Trivial early sanity testing
```
make test
make run
```
(Use control-c to terminate `make run`)

## Deploy to cluster

- Log in to cluster on the command line using command from "Copy login command" on upper right corner of OpenShift web console
- `make install`
- `make deploy`

TODO: resolve internal operator permission error when deployed locally to cluster.


## Simple functional verification
```
cd susql-operator/test
oc create -f labelgroups.yaml
oc create -f training-job-1.yaml
oc create -f training-job-2.yaml

bash labelgroups.sh
sleep 10
bash labelgroups.sh

# remove test artifacts on completion
oc delete -f training-job-2.yaml
oc delete -f training-job-1.yaml
oc delete -f labelgroups.yaml
```

# more clean-up
`make undeploy && make uninstall`

## Troubleshooting
- Verify configuration displayed at install and run time
- Double check that Kepler is functioning (e.g., expected output from OpenShift Observe Dashboards, etc)
- Look at SusQL controller pod log output

This command if using locally deployed version:
```
oc logs -n susql-operator-system $( oc get pod -n susql-operator-system | grep susql-operator | cut -f 1 -d" " )
```
This command if installed from OperatorHub:
```
oc logs -n openshift-operators $( oc get pod -n openshift-operators | grep susql-operator | cut -f 1 -d" " )
```

- Verify accessibility and contents of appropriate Prometheus databases. 
- The log level can be changed by editing `zapcore.Level(-2)` in `cmd/main.go` and recreating the container image. (Eventually, log level will be configurable.)
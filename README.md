testsuite-pipelines
===
This repository contains Kuadrant testsuite pipeline objects

Deployment
---
1. Install the `openshift-pipelines` Openshift operator on the cluster
2. Deploy pipeline by running `kubectl apply -k pipelines/<pipeline-dir>/<pipeline>/` on the desired pipeline directory. Pipelines are grouped by their purpose:
   - `pipelines/test/` - pipelines that execute testsuite tests
   - `pipelines/deploy/` - pipelines that deploy Kuadrant on clusters
   - `pipelines/infra/` - pipelines for provisioning and managing kubernetes clusters
   - `pipelines/misc/` - other pipelines, e.g. for rapiDAST security scans

Image check permissions
---
Apply following Roles and RoleBinding to allow task `check-image-existence` to verify installation images.
Change the RoleBinding so it uses your default SA in the PIPELINE_NAMESPACE.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: global-pull-secret-reader
  namespace: openshift-config
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["pull-secret"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pipeline-global-pull-secret
  namespace: openshift-config
subjects:
  - kind: ServiceAccount
    name: pipeline
    namespace: PIPELINE_NAMESPACE
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: global-pull-secret-reader
```

Required secrets and configmaps
---
Prior to the running of the pipeline, the following resources must be created in the pipeline namespace:

#### Resources required to run test/ pipelines

The `setup-cluster` task needs a `gitolite-ssh` Secret in the pipeline namespace.
Set its `tekton.dev/git-0` annotation to the Gitolite host name. Link the SSH
Secret to the PipelineRun service account. Give that account permission to get
the Secret and give the SSH key read access to the `cluster-setup-tools` repository.

- Opaque Secret (pipelines expect `openshift-pipelines-credentials` name by default but custom name can be specified via `cluster-credentials` input parameter) containing `KUBE_PASSWORD` and `KUBE_USER` keys 
with the credentials to access the testing cluster. E.g.
```shell
kubectl create secret generic openshift-pipelines-credentials --from-literal=KUBE_USER="admin" --from-literal=KUBE_PASSWORD="admin" -n ${PIPELINE_NAMESPACE}
```
- Opaque Secret named `rp-credentials` containing `RP_URL` key with the URL of the ReportPortal instance 
and `RP_TOKEN` key with the ReportPortal user access token. E.g.
```shell
kubectl create secret generic rp-credentials --from-literal=RP_URL="https://reportportal-kuadrant-qe.example.io" --from-literal=RP_TOKEN="api-token" -n ${PIPELINE_NAMESPACE}
```
- ConfigMap named `rp-ca-bundle` containing the certificates trusted by the ReportPortal instance under the `tls-ca-bundle.pem` key. E.g.
```shell
kubectl create cm rp-ca-bundle --from-file=tls-ca-bundle.pem=./tls-ca-bundle.pem -n ${PIPELINE_NAMESPACE}
```
- ConfigMap with testsuite settings under the `settings.local.yaml` key. Just copy the default testsuite settings if you don't need anything else. E.g.
```shell
kubectl create cm pipeline-settings --from-file=settings.local.yaml=./settings.local.yaml -n ${PIPELINE_NAMESPACE}
```

- Opaque Secret named additional-auth-entries containing "auth" sections that will be added to global pull secret. Useful if consuming images from private registries.
```shell
export ADDITIONAL_AUTH_ENTRIES='"desired.registry.io": {"auth": "base64-encoded-creds"}'
kubectl create secret generic additional-auth-entries --from-literal="additional-auth-entries=$ADDITIONAL_AUTH_ENTRIES" -n "${PIPELINE_NAMESPACE}"
```

#### Resources required to run deploy/ pipelines
- Opaque Secret named values-additional-manifests containing secrets for testsuite run. Example: https://github.com/azgabur/kuadrant-helm-install/blob/main/example-additionalManifests.yaml
```shell
kubectl create -n ${PIPELINE_NAMESPACE} secret generic values-additional-manifests --from-file=additionalManifests.yaml=${ADDITIONAL_MANIFESTS.yaml}
```

#### Resources required to run infra/ pipelines
- Opaque secret containing AWS credentials for `osdCcsAdmin` IAM user (pipelines provisioning clusters in AWS only). E.g.
```shell
kubectl create secret generic kua-aws-credentials --from-literal=AWS_ACCOUNT_ID="xxx" --from-literal=AWS_ACCESS_KEY_ID="xxx" --from-literal=AWS_SECRET_ACCESS_KEY="xxx" -n ${PIPELINE_NAMESPACE}
```

- Opaque secret containing HCC client credentials (pipelines provisioning clusters via HCC (OCM) only). E.g.
```shell
kubectl create secret generic kua-ocm-stage-client-credentials --from-literal=CLIENT_ID="xxx" --from-literal=CLIENT_SECRET="xxx" -n ${PIPELINE_NAMESPACE}
```

- Opaque secret containing GCP credentials for `osd-ccs-admin` IAM user (pipelines provisioning clusters in GCP only). E.g.
```shell
kubectl create secret generic kua-gcp-credentials --from-file=gcp-osd-ccs-admin-sa-security-key.json -n ${PIPELINE_NAMESPACE}
```

- Opaque secret containing ROSA credentials for an IAM user (pipelines provisioning ROSA cluster only). E.g.
```shell
kubectl create secret generic kua-rosa-credentials --from-literal=AWS_ACCOUNT_ID="xxx" --from-literal=AWS_ACCESS_KEY_ID="xxx" --from-literal=AWS_SECRET_ACCESS_KEY="xxx" -n ${PIPELINE_NAMESPACE}
```

- Opaque secret containing service principal credentials for Azure Portal (pipelines provisioning ARO cluster only). E.g.
```shell
kubectl create secret generic kua-azure-credentials --from-literal=APP_ID="xxx" --from-literal=PASSWORD="xxx" --from-literal=TENANT_ID="xxx" --from-literal=SUBSCRIPTION_ID="xxx" -n ${PIPELINE_NAMESPACE}
```
  This service principal is used only to manage Azure resources. The ARO clusters themselves are created with [managed identities](https://learn.microsoft.com/en-us/azure/openshift/howto-understand-managed-identities) (so multiple clusters can exist at the same time), which are created in the cluster resource group and deleted together with the cluster. The service principal therefore needs, besides permissions to create the cluster (e.g. `Contributor` role), permission to create role assignments in the subscription (e.g. `User Access Administrator` or `Owner` role) and the Microsoft Graph `Directory.Read.All` permission.

- Pull secret containing auth sections for brew and stage (optional) registries (pipelines provisioning ARO cluster only). E.g.
```shell
kubectl create secret generic aro-pull-secret --from-file=.dockerconfigjson=/path/to/your/auths.json  --type=kubernetes.io/dockerconfigjson -n ${PIPELINE_NAMESPACE}
```

#### Resources required for the EKS pipeline
- Opaque secret named `eks-aws-credentials` containing the AWS credentials of the IAM user that provisions and deletes the EKS cluster. E.g.
```shell
kubectl create secret generic eks-aws-credentials --from-literal=AWS_ACCESS_KEY_ID="xxx" --from-literal=AWS_SECRET_ACCESS_KEY="xxx" -n ${PIPELINE_NAMESPACE}
```

- Opaque secret named `additional-manifests-eks` containing cluster resources that the testsuite expects but that are not created by the Helm charts on EKS. Every key is applied with `kubectl apply` once Kuadrant is up, so each one must be a complete manifest. At minimum it should provide the DNS provider credentials used by DNSPolicy tests in the `kuadrant` namespace, plus the CA secret and the issuers used by TLSPolicy tests. E.g.
```shell
kubectl create secret generic additional-manifests-eks --from-file=aws-credentials.yaml --from-file=kuadrant-qe-ca.yaml --from-file=kuadrant-qe-issuer.yaml --from-file=letsencrypt-staging-issuer.yaml -n ${PIPELINE_NAMESPACE}
```

- Pull secret named `registry-redhat-io-pull-secret` containing `registry.redhat.io` credentials (a different name can be given via the `registry-redhat-io-pull-secret` parameter of the `setup-eks` task). Unlike OpenShift, EKS has no global pull secret, so this one is copied into every namespace that pulls the downstream cert-manager and OSSM images. E.g.
```shell
kubectl create secret generic registry-redhat-io-pull-secret --from-file=.dockerconfigjson=/path/to/your/auths.json --type=kubernetes.io/dockerconfigjson -n ${PIPELINE_NAMESPACE}
```

- The EKS pipeline runs the testsuite and uploads results, so it also requires the resources from the **test/** section above.

#### Resources required for MCP Gateway pipeline
- Opaque Secret containing GitHub App credentials for the external GitHub MCP e2e test. Create it in the pipeline namespace with keys `client-id`, `installation-id`, and `private-key.pem`. Set the `github-app-secret` pipeline parameter to its name (default: `mcp-github-app`). E.g.
```shell
kubectl create secret generic mcp-github-app \
  --from-literal=client-id="Iv1.REPLACE_ME" \
  --from-literal=installation-id="12345678" \
  --from-file=private-key.pem=/path/to/github-app.pem \
  -n "${PIPELINE_NAMESPACE}"
```
No specific permissions are required to be configured for the App, the test that uses is does not call any GitHub MCP Server tool, it just lists the available tools.

- The MCP Gateway pipeline also provisions OSD clusters and optionally deploys Kuadrant, so it may require resources from the **infra/** and **deploy/** sections above depending on configuration.

#### Resources required for the matrix pipeline
The `test-matrix` pipeline generates the testing matrix with the [pairwise](https://github.com/azgabur/Pairwise) tool
and starts a `test-osd`, `test-aro` or `test-ocp-aws` PipelineRun for every configuration, each on a newly provisioned cluster.
- The `test-osd`, `test-aro` and `test-ocp-aws` pipelines must be deployed in the same namespace, together with all resources they require.
- ConfigMap with the pairwise parameters file under the `parameters.yaml` key. Its name is given by the `pairwise-cm` parameter. E.g.
```shell
kubectl create cm pairwise-kuadrant --from-file=parameters.yaml=./kuadrant.yaml -n ${PIPELINE_NAMESPACE}
```
Supported kinds and values of the parameters file:

| Kind            | Values                                           | Realisation                                                                                  |
|-----------------|--------------------------------------------------|----------------------------------------------------------------------------------------------|
| `OCP`           | `rosa`, `osd-aws`, `osd-gcp`                     | `test-osd` pipeline with the `cluster-type` parameter                                        |
|                 | `aro`                                            | `test-aro` pipeline                                                                          |
|                 | OCP version, e.g. `4.20`                         | `test-ocp-aws` pipeline with `installer-version: stable-<version>`                           |
| `arch`          | `amd64`, `arm64`                                 | `installer-arch` and instance sizes of `test-ocp-aws`, managed clusters are `amd64` only     |
| `istioProvider` | `ossm3`, `built-in`                              | `istio-provider` parameter (`ossm3`, `ocp`)                                                  |
| `dnsProvider`   | `dns-aws`, `dns-gcp`, `dns-azure`, `dns-coredns` | `KUADRANT_CONTROL_PLANE__provider_secret` in `additional-env`; `dns-coredns` configurations are skipped (not supported yet) |

- The ServiceAccount running the pipeline (`pipeline` by default) must be able to `create`, `get` and `list` PipelineRuns in the namespace.
  The started PipelineRuns run under the same ServiceAccount. The permissions can be verified with:
```shell
for verb in create get list; do
  kubectl auth can-i "${verb}" pipelineruns.tekton.dev --as="system:serviceaccount:${PIPELINE_NAMESPACE}:pipeline" -n "${PIPELINE_NAMESPACE}"
done
```

The `test-matrix` PipelineRun runs until all configurations finish, so its timeout must be at least
`ceil(configurations / concurrency) * pipeline-timeout` (`4h30m` per configuration by default), or `"0"` to disable it.
Every configuration's PipelineRun has separate `tasks-timeout` (`4h`) and `finally-timeout` (`30m`), so that the cluster
can still be deleted when the other tasks time out. Their sum must not exceed `pipeline-timeout`. E.g.
```yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: test-matrix-
spec:
  pipelineRef:
    name: test-matrix
  timeouts:
    pipeline: "0"
  params:
    - name: pairwise-cm
      value: pairwise-kuadrant
    - name: launch-name
      value: kuadrant-v1.6.1-rc4
    - name: rp-project
      value: releases
  workspaces:
    - name: shared-workspace
      volumeClaimTemplate:
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 100Mi
```
The launch name of every configuration is the `launch-name` parameter followed by the values of the configuration separated by `-`,
e.g. `kuadrant-v1.6.1-rc4-4.20-arm64-ossm3-dns-gcp`. The started PipelineRuns are labeled with `qe.kuadrant.io/matrix-run=<name of the test-matrix PipelineRun>`.
Cancelling the `test-matrix` PipelineRun does not cancel the already started PipelineRuns, they finish and clean up their clusters on their own.

#### Resources required for rapiDAST pipeline
- Opaque secret containing credentials for Google Cloud storage where rapiDAST scan results will be stored. E.g.
```shell
kubectl create secret generic rapidast-storage-access-key --from-file=rapidast-sa-rhcl_key.json=/local/path/to/your-service-account_key.json -n ${PIPELINE_NAMESPACE}
```

#### Resources required to interact with internal cluster management repository
- Config map containing root certfticate of the managed gitlab instance
```shell
kubectl create configmap gitlab.ca --from-file=ca.pem=/local/path/to/ca.pem -n ${PIPELINE_NAMESPACE}
```

Pipeline execution
---
1. Through the OpenShift Web Console
    - Navigate to the `Pipelines` section in the OpenShift Web Console
    - Click on the `Pipeline` object to be executed
    - Click on the `Start` button
    - Fill in the required parameters
    - Click on the `Start` button
2. Apply the `PipelineRun` resource directly
    - Create the new `PipelineRun` resource directly in the namespace with pipeline
    - `PipelineRun` resource should contain all required parameters
3. Using the `tkn` CLI
    - Install the `tkn` CLI tool
    - Execute the `tkn pipeline start` command with the required parameters

Useful commands
---
* Trigger nightly pipeline manually
```shell
kubectl create job --from=cronjob/trigger-nightly-testsuite-cron trigger-nightly-pipeline-$(date +%d.%m)-$(whoami)-manual -n ${PIPELINE_NAMESPACE}
```

* Set default dns configuration for Tekton pods
```shell
resolver1="1.2.3.4" # Change me
resolver2="2.3.4.5" # Change me
kubectl patch tektonconfig config --type merge -p "{\"spec\": {\"pipeline\": {\"default-pod-template\": \"dnsConfig:\n  nameservers:\n    - ${resolver1}\n    - ${resolver2}\ndnsPolicy: None\"}}}"
```

* Setup automatic cleanup of old PipelineRun's every week
```shell
kubectl patch tektonconfig config --type=merge -p '{"spec":{"pruner":{"disabled":false,"keep":null,"keep-since":10080,"resources":["pipelinerun"],"schedule":"0 0 * * 0"}}}'
```

* Synchronize repository pipelines structure with CLAUDE.md, if structure has been changed (Note: if structure has been changed significantly include the updated CLAUDE.md in your PR.)
```shell
claude /sync-structure
```

Pipeline image
---
**The CI handles image builds and pushes automatically.** Manual pushes to the registry are not encouraged and should only be performed in exceptional circumstances by members of the [QE Team](https://quay.io/organization/kuadrant/teams/qe) or the `kuadrant+qe` robot account.

<details>
<summary>Manual push instructions (emergency use only)</summary>

Set the VERSION env variable to an increment of the last version in https://quay.io/repository/kuadrant/testsuite-pipelines-tools?tab=tags:

```shell
export VERSION=v1.x.x
```

### Docker
Install [docker buildx](https://github.com/docker/buildx) and QEMU packages, ensure you're logged into quay.io, then run:

```shell
export OUTPUT="type=registry"  # Required to push (default is type=image for local builds)
docker buildx bake
```

### Podman
You might need to install QEMU User Static Emulation and enable Binary Format Support.
```shell
# Fedora example
sudo dnf install qemu-user-static
sudo systemctl start systemd-binfmt.service
```

Or use a container:
```shell
podman run --rm --privileged mirror.gcr.io/multiarch/qemu-user-static --reset -p yes
```

To build multiarch (AMD64 and ARM64) image:
```shell
podman build --no-cache --platform linux/arm64 -t testsuite-pipelines-tools:latest-arm64 .
podman build --no-cache --platform linux/amd64 -t testsuite-pipelines-tools:latest-amd64 .
podman manifest rm testsuite-pipelines-tools:latest
podman manifest create testsuite-pipelines-tools:latest
podman manifest add testsuite-pipelines-tools:latest testsuite-pipelines-tools:latest-arm64
podman manifest add testsuite-pipelines-tools:latest testsuite-pipelines-tools:latest-amd64
podman manifest push testsuite-pipelines-tools:latest quay.io/kuadrant/testsuite-pipelines-tools:latest
podman manifest push testsuite-pipelines-tools:latest quay.io/kuadrant/testsuite-pipelines-tools:$VERSION
```

</details>

# Install WebSphere Liberty Operator Development driver (for testing and demo purposes only)

**Note: This driver is for testing and demo purposes only. Use the instructions at https://ibm.biz/wlo-docs for installing production-ready versions of WebSphere Liberty Operator that are available from the IBM Operators Catalog.**

1. Update your OpenShift cluster with a global pull secret for the cp.stg.icr.io entitled registry:
 - Get an entitlement key to the IBM Entitled Container Fulfillment Registry. Log in to [MyIBM Container Software Library](https://wwwpoc.ibm.com/myibm/products-services/containerlibrary) with the IBMid and password that are associated with the entitled software. Click on 'Container software library' on the left and expand the listed item. It should show that you have entitlement for 'all' IBM software. If you are not able to access the library or you don't have entitlement to 'all' IBM software then follow the process under [Obtaining a staging entitlement key](https://github.ibm.com/alchemy-registry/image-iam/blob/master/obtaining_entitlement.md#obtaining-a-staging-entitlement-key) .
 - In the Entitlement keys section, pick an existing key or generate a new key. Select `Copy key` to copy the entitlement key to the clipboard.
 - Use the OpenShift cluster UI to configure the global pull secret with entitled registry (cp.stg.icr.io) credentials.
 - In the OpenShift cluster UI, click `Workloads` > `Secrets` and select the `openshift-config` namespace.
 - Find the existing `pull-secret` secret.
 - Select `Edit Secret`.
 - Click `Add Credentials` to add an entry for the entitled registry. Specify `cp.stg.icr.io` as the registry server address, `cp` as the username, and the entitlement key that you obtained in the previous step as the password.

2. Install the Operator by using the following steps. If you want to use the kubectl or kustomize-based install options then skip steps 2.* and proceed to step 3:

2.1. Create `ImageContentSourcePolicy` for mirroring (this is needed because Operator artifacts are built with production registry reference, but until we GA the images would only be in the staging registry. The entry with `icr.io/appcafe` is not needed for WLO, but it's needed for OLO and RCO, hence included here as well.):
 ```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: ImageContentSourcePolicy
metadata:
    name: mirror-config
spec:
    repositoryDigestMirrors:
    - mirrors:
      - cp.stg.icr.io/cp
      source: cp.icr.io/cp
    - mirrors:
      - cp.stg.icr.io/cp
      source: icr.io/cpopen
    - mirrors:
      - cp.stg.icr.io/cp
      source: icr.io/appcafe
 ```
(To apply the resources, create a file and then copy and paste the contents above on your oc enabled system and run oc apply -f \<fileName>\)

2.2. Add the CatalogSource for WebSphere Liberty Operator:
<!--Use the latest release available [here](https://github.com/WASdev/websphere-liberty-operator/releases) as the tag name of the image (i.e. `1.0.0-20220405-1800`)-->
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: wlo-catalog
  namespace: openshift-marketplace
spec:
  displayName: WebSphere Liberty Catalog 1.6.0-build-953
  image: 'icr.io/cpopen/websphere-liberty-operator-catalog@sha256:493db3b2ae98dc4867348c0217c3195427f5371b8881facb8b19902846381070'
  sourceType: grpc
```
 
2.3. Install or Upgrade the WebSphere Liberty Operator via OperatorHub:

2.3.1. To Install the WebSphere Liberty Operator:
- From the OpenShift UI, click on `Operators` and then `OperatorHub`
- In the search box type `websphere liberty`. Sometimes it takes a few minutes for the CatalogSource to be loaded by OCP. The operator won't show up until the CatalogSource is loaded. 
- Select the WebSphere Liberty operator and click Install
- Complete the install with the default options

2.3.2. To Upgrade the WebSphere Liberty Operator:
- Uninstall the WLO Operator
- Go to Administration > CustomResourceDefinitions
- Find `CatalogSource`
- Click on Instances and find `wlo-catalog`
- Either update image SHA value from wiki or delete `wlo-catalog` instance and recreate from the wiki page with the latest sha value
- Complete the install with the default options

3. Alternative install options:
- To install the Operator using kubectl, use the artifacts in https://github.com/WASdev/websphere-liberty-operator/tree/deploy-1.6.0/internal/deploy/kubectl
- To install the Operator using kustomize, use the artifacts in https://github.com/WASdev/websphere-liberty-operator/tree/deploy-1.6.0/internal/deploy/kustomize/daily
<!--
- To install the Operator in air gapped environments, follow the steps for [Installing in an air gap environment](https://www.ibm.com/docs/en/was-liberty/base?topic=operator-installing-in-air-gap-environment) using the pre-release file at https://github.ibm.com/IBMPrivateCloud/cloud-pak/blob/master/repo/case/ibm-websphere-liberty/1.4.0/ibm-websphere-liberty-1.4.0.tgz
-->

4. Create custom resources (CRs) to deploy applications and to gather trace, dump and performance data:
- Sample CRs are available from the OpenShift UI as well as in [this folder](https://github.com/WASdev/websphere-liberty-operator/tree/deploy-1.5.2/config/samples)
- Configuration options within the CRs are the same as Open Liberty Operator. 
<!-- - Follow the [documentation](https://github.com/OpenLiberty/open-liberty-operator/blob/main/doc/user-guide-v1beta2.adoc#configuration) for Open Liberty Operator until the WebSphere Liberty documents are available -->


Follow the documentation at https://www.ibm.com/docs/en/was-liberty/base?topic=operator-using-websphere-liberty

-------

## New features in 1.6.0

### Bring Your Own AES-256 Key

Support for specifying your own AES key for password encryption (i.e. LTPA) is added in WLO 1.6.0.

You can generate a random AES key using `securityUtility generateAESKey`. Then, you need to create a Secret named `wlp-aes-encryption-key` in the same namespaces as the corresponding WebSphereLibertyApplication CR. The Secret must include the AES key by including a key-value pair with `aesEncryptionKey` - as shown below. 

Example:
```
apiVersion: v1
kind: Secret
metadata:
  name: wlp-aes-encryption-key
stringData:
  aesEncryptionKey: <your-aes-key>
```

Note: Secret `wlp-aes-encryption-key` with the AES key takes precedence over the Secret `wlp-password-encryption-key`. Operator will throw a warning when both Secrets are specified.

Liberty Operator handles setting up the server config to provide that AES key to Liberty runtime (in the application Pod). You shouldn't add that yourself.

If you have any passwords in your server config, then you must encrypt those passwords using `securityUtility encode --encoding=aes --base64Key=<your_base64_key> <password>`. 

Liberty runtime blog with more info on AES key support: https://openliberty.io/blog/2025/12/02/25.0.0.12.html#aes256

Then, enable password encryption in CR by setting `.spec.managePasswordEncryption` to `true`. 

More info on 'Managing Password Encryption' is at https://www.ibm.com/docs/en/was-liberty/base?topic=applications-managing-password-encryption. But it doesn't include the AES key support at this time. We'll work with ID to update it. 

AES password encryption, when enabled, would apply to LTPA keys and config, when enabled by setting `.spec.manageLTPA` to `true`. 

More info on LTPA support is at https://www.ibm.com/docs/en/was-liberty/base?topic=applications-configuring-lightweight-third-party-authentication-ltpa.

### Host Alias

Specify host aliases using `.spec.hostAliases` in CR. More info on host aliases: https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/

Example:
```
spec:
  applicationImage: APP_IMAGE
  hostAliases:
  - ip: "10.10.10.1"
    hostnames:
    - test1.ibm.com
  - ip: "10.10.10.2"
    hostnames:
    - test2.ibm.com
```

### Multiple Pull Secrets

Specify one or more pull secrets using the existing `.spec.pullSecret` field in CR. Separate the multiple values using `,`.

Example:
```
spec:
  applicationImage: APP_IMAGE
  pullSecret: scorecard-staging-registry-1,scorecard-staging-registry-2
```


<!--
## New features in 1.5.2

### File-based Health Checks

Enable file-based probes, instead of using HTTPS endpoint, using the new configuration in CR:


enableFileBased: Inspects the container filesystem to return health checks based upon files generated by the Liberty runtime. Only supported on Liberty version 25.0.0.6 or higher.

```
spec:
  probes:
    liveness: {}
    readiness: {}
    startup: {}
    enableFileBased: true
```

Optional configurations:

- checkInterval:The interval at which the Liberty runtime queries to update the file-based health check files. The value is a number followed by an optional time unit of ms for milliseconds or s for seconds. Only used when .spec.probes.enableFiledBased is set to true. Defaults to 5s.

- startupCheckInterval: The interval at which the Liberty runtime will query until an UP status is resolved and the health check file is created. The value is a number followed by an optional time unit of ms for milliseconds or s for seconds. If no time unit is specified for a value, the value is in milliseconds by default. Only used when `.spec.probes.enableFiledBased` is set to true. Defaults to 100ms.
            
- fileDirectory:The Liberty container directory used to track file-based health checks for the 'live', 'ready', and 'started' files. Only used when `.spec.probes.enableFiledBased` is set to true. Defaults to `/output/health`.

```

spec:
  probes:
    liveness: {}
    readiness: {}
    startup: {}
    enableFileBased: true
    checkInterval: 6s
    startupCheckInterval: 120ms
    fileDirectory: /liberty/defaultServer/health
```


File-based probes are also setup with the same default values below, as HTTPS probes, but can be overridden by users.

Startup:
```
  timeoutSeconds: 2
  periodSeconds: 10
  failureThreshold: 20
```
Liveness:
```
  initialDelaySeconds: 60
  timeoutSeconds: 2
  periodSeconds: 10
  failureThreshold: 3
```
Readiness:
```
  initialDelaySeconds: 10
  timeoutSeconds: 2
  periodSeconds: 10
  failureThreshold: 10
```

References from Liberty runtime:
- Doc: https://openliberty.io/docs/latest/health-check-microservices.html#_microprofile_health_v4_0
- Blog: https://openliberty.io/blog/2025/06/17/25.0.0.6.html#backport (updated) (edited) 

## LTPA Key and Password Encryption

- Switched to the AES-256 encryption by default. Existing LTPA keys and password encryption that were already generated with AES-128 will not change and should continue to work.

-->



<!--
## New features in 1.5.0

### Autoscaling

- [Support for high availability (autoscaling) with additional metrics](https://github.com/WASdev/websphere-liberty-operator/issues/741) - As of now only CPU-based autoscaling is supported. This feature will add support for memory and other metrics (Kubernetes, [custom metrics](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#scaling-on-custom-metrics)). 

Example:
```
spec:
  resources:
    requests:
      cpu: "0.2"
      memory: 64Mi
  autoscaling:
    maxReplicas: 5
    minReplicas: 3
    targetCPUUtilizationPercentage: 70
    targetMemoryUtilizationPercentage: 80
    metrics:
    - type: Pods
      pods:
        metric:
          name: packets-per-second
        target:
          type: AverageValue
          averageValue: 1k
```

### Performance Data

- [Support Day 2 Operation to collect performance data using linperf](https://github.com/OpenLiberty/open-liberty-operator/issues/739). Additional information on lineperf: 
  - https://www.ibm.com/support/pages/mustgather-performance-hang-or-high-cpu-issues-websphere-application-server-linux
  - https://www.ibm.com/support/pages/node/1073532?view=full

```
kind: WebSphereLibertyPerformanceData
apiVersion: liberty.websphere.ibm.com/v1
metadata:
  name: websphereliberty-performance-data-sample
  namespace: liberty
spec:
  interval: 30
  podName: Specify_Pod_Name_Here
  timespan: 120
status:
  conditions:
    - lastUpdateTime: '2025-08-20T21:39:51Z'
      status: 'True'
      type: Started
    - lastUpdateTime: '2025-08-20T21:41:55Z'
      status: 'True'
      type: Completed
  observedGeneration: 1
  performanceDataFile: /serviceability/liberty/app-1-f96f48b98-vcnxn/performanceData/linperf_RESULTS.20250820.213951.tar.gz
  versions:
    reconciled: 1.5.0
```

Pre-requisites:
- Serviceability storage must be configured in WebSphereLibertyApplication
- The application/pod image must have the following libraries added at image build time:
```
USER 0
RUN command -v yum && pkgcmd=yum || pkgcmd=microdnf && ($pkgcmd update -y && $pkgcmd install -y procps-ng net-tools ncurses hostname)
USER 1001
```

### Optional pull secrets

- [Support optional pull secrets in service account](https://github.com/OpenLiberty/open-liberty-operator/issues/726)

```
spec:
  serviceAccount:
    skipPullSecretValidation: true
```

### Other changes
- The base of Operator and the catalog souce images are updated from UBI 8 minimal to UBI 9 minimal
- Operator SDK and other APIs are updated

## Known issues/bugs 
-->

<!--
---

## New features in 1.4.0

### Password Encryption support

To enable the password encryption support:
1. Create a Secret named `wlp-password-encryption-key` in the same namespace as the WebSphereLibertyApplication CR instance. Within the secret, the encryption key must be specified using `passwordEncryptionKey`. Note that the encryption key will be shared by all CR instances, that enable password encryption, in the namespace.

```
apiVersion: v1
kind: Secret
metadata:
  name: wlp-password-encryption-key
type: Opaque
stringData:
  passwordEncryptionKey: randomkey
```

2. Set `.spec.managePasswordEncryption` to `true` in the CR.

```
spec:
  managePasswordEncryption: true
```

The Operator will handle mounting the encryption key into the app and enable the necessary Liberty server configuration to use it. 

LTPA support from 1.3 should continue to work as before. When `.spec.manageLTPA` is enabled with `.spec.managePasswordEncryption`, then the password of the LTPA key will also be encrypted with the specified key by the Operator.


---

### Configure DNS

DNS can be configured in WebSphereLibertyApplication CR using the new fields:
- `.spec.dns.config`: The DNS Config for the application pod.
- `.spec.dns.policy`: The DNS Policy for the application pod. Defaults to ClusterFirst.

Example:
```
spec:
  dns:
    config:
      nameservers:
        - 8.8.8.8
        - 1.1.1.1
    policy: None
```

Refer to the Kubernetes documentation for general information on [DNS Config](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-dns-config) and [DNS Policy](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy).

---

### Tolerations

Tolerations can be configured in WebSphereLibertyApplication CR using the new field:
- `.spec.tolerations`: Tolerations to be added to application pods. Tolerations allow the scheduler to schedule pods on nodes with matching taints.

Example:
```
spec:
  tolerations:
  - key: "key1"
    operator: "Equal"
    value: "value1"
```

Refer to the Kubernetes documentation for general information on [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/).

-->


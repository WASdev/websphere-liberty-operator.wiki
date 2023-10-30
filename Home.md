# Install WebSphere Liberty Operator Development driver (for testing and demo purposes only)

**Note: This driver is for testing and demo purposes only. Use the instructions at https://ibm.biz/wlo-docs for installing production-ready versions of WebSphere Liberty Operator that are available from the IBM Operators Catalog.**

1. Update your OpenShift cluster with a global pull secret for the cp.stg.icr.io entitled registry:
 - Get an entitlement key to the IBM Entitled Container Fulfillment Registry. Log in to [MyIBM Container Software Library](https://wwwpoc.ibm.com/myibm/products-services/containerlibrary) with the IBMid and password that are associated with the entitled software. Click on 'View library' on the left and it should show that you have entitlement for 'all' IBM software. Follow the process under [Obtaining a staging entitlement key](https://github.ibm.com/alchemy-registry/image-iam/blob/master/obtaining_entitlement.md#obtaining-a-staging-entitlement-key) if you are not able to access the library or you don't have entitlement to 'all' IBM software.
 - In the Entitlement keys section, select `Copy key` to copy the entitlement key to the clipboard.
 - Use the console to configure the global pull secret with entitled registry (cp.stg.icr.io) credentials.
 - In the console, click `Workloads` > `Secrets` and select the `openshift-config` namespace.
 - Find the existing `pull-secret` secret.
 - Select `Edit Secret`.
 - Click `Add Credentials` to add an entry for the entitled registry. Specify `cp.stg.icr.io` as the registry server address, `cp` as the username, and the entitlement key that you obtained in the previous step as the password.

2. To install the Operator using Operator Lifecycle Manager (OLM). Skip 2.1, 2.2 and 2.3 and follow step 3 if you want to use the kustomize-based install option:

2.1. Create `ImageContentSourcePolicy` for mirroring (this is needed because Operator artifacts are built with production registry reference, but until we GA the images would only be in the staging registry):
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
  displayName: WebSphere Liberty Catalog 1.3.0-rc.3
  image: 'icr.io/cpopen/websphere-liberty-operator-catalog@sha256:2030437e38097b8f47fd52a9550e6206229bb8093c82c96b53879e26406e2915'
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
- Either update image SHA value from wiki or just delete `wlo-catalog` instance and recreate from the wiki page with the latest sha value
- Complete the install with the default options

3. Alternative install options:
- To install the Operator using kubectl, use the artifacts in https://github.com/WASdev/websphere-liberty-operator/tree/deploy-1.3.0-rc/internal/deploy/kubectl
- To install the Operator using kustomize, use the artifacts in https://github.com/WASdev/websphere-liberty-operator/tree/deploy-1.3.0-rc/internal/deploy/kustomize/daily
- Air gap install instructions will be added once available
<!--
- To install the Operator in air gapped environments, follow the steps for [Installing in an air gap environment](https://www.ibm.com/docs/en/was-liberty/base?topic=operator-installing-in-air-gap-environment) using the pre-release file at https://github.ibm.com/IBMPrivateCloud/cloud-pak/blob/master/repo/case/ibm-websphere-liberty/1.2.2/ibm-websphere-liberty-1.2.2.tgz-->

4. Create custom resources (CRs) to deploy applications and to gather trace/dump:
- Sample CRs are available from the OpenShift UI as well as in [this folder](https://github.com/WASdev/websphere-liberty-operator/tree/main/config/samples)
- Configuration options within the CRs are the same as Open Liberty Operator. 
<!-- - Follow the [documentation](https://github.com/OpenLiberty/open-liberty-operator/blob/main/doc/user-guide-v1beta2.adoc#configuration) for Open Liberty Operator until the WebSphere Liberty documents are available -->


Follow the documentation at https://www.ibm.com/docs/en/was-liberty/base?topic=operator-using-websphere-liberty

# New features in 1.3.0:

**LTPA initial support** 

- Without this support, each Liberty server will generate an LTPA key at runtime automatically, this means users would be prompted to login even once a user authenticates with one of the Liberty server instance. As this is Liberty-specific, this support is only added for WLO and OLO, but not RCO.
- By default this is disabled. Enable this for each WebSphereLibertyApplication by setting `.spec.manageLTPA` to `true`
- A single LTPA key is used per namespace. This allows all microservices/applications in that namespace to share the LTPA key
- If for some reasons the users need to revoke an LTPA key, we plan to document that it can be done by deleting the following secret: `wlo-managed-ltpa` if using WLO or `olo-managed-ltpa` if using OLO

- Note that the following are not in scope in this release, but plan to consider supporting in a future release:
  - LTPA key rotation (waiting for the Liberty runtime to add support for rotation first)
  - Using an LTPA across multiple namespaces (if it can be supported without permission/privilege escalation)
  
**Enhanced zone support**

- By default, the Operators now set affinity and other policies to efficiently spread the application workloads and traffic across multiple zones. 
- This is enabled by default. As before, affinity policies can be customized/overridden by using `.spec.affinity.*` 

**Service Account** 

- By default, service account token is mounted. But users can now set `.spec.serviceAccount.mountToken` to disable mounting the token into the application pods
- `.spec.serviceAccountName` is now deprecated. Operator still looks up its value, but users should switch to using `.spec.serviceAccount.name` going-forward.
## **Configure Secure Boot for ComputeClass**
1. **Configure Secure Boot for ComputeClass node pools when cluster-level NAP is disabled (GKE 1.33.3+)**:
    *   **Step 1: Configure Cluster-level Defaults**: Define `shieldedInstanceConfig` in the cluster's `autoProvisioningDefaults` (even if global NAP is disabled). This acts as the template for auto-created node pools.
        ```yaml
        # In ContainerCluster (Config Connector) or GKE API:
        spec:
          clusterAutoscaling:
            autoProvisioningDefaults:
              shieldedInstanceConfig:
                enableSecureBoot: true
                enableIntegrityMonitoring: true
        ```
    *   **Step 2: Enable ComputeClass NAP**: Set `nodePoolAutoCreation.enabled: true` in your `ComputeClass` spec.
        ```yaml
        spec:
          nodePoolAutoCreation:
            enabled: true
        ```
    *   **Step 3: Deploy Workload**: Select the `ComputeClass` in your pod's `nodeSelector`:
        ```yaml
        spec:
          nodeSelector:
            cloud.google.com/compute-class: worker-compute-class
        ```
    *   **Verification Steps**:
        1. List the auto-provisioned node pools to find the name (starts with `nap-`):
           ```bash
           gcloud container node-pools list --cluster=ducdo-gke-cc --zone=us-central1-f
           ```
        2. Describe the newly created `nap-` node pool to verify Secure Boot:
           ```bash
           gcloud container node-pools describe <NAP_NODE_POOL_NAME> \
             --cluster=ducdo-gke-cc \
             --zone=us-central1-f \
             --format="yaml(config.shieldedInstanceConfig)"
           ```
           Verify that `enableSecureBoot: true` is present in the output.

## **Active Migration & Stability Validation**

### 1. How to Validate Cluster Stability
To verify that GKE has finished scaling down old pools and the cluster has stabilized:
*   **Check Active Nodes**: Run `kubectl get nodes -o wide`. You should only see the `default-pool` nodes and the node pool representing your highest-priority valid `ComputeClass` rule (e.g., `nap-e2-standard-4-sp-...`).
*   **Check Autoscaler Status**: Inspect the `cluster-autoscaler-status` ConfigMap:
    ```bash
    kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml
    ```
    Verify that:
    *   Only the desired node groups are listed under `nodeGroups`.
    *   `scaleUp` status is `NoActivity`.
    *   `scaleDown` status is `NoCandidates` (meaning no nodes are currently pending deletion).

### 2. How to Test and Verify Actual "Active Migration"
If you want to test GKE's ability to **automatically migrate a running workload** to a higher priority node pool when it becomes available (without deleting the workload):

*   **Step 1: Enable Active Migration**:
    Uncomment `activeMigration` in your `ComputeClass` spec:
    ```yaml
    spec:
      activeMigration:
        optimizeRulePriority: true
      nodePoolAutoCreation:
        enabled: true
    ```
*   **Step 2: Simulate lower-priority scheduling**:
    Temporarily block your highest priority (e.g., set an invalid KMS key or use a machine family that is out of quota). Deploy the workload. It will schedule on the fallback priority (e.g., Priority 2 `t2d`).
*   **Step 3: Resolve the block**:
    Update the `ComputeClass` to fix the highest priority (e.g., use a valid KMS key).
*   **Step 4: Verify Live Migration**:
    Monitor the nodes and pods:
    ```bash
    kubectl get nodes -w
    kubectl get pods -o wide -w
    ```
    You should observe:
    1.  GKE automatically creates the new high-priority node pool (`e2`).
    2.  GKE **cordons** the old fallback node pool (`t2d` status becomes `Ready,SchedulingDisabled`).
    3.  The workload Pod is evicted and rescheduled to the new `e2` node **without manual intervention**.
    4.  The old `t2d` node pool is scaled down and deleted.

## Recreating the Project Setup

To recreate this test environment from scratch, follow these steps:

### Step 1: Create the GKE Standard Cluster
Create a basic GKE Standard cluster with a default node pool:
```bash
gcloud container clusters create ducdo-gke-cc \
    --zone=us-central1-f \
    --num-nodes=2 \
    --machine-type=e2-medium
```

### Step 2: Configure NAP Defaults (Secure Boot)
To configure the global defaults for auto-provisioned nodes (like Secure Boot), you must temporarily enable NAP with the configuration file:
```bash
# Enable NAP and apply the Secure Boot configuration
gcloud container clusters update ducdo-gke-cc \
    --zone=us-central1-f \
    --enable-autoprovisioning \
    --max-cpu=20 \
    --max-memory=80 \
    --autoprovisioning-config-file=ap-config.yaml
```
*(Ensure `ap-config.yaml` is present in your working directory with the `shieldedInstanceConfig` settings)*

### Step 3: Disable Cluster-wide NAP (For NAP-less Mode)
Disable the global autoscaler auto-provisioning. GKE will retain the defaults you configured in Step 2:
```bash
gcloud container clusters update ducdo-gke-cc \
    --zone=us-central1-f \
    --no-enable-autoprovisioning
```

### Step 4: Apply ComputeClass and Workload
Apply your resources to the cluster:
```bash
# Apply the ComputeClass (ensure spec.nodePoolAutoCreation.enabled is true)
kubectl apply -f computeclass.yaml

# Deploy the workload (which targets the ComputeClass via nodeSelector)
kubectl apply -f workload.yaml
```

---

## Tearing Down (Cost Saving)
To delete the GKE cluster and all auto-created resources:
```bash
gcloud container clusters delete ducdo-gke-cc \
    --zone=us-central1-f \
    --quiet
```

## Notes

```bash
# To validate cluster level NAP settings
gcloud container clusters describe ducdo-gke-cc \
  --zone=us-central1-f \
  --format="yaml(autoscaling)"
    
## What to look for in the output:
  
#  enableNodeAutoprovisioning : If  true , cluster-wide NAP is enabled. If this field is missing or  false , global NAP is disabled.                                                                                                                       
#  resourceLimits : Defines the maximum (and minimum) CPU/Memory limits the cluster can scale to. NAP requires these limits to be set to function.                                                                                                             
#  autoprovisioningNodePoolDefaults : Shows the default settings (Service Account, Image Type, Scopes, Shielded VM config) that  GKE will use whenever it auto-creates a node pool.                                                                              
#  autoprovisioningLocations : The zones where NAP is allowed to provision new nodes.

# To list all nodes and the node pool they belongto:                                                                             
kubectl get nodes -o custom-columns=NODE_NAME:.metadata.name,NODE_POOL:.metadata.labels."cloud\.google\.com/gke-nodepool"     

# To list only the nodes that were created by Node Auto-Provisioning (NAP) ComputeClass:
kubectl get nodes -l cloud.google.com/gke-nodepool-auto-created=true 

# Delete node pool
gcloud container node-pools delete nap-t2d-standard-4-j5unswyp \
  --cluster=ducdo-gke-cc \
  --zone=us-central1-f
```

## Findings

1. According to the official  `ComputeClass`  schema definition, if the  `nodePoolAutoCreation`  block is omitted or commented out, it defaults to disabled ( enabled: false ).
1. Disabling  nodePoolAutoCreation  in a  ComputeClass  only prevents GKE from creating new node pools for future workloads. It does not automatically delete or clean up node pools that were already created by that class. 
1. If both cluster NAP and computeclass NAP are disabled, pods with the according selector will not be placed (i.e. in pending state) if there is no existing matching node.
```bash
# To confirm this is the cause, inspect the pod's events:
kubectl describe pod <POD_NAME>

#Look at the Events section at the bottom of the output. You will likely see warning messages from  default-scheduler  or        cluster-autoscaler  similar to:
## 0/3 nodes are available: 3 node(s) didn't match Pod topology spread constraints/node selector. 
## Scale-up not triggered by autoscaler: ...  (explaining that node auto-provisioning is disabled or limits were reached).      
```
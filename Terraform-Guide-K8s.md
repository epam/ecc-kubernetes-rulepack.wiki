
---

## Table of Contents
1. [Pre-requisites](#pre-requisites)  
    1.1. [Create folders](#create-folders)  
    1.2. [Green/Red folder structure](#greenred-folder-structure)  
    1.3. [IAM folder contents](#iam-folder-contents)  
2. [Rules for Terraform code creation](#rules-for-terraform-code-creation)  
  2.1. [Split terraform resources by service into separate files](#split-terraform-resources-by-service-into-separate-files)  
  2.2. [Content of "provider.tf" file](#content-of-providertf-file)  
  2.3. [Content of "variables.tf" file](#content-of-variablestf-file)  
  2.4. [Content of "terraform.tfvars" file](#content-of-terraformtfvars-file)  
  2.5. [A "resource" block name](#a-resource-block-name)  
  2.6. [Value of the argument "Name"](#value-of-the-argument-name)  
  2.7. [Resource vers](#resource-vers)  
  2.8. [Labels](#labels)   
3. [Terraform language style conventions](#terraform-language-style-conventions)  
4. [Links](#links)

---

## Pre-requisites


### Create folders

Before you start writing a code, you need to create the necessary folders.

Perform the following steps:

1\. In the local branch, in the folder "**terraform**", create a general folder with the name of the policy, e.g., `"ecc-k8s-000-example_policy"`).

2\. In this folder, create three other folders:

*   Folder with <span style="color: green;">"green"</span> infrastructure – name: `"green"`
*   Folder with a YAML file with permissions for a user to run Custodian policy – name: `"iam"`
*   Folder with <span style="color: red;">"red"</span> infrastructure – name: `“red”`

This should look something like this:

![image](images/k8s_example.png)  

> :information_source: **Note**: 
> In some cases, <span style="color: red;">red</span> or <span style="color: green;">green</span> infrastructure building is not possible. 

###  Green/Red folder structure
> ⚠️ **Note - GitHub actions for testing Kubernetes rules**  
> Infrastructure as a code defined in the red and green folders is used to deploy resources when running GitHub actions to test each rule.  
> The infrastructure can be created using only **Kind** or **Terraform**.  
> GitHub action script first checks if there is a file called `config.yaml` if it's present script deploys a Kubernetes cluster with pre-configured resources as set in the `config.yaml` file.  
If the file is absent it initializes a working directory containing Terraform configuration files. And applies changes to the already deployed cluster.   
> If you are using `"null_resource"` to apply changes to core pods (etcd, apiserver, etc) you must add `sleep` for at least 100 seconds after deploying and destroying resources. But in most cases use `config.yaml` to create a cluster with the required configuration.  
> A few complex examples of using `config.yaml`:  
> * [terraform/on-prem/ecc-k8s-034-controller_manager_service_account_private_key_file_argument_is_set/red/config.yaml](https://github.com/epam/ecc-kubernetes-rulepack/blob/main/terraform/on-prem/ecc-k8s-034-controller_manager_service_account_private_key_file_argument_is_set/red/config.yaml)  
> * [terraform/on-prem/ecc-k8s-045-etcd_cluster_peer_auto_tls_argument_is_not_set_to_true/red2/config.yaml](https://github.com/epam/ecc-kubernetes-rulepack/blob/main/terraform/on-prem/ecc-k8s-045-etcd_cluster_peer_auto_tls_argument_is_not_set_to_true/red2/config.yaml)

In the case using Terraform, green and red infrastructure folders have the same structure:

*   Resources that will be created;
*   Default variables (`"variables.tf"`);
*   Terraform vars (`"terraform.tfvars"`);
*   Provider configuration for connecting with Kubernetes cluster (`"provider.tf"`).

For example:

![image](images/green_red_folder.png)

If the cluster has **by default <span style="color: green;">green</span> or <span style="color: red;">red</span> infrastructure** when you deploy it and you don't need to create terraform resources, follow these steps:

1.  Create green or red folder
2.  Create a file in it`default.md`
3.  In the file, add comment:
    
    > When deploying the infrastructure using the _\<tool name that you used to deploy K8s cluster\>_ with version _<version of K8s>_, it has _[green/red]_ infrastructure by default.
    
    To check Kubernetes version execute the following command: `kubectl version --short | grep 'Server Version'`
    

For example:

![image](images/default.png)

### IAM folder contents

In `terrafotm/rule_name/iam` folder, create a file called `[policy-index]-policy.yaml`.

File template:

[policy_index]-policy.yaml
```yaml 
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: custodian-role
rules:
- apiGroups: [...]
  resources: [...]
  verbs: [...]
```
  
<details>
<summary>Click here to expand an example...</summary>
<br/>

047-policy.yaml
```yaml 
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: custodian-role
rules:
- apiGroups: ["rbac.authorization.k8s.io"]
  resources: ["roles"]
  verbs: ["list"]
```
</details>
<br/>
  

To test permissions use ServiceAccount k8s resource with the following configuration file.

iam.yaml
```yaml 
apiVersion: v1
kind: ServiceAccount
metadata:
  name: custodian-account
  namespace: default
  
---
# role with minimum permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
   name: custodian-role
rules:
- apiGroups: [...]
  resources: [...]
  verbs: [...]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: costodian-crb
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: custodian-role
subjects:
- kind: ServiceAccount
  name: custodian-account
  namespace: default
```

Apply this configuration file and set up context:

```bash
kubectl apply -f iam.yaml
kubectl config set-credentials custodian-account --token=$(kubectl  create token custodian-account --duration 720h)
kubectl config set-context --current --user=custodian-account
# you can check granted permissions
kubectl auth can-i --list
```

## Rules for Terraform code creation

### Split terraform resources by service into separate files

If you have a script with multiple resources, it is recommended to create separate files for the main of them.

### Content of "provider.tf" file

```tf
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2"
    }
  }
}

provider "kubernetes" {
  config_path    = var.kubeconfig-path
  config_context = var.context
}
```

### Content of "variables.tf" file

```tf
variable "context" {
  type        = string
  description = "Context name to use to access a cluster"
}

variable "kubeconfig-path" {
  type        = string
  description = "Path to kubeconfig file to find the information Terraform needs to choose a cluster and communicate with the API server of a cluster"
}
```

### Content of "terraform.tfvars" file

```tf
context         = "c7n"
kubeconfig-path = "~/.kube/config"
```
### A "resource" block name

The "resource" block name should be assigned according to the recommendations below:

*   If the resource module creates a **single resource** of a specific service, the resource name should be `this` :

```tf
resource "kubernetes_cluster_role_v1" "this" {
  # ... remaining arguments omitted
}
```

*   If you have **multiple resources** of a specific service, then more descriptive names should be assigned: `private`, `public`, or `main` :

```tf
resource "kubernetes_namespace_v1" "public" {
  # ... remaining arguments omitted
}
```

*   If you have **multiple resources but with the same or similar configurations**, their functionality should be described in a comment before the resource name. You can also name them `cluster_role1`, `cluster_role2`:

```tf
# resource description
resource "kubernetes_cluster_role_v1" "cluster_role1" {
  # ... remaining arguments omitted
}
```


### Value of the argument "Name"

Value of the argument "Name" must include:

*   Rule ID;
*   Resource description;
*   Infrastructure identification: `"green"` or `"red"`.

For example:

```tf
resource "kubernetes_role" "this" {
  metadata {
    name = "role-010-green"
    # ... remaining arguments omitted
  }
  ...
}
```

### Resource version

When creating a Kubernetes resource, **choose a Terraform resource suffixed with** their corresponding Kubernetes **API version** (e.g `v1`, `v2`, `v2beta1`). 

Resources without versions in the name will continue to be supported and maintained as is through to v3.0.0 of the provider, at which point they will be marked as deprecated and then subsequently removed in v4.0.0.

More details - [here](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs/guides/versioned-resources).

### Labels

Labels should contain the **rule name** and **compliance status** - <span style="color: green;">"green"</span> or <span style="color: red;">"red"</span>:

```tf
resource "resource" "this" {
  metadata {
    name = "010-role-green"
    labels = {
      CustodianRule = "ecc-k8s-000-example_policy"
      ComplianceStatus = "Green"
    }
  }
  # ... remaining arguments omitted
}
```

## Terraform language style conventions

The `terraform fmt` command is used to rewrite Terraform configuration files to a canonical format and style. This command applies a subset of [Terraform language style conventions](https://www.terraform.io/docs/language/syntax/style.html), along with other minor adjustments for readability.

The canonical format may change in minor ways between Terraform versions, so after upgrading Terraform, it is recommended to proactively run `terraform fmt` on modules.

## Links

*   [Kubernetes documentation - Kubernetes Provider](https://registry.terraform.io/providers/hashicorp/kubernetes/latest/docs)
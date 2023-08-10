\* DoD (Definition of Done)

---
## Table of Contents
1. [Create Terraform script](#create-terraform-script)  
2. [Create static rule](#create-static-rule)   
3. [Create a file with minimal permissions](#create-a-file-with-minimal-permissions)  
---

## Create Terraform script

In order to test the rules, we create two infrastructures using Terraform – **<span style="color: red;">red</span>** and **<span style="color: green;">green</span>**.   
The **<span style="color: green;">green</span>** one is used to check that rule returns **0 resources**, when there are no resources that violate the rule. There can be **several <span style="color: green;">green</span> infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  
The **<span style="color: red;">red</span>** one is used to check that rule returns **1 resource**, when there is a resource that violates the rule. There can be **several <span style="color: red;">red</span> infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  

These Terraform scripts must be written in accordance with this guide – [Terraform - K8s Guide](https://github.com/epam/ecc-kubernetes-rulepack/wiki/Terraform-K8s-Guide).  
You should add comments to scripts if some steps must be done manually, or if you think these comments can help others to run terraform infrastructure successfully as it was designed. 

## Create static rule

Rules name convention - see [here](https://github.com/epam/ecc-kubernetes-rulepack/wiki/Rules-name-convention)

A policy should have the following format:

```yaml
policies:
  - name: ecc-k8s-[id]-[rule_name]
    resource: k8s.[resource_name]
    description: |
      [Policy description in case a resource(-s) found] 
    filters:
      ...
    metadata:
      ...
```

<details>
<summary>Click here to expand an example...</summary>
<br/>

```yaml   
policies:
  - name: ecc-k8s-010-minimize_wildcard_use_in_roles
    description: |
      Role uses wildcard "\*" which matches all items
    resource: k8s.role 
    filters:
      ...
```
</details>
<br/>


**Check that rule works.** Deploy <span style="color: green;">green</span> and <span style="color: red;">red</span> terraform infrastructure and run a rule.

When red infrastructure is deployed, you must write and check **remediation** to a rule.


## Create a file with minimal permissions

Create a file with minimal permissions for running the rule, more info in [Terraform - K8s Guide - IAM folder contents](https://github.com/epam/ecc-kubernetes-rulepack/wiki/Terraform-Guide-K8s#iam-folder-contents).

Update file _**/iam/custodian-permissions.yaml**_ that stores permissions necessary for all rules, make sure there are no duplicates.
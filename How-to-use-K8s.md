
This page describes how to install and use **Cloud Custodian** for **K8s**.  

---

## Table of Contents
1. [Pre-requisites](#pre-requisites)  
    1.1. [Install Python 3](#install-python-3)  
    1.2. [Install Minikube (local development)](#install-minikube-(local-development))  
2. [Install Cloud Custodian](#install-cloud-custodian)  
3. [Scan a project](#scan-a-project)  
  3.1. [Explore Cloud Custodian](#explore-cloud-custodian)  
  3.2. [Run a policy](#run-a-policy)  
4. [Useful links](#useful-links)

---

## Pre-requisites

### Install Python 3 

Cloud Custodian supports Python 3.8 and higher. The recommended version is Python 3.8.

**On Ubuntu**

Run the following command:

```bash
sudo apt update
sudo apt-get install python3.8
```
Then, install **pip** and **venv**:
```bash
sudo apt-get install python3-pip
sudo apt-get install python3.8-venv
```
  

**On MacOS with Homebrew**

Run the following command:
```bash
/usr/bin/ruby -e "$(curl -fsSL http://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install python3
brew install git
```
Installing **python3** will get you the latest version of Python 3 supported by Homebrew, currently Python 3.9.



### Install Minikube (local development)

To authenticate to Cloud Custodian, you need to install **minikube** first. 

**On Ubuntu:**

1. To install the latest minikube stable release on x86-64 Linux using binary download:
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```
2. Start your cluster:
```bash
minikube start
```

**On MacOS:**

1. To install the latest minikube stable release on x86-64 macOS using binary download:
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube

```
2. Start your cluster:
```bash
minikube start
```

## Install Cloud Custodian

1. Install the latest version from the repository:

```bash
git clone https://github.com/cloud-custodian/cloud-custodian.git
git clone https://github.com/epam/ecc-kubernetes-rulepack.git
```

2. Set up your own virtual environment.

To do so, use the **venv** module and upgrade **pip** to the latest version:
```bash
python3.8 -m venv custodian
source custodian/bin/activate
pip install --upgrade pip
```
3. Install Cloud Custodian:
```bash
pip3 install -e ./cloud-custodian/
pip install -e ./cloud-custodian/tools/c7n_kube
```
> :information_source: **Note**: 
> To use  Cloud Custodian once again, run the following command:
> ```bash
> source custodian/bin/activate
> ```
  

The alternative way to install Cloud Custodian using **make**:
```bash
cd path/to/cloud-custodian
python3.8 -m venv .venv
source .venv/bin/activate
pip install poetry
make install
```

## Scan a project

Cloud Custodian is configured to manage cloud resources using policies. Custodian policies are expressed in YAML file that follows a predetermined schema to describe what you want the Custodian to do. 

There are three main components to a policy:

*   **resource:**  the type of resource to run the policy against;
*   **filters:**  criteria to narrow down the set of resources;
*   **actions:**  directives to take on the filtered set of resources.

### Explore Cloud Custodian

To obtain the information below, run the following commands:

*   To see a list of available commands, run `custodian -h`.
*   To see the complete list of cloud resources against which you can run policies, run  `custodian schema`.
*   To invoke command-line help with more information about policy schema details, run  `custodian schema -h`.
*   To see the available resources for a specific cloud provider, run  `custodian schema <cloud-provider>`, for example: `custodian schema k8s`.
*   To see the available filters and actions for each resource, run `custodian schema <cloud-provider>.<resource>`.

To run a policy, go to folder **ecc-kubernetes-rulepack/policies/{on-prem/aws/gcp/azure}** : 
```bash
cd ecc-kubernetes-rulepack/policies/{on-prem/aws/gcp/azure}
```

### Run a policy

Run the following command to execute the policy with Custodian:
```bash
custodian run --cache-period=0 --output-dir=. ecc-k8s-001-apiserver_anonymous_auth_argument_is_set_to_false.yml
```

If successful, you will see the output similar to the following on the command line:
```bash
2021-10-08 13:55:58,214: custodian.policy:INFO policy:ecc-k8s-001-apiserver_anonymous_auth_argument_is_set_to_false resource:k8s.pod count:1 time:0.37
```

You should also find a new policy directory with log and other files. The name of this directory will match the name of the policy you are using. The following files are stored in the directory:

*   **custodian-run.log**  – log file;
*   **metadata.json**  – information in JSON format about the scanning process and description of the rule itself;
*   **resources.json**  – description of resources in JSON format that does not comply with the rule.

## Useful links

**Check the resources below to find more information about Cloud Custodian, K8s, and the rules:**

*   Official Cloud Custodian documentation: https://cloudcustodian.io/; 
*   You can use the git repository for Cloud Custodian installation: https://github.com/cloud-custodian/cloud-custodian.git; 
*   Policies for analyzing K8s using Custodian: https://github.com/epam/ecc-kubernetes-rulepack.git; 
*   Minikube installation: https://minikube.sigs.k8s.io/docs/start/; 
*   What is Cloud Custodian?: https://www.youtube.com/watch?v=bGtQiGQOkHs.
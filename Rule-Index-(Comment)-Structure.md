# Rule Index (Comment) Structure
---
## Table of Contents
1. [Structure of the Index](#structure-of-the-index)
2. [Attribute Mappings](#attribute-mappings)  
  2.1. [Cloud Mapping](#cloud-mapping)  
  2.2. [Platform Mapping](#platform-mapping)  
  2.3. [Category Mapping](#category-mapping)  
  2.4. [Service Section Mapping](#service-section-mapping)  
  2.5. [Source Mapping](#source-mapping)  
  2.6. [Customization Mapping](#customization-mapping)  
  2.7. [Multiregional Mapping](#multiregional-mapping)  
---

## Structure of the Index

The Index (comment) structure follows a pattern that represents different metadata attributes of a rule. The Index contains 10 digits and have following structure:

1. Cloud: Represents the cloud provider where the rule is applicable. (2 digits)
2. Platform: Represents the platform where the rule is applicable. (2 digits)
3. Category: Represents the category of the rule, indicating its purpose or focus. (2 digits)
4. Service Section: Represents the cloud service section to which the rule applies. (2 digits)
5. Source: Represents the source of the rule (e.g., benchmark). (2 digits)
6. Customization: Indicates whether the rule has 'customization' (1) or not (0). (1 digit)
7. Multiregional: Indicates whether the rule is multiregional (1) or not (0). (1 digit)

Example of Index structure:

<img src="images/index01.jpg" width=40% height=40%>

Example of how to use tables and indexes to define metadata attributes:

<img src="images/index02.jpg" width=40% height=40%>

## Attribute Mappings

Here are the attribute mappings used to construct the Index (comment):

### Cloud Mapping
<html>
<body>
<!--StartFragment-->

Cloud | Index
-- | --
None | 00
AWS | 01
AZURE | 02
GCP | 03

<!--EndFragment-->
</body>
</html>

### Platform Mapping
<html>
<body>
<!--StartFragment-->

Platform | Index
-- | --
None | 00
Kubernetes | 01
OpenShift | 02
Kubernetes and OpenShift | 03

<!--EndFragment-->
</body>
</html>


### Category Mapping
<html>
<body>
<!--StartFragment-->

Category | Index
-- | --
Logging | 19
Resource configuration | 20
Secure access management | 22
Secure configuration | 23
Data protection | 25
API protection | 26
Key, Secrets, and Certificate management | 29
Network security | 30
Access control | 33
Resources not publicly accessible | 40
Encryption of data at rest | 43
Encryption of data in transit | 44
Backups enabled | 49
High availability | 50

<!--EndFragment-->
</body>
</html>

### Service Section Mapping
<html>
<body>
<!--StartFragment-->

Service Section | Index
-- | --
API Server | 19
Controller Manager | 20
etcd | 21
General Policies | 22
Pod Security Standards | 23
RBAC and Service Accounts | 24
Scheduler | 25
Secrets Management | 26

<!--EndFragment-->
</body>
</html>

### Source Mapping
<html>
<body>
<!--StartFragment-->

Source | Index
-- | --
EPAM | 20
CIS Kubernetes Benchmark v1.7.0 | 23
CIS RedHat OpenShift Container Platform Benchmark v1.4.0 | 24

<!--EndFragment-->
</body>
</html>

### Customization Mapping
| Customization | Index |
|---------------|----|
| Present       | 1  |
| Absent        | 0  |

### Multiregional Mapping
| Multiregional | Index |
|---------------|----|
| Present       | 1  |
| Absent        | 0  |
# Rule Index (Comment) Structure
---
## Table of Contents
1. [Structure of the Index](#structure-of-the-index)
2. [Attribute Mappings](#attribute-mappings)  
  2.1. [Cloud Mapping](#cloud-mapping)  
  2.2. [Category Mapping](#category-mapping)  
  2.3. [Service Section Mapping](#service-section-mapping)  
  2.4. [Source Mapping](#source-mapping)  
  2.5. [Customization Mapping](#customization-mapping)  
  2.6. [Multiregional Mapping](#multiregional-mapping)  
---

## Structure of the Index

The Index (comment) structure follows a pattern that represents different metadata attributes of a rule. The Index contains 10 digits and have following structure:

1. Cloud: Represents the cloud/technology provider where the rule is applicable. (2 digits)
2. Category: Represents the category of the rule, indicating its purpose or focus. (2 digits)
3. Service Section: Represents the section of the cloud service to which the rule applies. (2 digits)
4. Source: Represents the source of the rule (e.g., benchmark). (2 digits)
5. Customization: Indicates whether the rule have 'customization' (1) or not (0). (1 digit)
6. Multiregional: Indicates whether the rule is multiregional (1) or not (0). (1 digit)

Example of Index name structure:

<img src="images/names.png" width=75% height=75%>

Example of how to use tables and indexes to define metadata attributes:

<img src="images/indexDark.png" width=75% height=75%>

## Attribute Mappings

Here are the attribute mappings used to construct the Index (comment):

### Cloud Mapping
<html>
<body>
<!--StartFragment-->

Cloud/Technology | Index
-- | --
Kubernetes | 03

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
Key management | 29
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
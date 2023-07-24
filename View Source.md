### Commit message structure is  **type: message**

For example, new: added policy ecc-k8s-021-policy_name

  
Standard types:

| Type | Group name | Comment example | Description |
| --- | --- | --- | --- |
| new | New Policies | added policy ecc-gcp-021-policy_name |
|upd |Updates|updated policies 017, 124 <br> updated a number of policies (see the list in the commit message) | upd due to new policy vision (for example, expanding rule filter conditions) |
| p-fix | Policy Fixes | fixed policies 043, 342 <br>fixed a number of policies (see the list in the commit message) |fix of the incorrect implementation|
|tf-fix|Terraform Fixes|fixed terraform for policies 043, 342 <br> fixed a number of terraform files for policies (see the list in the commit message)||
|t-fix|Test Fixes|fixed tests for policies 043, 342 <br>fixed a number of tests for policies (see the list in the commit message)||
|del|Deletions|deleted policies 012, 129 <br>deleted terraform for policy 235 <br>deleted tests for policy 012||
|doc|Documentation Changes|added "How to use" info updated "Smth" info||
  
*commit with type [new] must include only one policy

*if it's more than 20 updates/fixes in one commit, use the commit message with '(see the list in the commit message)' and then write policy numbers after the blank row:

> upd: updated a number of policies (see the list in the commit message)  
> 012, 623, 124, 227...

  
Commits with messages, that have no type, will be added to the group Other Changes.
To exclude a commit from the changelog file use type [skip].
- [[home]]
- [[cloud]]
---
# Terraform
- https://www.terraform.io/docs/index.html
- https://registry.terraform.io/

```
terraform apply -input=false -auto-approve
terraform taint -module=pruf_qa.host aws_instance.host
tf show |grep -A2 'aws_iam_access_key.user_file_'
terraform state rm module.EzFeedFeedWorker
tf destroy -force -refresh=false # when bucket is already gone
```
## Create a graph with dot
```
terraform graph | dot -Tpdf > tf-graph.pdf
```
## Debugging
https://www.terraform.io/docs/internals/debugging.html
```
export TF_LOG=DEBUG
```

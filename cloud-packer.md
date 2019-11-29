- [[home]]
- [[cloud]]
---
### Sample
```
{
  "variables": {
    "profile": "myprofile1",
    "region": "us-east-1"
  },
  "builders": [
    {
      "type": "amazon-ebs",
      "access_key": "{{user `aws_access_key`}}",
      "secret_key": "{{user `aws_secret_key`}}",
      "ami_name": "my-new-ami-{{timestamp}}",
      "instance_type": "t2.large",
      "region": "us-west-2",
      "source_ami": "ami-xxx",
      "ssh_username": "ubuntu"
    }
  ],
  "provisioners": [
    {
      "type": "chef-solo",
      "cookbook_paths": [
        "../cookbooks"
      ],
      "run_list": [
        "my::recipe-name"
      ]
    }
  ]
}
```
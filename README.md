Terraform Module to provision an AWS EC2 instance with the ubuntu ami and installed docker in it.

Not intended for production use. It is an example module.

It is just for showing how to create a publish module in Terraform Registry.

Usage:

```hcl

provider "aws" {
  region = "us-east-1"
}

module "docker_instance" {
    source = "RahmatullahF/terraform-aws-docker-installed-ec2-b424/aws"
    key_name = "enter_your_key_name_without .pem"
}


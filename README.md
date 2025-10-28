# Terraform: Using AWS Data Sources to Fetch Caller Identity and Region

## 📖 Introduction

This Terraform exercise focuses on utilizing **AWS data sources** to retrieve your **AWS Caller Identity** and **current AWS Region**.
You’ll learn how to define data sources for both, and then use Terraform outputs to display the retrieved information.
This hands-on task strengthens your understanding of Terraform data sources and AWS provider metadata.

---

## 🎯 Objectives

By completing this exercise, you will:

* Define an **AWS Caller Identity** data source to fetch the current caller information.
* Define an **AWS Region** data source to fetch the current region.
* Create outputs to print:

  * The AWS **Caller Identity** (including Account ID, ARN, and User ID)
  * The **AWS Region**

---

## 🧩 Prerequisites

* [Terraform](https://developer.hashicorp.com/terraform/downloads) installed.
* An [AWS account](https://aws.amazon.com/free/) configured locally.
* IAM permissions to view AWS identity and region data.
* Basic familiarity with Terraform commands (`init`, `plan`, `apply`, `destroy`).

---

## ⚙️ Configuration Overview

### 1. AWS Caller Identity Data Source

```hcl
data "aws_caller_identity" "current" {}
```

This retrieves the identity of the caller—useful for auditing and dynamic references in configurations.

---

### 2. AWS Region Data Source

```hcl
data "aws_region" "current" {}
```

This returns metadata about the current region where Terraform operations are being executed.

---

### 3. Output Variables

Display the retrieved caller identity and region information:

```hcl
output "caller_identity" {
  description = "AWS Caller Identity details"
  value = {
    account_id = data.aws_caller_identity.current.account_id
    arn        = data.aws_caller_identity.current.arn
    user_id    = data.aws_caller_identity.current.user_id
  }
}

output "current_region" {
  description = "AWS Region currently in use"
  value       = data.aws_region.current.name
}
```

---

## 🚀 Deployment Steps

```bash
terraform init
terraform plan
terraform apply
```

To remove all created outputs:

```bash
terraform destroy
```

---

## 🔗 Useful Resources

* [AWS Caller Identity Data Source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity)
* [AWS Region Data Source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region)
* [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest)

---

## 🧑‍💻 Author

**Toka El-Debeky**
Full Stack & Cloud Engineer
[LinkedIn](https://www.linkedin.com/in/toka-el-debeky-914595256) | [GitHub](https://github.com/Toka-Eldebeky)

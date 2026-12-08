# AAP golden AMI POC

Small demo content for Ansible Automation Platform on AWS:

- `deploy_rhel_from_ami.yml`: launches RHEL instances from an AMI into an existing **private** subnet (no public IP), tagged so the dynamic inventory picks them up.
- `inventories/aws_ec2.yml`: AWS dynamic inventory source (amazon.aws.aws_ec2) keyed on those tags, connecting by private IP.
- `golden_baseline.yml`: example golden-image controls (password policy, auditd, login banner, hostname standard).
- `retire_instances.yml`: terminates instances created by this demo.

Jobs are meant to run on an execution node inside the customer VPC, so the controller never needs inbound access to the private subnet.

## Job template variables

| Variable | Example | Notes |
|---|---|---|
| `aws_region` | `us-east-2` | |
| `subnet_id` | `subnet-...` | private subnet |
| `security_group_ids` | `["sg-..."]` | allow 22 from the execution node SG |
| `key_name` | `my-keypair` | |
| `vm_names` | `["rhel9-app-01"]` | |
| `ami_id` | `ami-...` | optional; latest RHEL 9 from Red Hat is looked up when empty |
| `instance_type` | `t3.small` | |

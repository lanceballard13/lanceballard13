# Lance Ballard

Security engineer moving from writing about controls to building them in code.

I've spent about 10 years in system administration and DoD cybersecurity: RMF and ATO packages, SSPs, POA&Ms, control assessments, STIGs, and ACAS/Nessus scanning. Now I'm automating that work on AWS with Terraform, Python, and CI/CD pipelines.

Most of my past work lived on systems I can't share, so the projects here rebuild that kind of work in the open, with no real system names or work data.

## What I'm aiming for

Cloud Security Engineer, GRC Engineer (FedRAMP, GovCloud), and DevSecOps roles.

## Certifications

- CISSP (ISC2)
- CISM and CRISC (ISACA)
- AWS Certified Solutions Architect – Associate
- CompTIA Security+ CE
- Studying for: AWS Certified Security – Specialty

## Skills

- **Compliance:** NIST 800-53, RMF, ATO/IATT, SSP, POA&M, STIGs, control assessments
- **Systems:** Windows Server, Red Hat Enterprise Linux, VMware, SQL Server
- **Scripting:** PowerShell, Bash, Python
- **Cloud:** AWS
- **Tools:** ACAS/Nessus, Nmap, Docker
- **Learning now:** Terraform, GitHub Actions, AWS security services (IAM, KMS, Config, Security Hub, GuardDuty)

## Projects

| Project | What it does | Status |
| --- | --- | --- |
| IAM MFA audit | A boto3 script that lists IAM users without MFA | Planned |
| STIG-hardened RHEL on AWS | Terraform deploys RHEL on EC2, Ansible applies STIG settings, OpenSCAP scans and saves the report | Planned |
| Guarded AWS landing zone | Terraform baseline for VPC, logging, encryption and IAM; GitHub Actions runs Checkov and blocks failing merges, with each check mapped to a NIST 800-53 control | Planned |
| Continuous compliance reporting | Python pulls AWS Config and Security Hub findings into a POA&M-style report | Planned |

I'll link each repo here as it ships.

## Connect

- [LinkedIn](https://www.linkedin.com/in/lanceballard13/)

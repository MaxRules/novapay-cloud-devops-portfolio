# NovaPay — AI-Agent-Driven AWS Cloud Infrastructure Account Audit, Cost Mapping & Security Assessment

Role:Cloud & DevOps Engineer  
Project Type:Hands-on engagement based on a real-world fintech scenario  
Cloud Provider:Amazon Web Services (AWS)  
AI Framework / Tooling:Claude Code, AI Agent Orchestration  
Execution Model:Read-only cloud infrastructure audit

---
## 1. Project Overview
NovaPay is a simulated payments platform deployed in my own AWS account as part of a hands-on engineering engagement based on a real-world fintech scenario.

The objective was to conduct an infrastructure audit to establish what resources actually existed in the AWS account, identify which resources were managed through Infrastructure as Code (IaC), uncover infrastructure drift, evaluate security risks, and calculate the estimated monthly infrastructure costs.

I directed a team of AI agents using **Claude Code** to investigate the AWS environment, collect evidence, map infrastructure dependencies, and produce an auditable inventory.

The engagement was conducted using a read-only approach. AI agents were responsible for infrastructure discovery and analysis, while I reviewed their plans, validated the evidence, interpreted the findings, and determined remediation priorities.

**Architecture Diagram:**
[!architecture.png]:(https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/architecture.png)

---
## 2. The Problem
The engineering lead established a straightforward infrastructure management principle:
> "If it isn't in code, it doesn't exist."
The challenge was to determine whether the actual AWS environment reflected that principle.

Three questions guided the engagement:
1. What AWS resources currently exist in the account?
2. Which resources are managed through Infrastructure as Code, and which were created manually?
3. What is the estimated monthly cost of running the platform?
The NovaPay environment consisted of a serverless application core deployed through a CloudFormation stack, alongside legacy infrastructure that had been provisioned manually through the AWS Management Console.

The manually created infrastructure included:
- A legacy EC2 payouts server.
- Its associated security group.
- An 8 GB root EBS volume.
- An additional 30 GB EBS volume.
These resources existed outside the CloudFormation stack, creating infrastructure visibility, governance, reproducibility, and cost-management concerns.

The objective was not simply to list AWS resources. It was to establish the actual state of the environment, identify discrepancies between deployed infrastructure and declared infrastructure, and provide evidence-backed recommendations.

---

## 3. What I Did — Directing AI Agents

I used Claude Code to orchestrate a team of specialized AI agents, assigning responsibilities for infrastructure discovery, inventory analysis, cost mapping, and security assessment.

### 3.1 AI Agent Configuration

- Established a team of role-based AI agents using individual configuration files under `.claude/agents/`.
- Configured a `cloud-engineer` agent to perform AWS infrastructure discovery and analysis.
- Assigned the agent its own limited IAM identity with read-only permissions.
- Used `CLAUDE.md` to provide project instructions, operational context, and guidance for agent execution.
- Maintained a read-only audit approach to prevent agents from making unauthorized infrastructure changes.

### 3.2 AWS Infrastructure Discovery

Directed the agents to:
- Enumerate AWS resources tagged with `project=novapay`.
- Retrieve resources associated with the existing CloudFormation stack.
- Compare the discovered resources against the CloudFormation-managed infrastructure.
- Identify resources that existed outside the stack.
- Separate infrastructure managed through IaC from manually provisioned resources.
This comparison helped identify infrastructure drift and resources that were not represented in the existing deployment configuration.

### 3.3 Architecture Mapping

Directed the agents to generate an AWS account architecture map that distinguished:
- **Green:** Resources managed through the CloudFormation stack.
- **Orange:** Resources manually created outside the CloudFormation stack.
- 
The resulting architecture map provided a visual representation of the infrastructure management gaps.

### 3.4 Infrastructure Cost Analysis

Directed the agents to:

- Identify the AWS resources associated with the NovaPay environment.
- Evaluate the estimated monthly cost of individual resources using publicly available AWS pricing.
- Identify recurring costs associated with unused infrastructure.
- Generate an infrastructure inventory containing resource details and estimated monthly costs.
- Calculate the estimated total monthly infrastructure expenditure.

### 3.5 Engineering Oversight and Validation

My responsibilities included:

- Reviewing the AI agents' execution plans before approving their read-only audit activities.
- Validating the discovered resources against the available AWS evidence.
- Reviewing the generated architecture map and cost inventory.
- Examining the identified security and operational risks.
- Determining the priority of recommended remediation activities.

The AI agents accelerated discovery and analysis, but the final engineering decisions remained under my control.

---

## 4. Results and Key Findings

The audit produced three major outcomes: an infrastructure inventory, a cost assessment, and three evidence-backed risks.

### 4.1 Infrastructure Inventory

The audit identified approximately **30 AWS resources deployed through the CloudFormation stack** and **4 additional resources created manually outside the stack**.

The four manually provisioned resources were:
| Resource | Configuration | Management Status |

|---|---|---|

| Legacy payouts server | EC2 instance | Manually created |

| Security group | Associated with legacy EC2 server | Manually created |

| Root EBS volume | 8 GB | Manually created |

| Additional EBS volume | 30 GB | Manually created |

**Finding:** These resources were not represented in the existing CloudFormation stack, creating a gap between the actual AWS environment and its Infrastructure as Code definition.

### 4.2 Monthly Infrastructure Cost Analysis

The agents evaluated the estimated monthly cost of the discovered infrastructure using AWS public pricing.
**Estimated monthly infrastructure cost:** : (https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/The%20risks%20and%20my%20decision.png)

**Identified unnecessary expenditure:** The unattached 30 GB EBS volume generated recurring storage charges despite not being attached to an EC2 instance.

**Estimated monthly cost of the unused 30 GB volume:** : (https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/The%20risks%20and%20my%20decision.png)

This finding demonstrated how infrastructure that is no longer operationally required can continue generating recurring cloud expenditure.
*Note: Cost figures should reflect the pricing region, resource configuration, and assumptions used in the audit. Public pricing estimates may differ from actual AWS billing.*

### 4.3 Three Security and Operational Risks
The audit identified three significant findings, each supported by evidence and accompanied by a remediation recommendation.

**Risk 1: Publicly Accessible Customer Receipts in Amazon S3**:
**Finding:**

- S3 Block Public Access was disabled.
- The bucket policy allowed public access.
- Customer receipt objects could be accessed by anyone who had a valid link.

**Business impact:**

Customer receipt information was exposed to unauthorized access, creating a potential data confidentiality and privacy risk.

**Recommendation:**

Enable the appropriate S3 Block Public Access settings, remove unnecessary public access permissions, and enforce restrictive bucket policies based on least-privilege access.

**Risk 2: Infrastructure Existing Outside Infrastructure as Code**

**Finding:**

The legacy payouts server and its associated infrastructure were created manually through the AWS Management Console rather than being represented in the team's CloudFormation deployment configuration.

**Business impact:**

- Infrastructure changes could occur without corresponding code changes.
- Configuration reviews and change tracking become more difficult.
- The environment cannot be reliably reproduced using the existing deployment stack.
- Recovery and rebuild activities may require manual intervention.

**Recommendation:**

Bring the unmanaged infrastructure under Infrastructure as Code, review the existing configuration, and establish a controlled deployment and change-management process.

**Risk 3: Unused 30 GB EBS Volume Generating Recurring Costs**

**Finding:**

An additional 30 GB EBS volume was discovered that was not attached to any EC2 instance.

**Business impact:**

The unused storage resource continued generating recurring AWS storage charges without providing operational value.

**Recommendation:**

Verify ownership, retention requirements, backup status, and dependency information before approving deletion. Remove the volume through a reviewed infrastructure change once confirmed unnecessary.

### 4.4 Remediation Priority and Engineering Decision

Based on the evidence, security exposure, operational impact, and financial implications, I established the following remediation order:

| Priority | Finding | Recommended Action |

|---|---|---|

| 1 | Public S3 receipts bucket | Restrict public access and secure customer receipt data. |

| 2 | Infrastructure outside IaC | Bring unmanaged infrastructure under controlled Infrastructure as Code. |

| 3 | Unused 30 GB EBS volume | Verify dependencies and retention requirements, then remove the unused resource. |

**Engineering decision:** 

Address the customer data exposure first, establish infrastructure governance and reproducibility second, and eliminate unnecessary storage expenditure third.

All remediation activities were recommendations from this read-only audit; no infrastructure changes were executed during the engagement.

---
## 5. AWS Account Architecture Map

The architecture map illustrates the distinction between resources deployed through CloudFormation and resources provisioned manually.

**Color classification:**
- Green — Managed through the CloudFormation stack.
- Orange — Manually created resources outside the stack.
- 
NovaPay AWS Account Map - (https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/novapay%20account-map.png)

The map provides a visual representation of infrastructure ownership, deployment management, and the configuration drift identified during the audit.

---
## 6. Project Evidence and Screenshots

The following screenshots document the AI agent configuration, execution oversight, infrastructure inventory, cost analysis, and final engineering decisions.

### 6.1 AI Agent Execution Plan and Approval

![AI Agent Plan and Approval]-[(01-plan-and-go.png)]: (https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/01-plan-and-go.png)

Shows the agent's proposed audit activities and my review and approval before execution.

### 6.2 AI Agent Configuration and Project Instructions

![AI Agents and CLAUDE.md]-[02-agents-and-claude-md.png]:(https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/02-agents-and-claude-md.png)
Shows the role-based agent configuration and project-level instructions maintained in the repository.

### 6.3 AWS Infrastructure Inventory and Cost Analysis

![Infrastructure Inventory and Monthly Costs]-[03-inventory-costs.png]:(https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/03-Iinfra-inventory-md.png)

Shows the discovered AWS resources, individual estimated monthly costs, and overall infrastructure cost inventory.

### 6.4 Security Findings and Remediation Decisions

![Security Findings and Engineering Decisions]-[surprises-and-decision.png]:(https://github.com/MaxRules/novapay-cloud-devops-portfolio/blob/main/The%20risks%20and%20my%20decision.png)

Shows the identified risks, supporting findings, and the remediation priorities established following the audit.

---

## 7. How the Solution Works — End-to-End Workflow

The engagement followed this workflow:

**Step 1 — Deploy the Environment**

NovaPay runs in an AWS account. Its serverless application core is deployed through a CloudFormation stack, alongside additional infrastructure created manually.

**Step 2 — Configure AI Agent Access**

The AI agents operate using their own limited, read-only IAM identity, providing controlled access for infrastructure discovery and analysis.

**Step 3 — Discover and Compare Infrastructure**

The `cloud-engineer` agent enumerates the AWS resources tagged `project=novapay` and compares them against the resources managed by the CloudFormation stack.

**Step 4 — Review and Approve Agent Activities**
I review the proposed execution plan and approve the read-only audit activities before the agent proceeds.

**Step 5 — Generate the Architecture and Cost Inventory**
The agents produce an infrastructure map, resource inventory, and estimated monthly cost breakdown using AWS public pricing.

**Step 6 — Validate Findings and Prioritize Risks**
I review the architecture, inventory, cost analysis, and security evidence to validate the findings and determine the remediation order.

**Step 7 — Document Engineering Recommendations**
The final findings and recommended actions are documented for controlled implementation through reviewed infrastructure code.

---

## 8. What I Learned

### 8.1 AI Agent Orchestration Requires Engineering Oversight
AI agents can accelerate infrastructure discovery, resource analysis, evidence gathering, and technical documentation.

However, their findings still require engineering validation. Defining agent responsibilities, controlling permissions, reviewing execution plans, and validating outputs are essential to maintaining accuracy and accountability.

### 8.2 Infrastructure as Code Must Reflect the Actual Environment

A CloudFormation stack does not automatically represent everything running in an AWS account.

Manually created resources can introduce configuration drift, reduce deployment reproducibility, and create operational blind spots. Infrastructure discovery and reconciliation are therefore important parts of cloud governance.

### 8.3 Small Infrastructure Resources Can Create Unnecessary Costs and Risk

Unused cloud resources can continue generating charges even when they provide no operational value.

Similarly, a single misconfigured storage policy can create a significant security exposure. Regular infrastructure audits help identify these issues before they become larger operational or financial problems.

**Overall takeaway:** 
Combining AI-assisted investigation with human engineering judgment provides a practical approach to improving cloud visibility, security governance, infrastructure reliability, and cost management.

---

## 9. Technology Stack and Tools
| Category | Technologies |

|---|---|
| Cloud Platform | Amazon Web Services (AWS) |

| Infrastructure as Code | AWS CloudFormation |

| AI Development and Orchestration | Claude Code, AI Agents |

| AI Agent Configuration | `.claude/agents/`, `CLAUDE.md` |

| Identity and Access Management | AWS IAM, Least-Privilege Access |

| Compute | Amazon EC2 |

| Storage | Amazon S3, Amazon EBS |

| Serverless | AWS Lambda, API Gateway |

| Application Architecture | Amazon CloudFront, DynamoDB, EventBridge |

| Monitoring and Observability | Amazon CloudWatch |

| Architecture Visualization | Mermaid |

| Version Control | Git, GitHub |

| Cost Management | AWS Public Pricing, Infrastructure Cost Analysis |

---

## 10. Project Conclusion

The NovaPay engagement demonstrated how AI agent orchestration can support a practical AWS infrastructure audit, from resource discovery and architecture mapping to security assessment and cost analysis.

By directing specialized agents through Claude Code, I was able to investigate the actual state of a simulated payments platform, identify discrepancies between deployed infrastructure and Infrastructure as Code, uncover security and operational risks, and establish evidence-based remediation priorities.

The most important outcome was not simply identifying what was wrong. It was establishing what existed, validating the evidence, understanding the business impact, and determining what needed attention first.

**AI agents accelerated the investigation. Engineering judgment determined the outcome.**

---
Name: Maxwell Amanor 
LinkedIn: www.linkedin.com/in/iammaxwellamanor
Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).

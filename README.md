<p align="center">
  <img src="https://raw.githubusercontent.com/skmahe1077/skmahe1077/main/assets/hero-banner.svg" alt="header banner" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=6E56CF&center=true&vCenter=true&width=600&lines=Agentic+AI+%7C+MCP+%7C+AI+Security;Kubestronaut+%7C+IBM+Champion;Platform+Engineering+%7C+Cloud+Native" alt="typing banner" />
</p>

## AI Engineer · AI Platform Engineer · Platform Engineer

---

### About

I design, build, and secure systems for agentic AI: multi-agent orchestration, Model Context Protocol (MCP) servers, retrieval-augmented generation, and the Kubernetes-based platforms that run them. My work spans the full stack, from agent development with LangChain, LangGraph, and Strands Agents, through non-human identity and ephemeral credentials for AI agents, to Terraform-provisioned Kubernetes infrastructure and GitOps delivery pipelines.

I am a Subject Matter Expert contributing to The Linux Foundation's Model Context Protocol Associate and Secure AI Associate certifications, a Kubestronaut, and AWS Certified Generative AI Developer - Professional.

---

### Engineering Focus

<table>
<tr>
<th>AI Engineering</th>
<th>AI Platform Engineering</th>
<th>Platform Engineering</th>
</tr>
<tr>
<td valign="top">

- LangChain and LangGraph
- Agentic AI and multi-agent systems
- LLM application development
- Model Context Protocol (MCP)
- Agent-to-Agent Protocol (A2A)
- Retrieval-Augmented Generation (RAG)
- Amazon Bedrock, AgentCore and Strands Agents
- Agent evaluation, prompt engineering and tool integration

</td>
<td valign="top">

- AI agent runtime infrastructure
- Kubernetes-based AI inference
- AI workload deployment and scaling
- AI security and governance
- Non-human identity and ephemeral credentials
- SPIFFE/SPIRE, agentgateway and HashiCorp Vault
- AI observability, reliability and cost optimization

</td>
<td valign="top">

- AWS and Azure
- Kubernetes, Amazon EKS and ECS
- Terraform and Terragrunt
- Helm, Argo CD and Karpenter
- GitOps and CI/CD
- DevSecOps and policy as code
- Service mesh and observability

</td>
</tr>
</table>

---

### Featured Engineering Projects

**[ai-agent-security](https://github.com/skmahe1077/ai-agent-security)**: Non-human identity for AI agents
Cloud-native AI agent security platform on Amazon EKS. Two agent identities (`order-agent`, `refund-agent`) hold no standing credentials: SPIRE issues short-lived SPIFFE workload identities, Envoy Gateway verifies every call and delegates authorization to Open Policy Agent, Kyverno enforces policy at admission, and Argo CD manages GitOps delivery. Built for a KubeCon + CloudNativeCon talk on moving AI agents from trusted to verified access, and validated end-to-end on a live EKS cluster.
`Python` `Kubernetes` `SPIFFE/SPIRE` `Envoy Gateway` `OPA` `Kyverno` `Argo CD` `Terraform`

**[agentcore-rag-mcp-server](https://github.com/skmahe1077/agentcore-rag-mcp-server)**: Cloud operations runbook assistant
An incident-support agent built on Amazon Bedrock AgentCore that combines Retrieval-Augmented Generation over approved operational runbooks with seven MCP tools for permission checks, runbook search, and alarm/resource lookups. Strands Agents runs the agent, AgentCore Gateway exposes the MCP tools, JWT/Cognito authenticates callers, and authorization is re-derived from DynamoDB on every tool call rather than trusted to the model. Write actions require human approval.
`Python` `Strands Agents` `Amazon Bedrock AgentCore` `MCP` `RAG` `Terraform` `Lambda` `DynamoDB`

**[agentgateway_mcp_firewall](https://github.com/skmahe1077/agentgateway_mcp_firewall)**: MCP tool description security
A three-layer defense for MCP tool access: agentgateway handles JWT/OAuth authentication and CEL-based per-tool RBAC, a custom MCP Tool Firewall scans every tool description with eight regex detectors plus an LLM-based semantic detector for prompt injection and data exfiltration patterns, and a kagent-deployed security-auditor agent runs natural-language audits and exposes an A2A interface for CI/CD security gates. MCP servers run as Kubernetes-native resources via kmcp.
`Python` `MCP` `agentgateway` `kagent` `kmcp` `Kubernetes`

**[multicloud-security-mcp](https://github.com/skmahe1077/multicloud-security-mcp)**: Multi-cloud security MCP server
An MCP server unifying security visibility across AWS, Azure, and GCP: 47 tools spanning threat detection, IAM analysis, and compliance, normalized into a single risk-scored finding schema with cross-cloud correlation. Built in TypeScript with Zod-validated inputs, exponential-backoff retry, and read-only operations. Published to npm and PyPI.
`TypeScript` `Node.js` `MCP` `AWS` `Azure` `GCP`

**[multicloud-costopti-mcp](https://github.com/skmahe1077/multicloud-costopti-mcp)**: Multi-cloud cost optimization MCP server
A companion MCP server applying the FinOps Inform/Optimize/Operate framework across AWS, Azure, and GCP: 43 tools for rightsizing, waste detection, and budget forecasting, normalized into a shared cost-item schema with priority-scored recommendations. Shares the same server-factory and retry-strategy design as multicloud-security-mcp. Published to npm and PyPI.
`TypeScript` `Node.js` `MCP` `FinOps`

**[aws-wa-mcp-server](https://github.com/skmahe1077/aws-wa-mcp-server)**: AWS Well-Architected MCP server
An MCP server that runs live, read-only AWS Well-Architected Framework reviews across all six pillars, mapping findings to specific best-practice IDs plus CIS AWS Foundations Benchmark and NIST CSF controls, with a weighted per-pillar health score.
`Python` `MCP` `AWS` `boto3`

**[vault-agentic-iam](https://github.com/skmahe1077/vault-agentic-iam)**: Non-human identity with HashiCorp Vault
A demo built for an IBM TechXchange talk showing non-human identity for an autonomous incident-response agent using HashiCorp Vault's Agentic IAM: a dedicated Agent Registry identity, delegated on-behalf-of authorization, ceiling policies that cap blast radius, and ephemeral per-request authorization that expires immediately after use. Provisions a real EKS cluster, RDS instance, and HCP Vault Dedicated cluster via Terraform, running the secure flow against an insecure standing-credential path side by side.
`Terraform` `HashiCorp Vault Enterprise` `HCP` `EKS` `Shell`

**[knative-serving-inference](https://github.com/skmahe1077/knative-serving-inference)**: AI inference scale-to-zero on EKS
A FastAPI service serving a scikit-learn model on Knative Serving over a multi-AZ Amazon EKS cluster, scaling workloads to zero on idle and back up on demand via Karpenter-provisioned nodes. Includes a dedicated system node pool, Prometheus/Grafana monitoring, and separate demo and production-sized Knative service profiles.
`Python` `FastAPI` `Knative Serving` `Karpenter` `Terraform` `Kubernetes`

---

### Technical Expertise

<p align="center">
  <img alt="Amazon Web Services" src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white"/>
  <img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white"/>
  <img alt="terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=Terraform&logoColor=white"/>
  <img alt="vault" src="https://img.shields.io/badge/Vault-FFD814?style=for-the-badge&logo=Vault&logoColor=black"/>
  <img alt="consul" src="https://img.shields.io/badge/Consul-E03875?style=for-the-badge&logo=Consul&logoColor=white"/>
  <img alt="Github" src="https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=Github&logoColor=white"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-46a2f1?style=for-the-badge&logo=docker&logoColor=white"/>
  <img alt="kubernetes" src="https://img.shields.io/badge/Kubernetes-326ce5?style=for-the-badge&logo=Kubernetes&logoColor=white"/>
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img alt="Ansible" src="https://img.shields.io/badge/ansible-1A1918?style=for-the-badge&logo=ansible&logoColor=white"/>
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=Jenkins&logoColor=white"/>
  <img alt="GitHub Actions" src="https://img.shields.io/badge/Github_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white"/>
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
  <img alt="MCP" src="https://img.shields.io/badge/MCP-6E56CF?style=for-the-badge&logoColor=white"/>
  <img alt="Agentic AI" src="https://img.shields.io/badge/Agentic_AI-FF6F00?style=for-the-badge&logoColor=white"/>
  <img alt="AI Security" src="https://img.shields.io/badge/AI_Security-B91C1C?style=for-the-badge&logoColor=white"/>
  <img alt="ArgoCD" src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"/>
  <img alt="Istio" src="https://img.shields.io/badge/Istio-466BB0?style=for-the-badge&logo=istio&logoColor=white"/>
</p>

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=skmahe1077&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=skmahe1077&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

---

### Certifications

**Kubernetes and Cloud Native**

<p align="left">
<a href="https://www.credly.com/badges/c3263b9d-c226-45de-810a-2eb4c626a389/"><img src="https://images.credly.com/size/150x150/images/cd6c6449-6814-4613-a2d3-13cf4ac5be4f/image.png" width="100" height="100" alt="Kubestronaut"/></a>
<a href="https://www.credly.com/badges/896db8bf-e5df-4b39-a7e5-d64cb70206c1/"><img src="https://images.credly.com/size/150x150/images/8b8ed108-e77d-4396-ac59-2504583b9d54/cka_from_cncfsite__281_29.png" width="100" height="100" alt="CKA"/></a>
<a href="https://www.credly.com/badges/c1f6284d-6778-4359-ab81-b190a9c935f1/"><img src="https://images.credly.com/size/150x150/images/cc8adc83-1dc6-4d57-8e20-22171247e052/blob" width="100" height="100" alt="CKAD"/></a>
<a href="https://www.credly.com/badges/255bba8b-750a-4251-a685-2c4bf039a9d7/"><img src="https://images.credly.com/size/150x150/images/9945dfcb-1cca-4529-85e6-db1be3782210/kubernetes-security-specialist-logo2.png" width="100" height="100" alt="CKS"/></a>
<a href="https://www.credly.com/badges/0ed917b4-e6b3-458f-9718-b018216f94d0/"><img src="https://images.credly.com/size/150x150/images/f28f1d88-428a-47f6-95b5-7da1dd6c1000/KCNA_badge.png" width="100" height="100" alt="KCNA"/></a>
<a href="https://www.credly.com/badges/4e2b6c2b-c34d-4ab4-9704-6e09aded63be/"><img src="https://images.credly.com/size/150x150/images/67dd8a95-8876-4051-9cb9-3d97c204f85a/image.png" width="100" height="100" alt="KCSA"/></a>
<a href="https://www.credly.com/badges/313ccee0-61d5-4592-83c1-fed09aab26fa/"><img src="https://images.credly.com/size/150x150/images/bf3fc97e-a12c-4567-86ea-01639b9b15fb/blob" width="100" height="100" alt="CNPA"/></a>
</p>

**Cloud, AI, and Infrastructure**

<p align="left">
<a href="https://www.credly.com/badges/2258a13d-d801-42cf-af04-495b63524207/"><img src="https://images.credly.com/size/150x150/images/52c6e5ac-9516-4944-a4df-e31b23c9bbf2/blob" width="100" height="100" alt="AWS Certified Generative AI Developer – Professional"/></a>
<a href="https://www.credly.com/badges/d410b9d3-555f-476c-8b75-db8369b6cc83/"><img src="https://images.credly.com/size/150x150/images/9de9a2f7-3259-4720-bb74-095563bb1e49/blob" width="100" height="100" alt="AWS Certified Generative AI Developer – Professional Early Adopter"/></a>
<a href="https://www.credly.com/badges/fac1ef21-c3f3-488a-ab7d-1be8c01ab428/"><img src="https://images.credly.com/size/150x150/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" width="100" height="100" alt="AWS Certified AI Practitioner – Foundational"/></a>
<a href="https://www.credly.com/badges/989981f5-ba4a-4655-8744-75938114811b/"><img src="https://images.credly.com/size/150x150/images/834f2c8d-2d2c-4ce7-9580-02a351c31626/image.png" width="100" height="100" alt="AWS Certified AI Practitioner – Early Adaptor"/></a>
<a href="https://www.credly.com/badges/cdb7ddae-becd-40ab-bd16-7be2d9f8c4d3/"><img src="https://images.credly.com/size/150x150/images/bd31ef42-d460-493e-8503-39592aaf0458/image.png" width="100" height="100" alt="AWS Certified DevOps Engineer – Professional"/></a>
<a href="https://www.credly.com/badges/33740b5b-54e0-4fbf-a2b0-eb799e7cd267/"><img src="https://images.credly.com/size/150x150/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="100" height="100" alt="AWS Certified Solutions Architect – Associate"/></a>
<a href="https://www.credly.com/badges/781d8fe0-ec6d-4457-aa22-fd2f6eb8d17e/"><img src="https://images.credly.com/size/150x150/images/53acdae5-d69f-4dda-b650-d02ed7a50dd7/image.png" width="100" height="100" alt="AWS Certified Security – Specialty"/></a>
<a href="https://www.credly.com/badges/cec6addc-ed0f-4182-8db3-4531f4e36003/"><img src="https://images.credly.com/size/150x150/images/6f40bf38-1725-40d8-99a2-f6bb1bafec0e/blob" width="100" height="100" alt="AWS Agentic AI Demonstrated"/></a>
<a href="https://www.credly.com/badges/7e4dc759-154c-45c3-9564-a9310d668742/"><img src="https://images.credly.com/size/150x150/images/88bc39e8-87f2-4e4b-8013-624d29e00e78/blob" width="100" height="100" alt="AWS Partner: Agentic AI Technical Learning Plan Assessment"/></a>
<a href="https://www.credly.com/badges/405ac363-e4d8-49d9-a7c4-ead9da8cd510/"><img src="https://images.credly.com/size/150x150/images/f5efafe6-ebdc-485c-9ffa-3a05533e634b/blob" width="100" height="100" alt="AWS Knowledge: Amazon EKS"/></a>
<a href="https://www.credly.com/badges/071f4afc-5346-4c41-bf29-de1074c1898c/"><img src="https://images.credly.com/size/150x150/images/ec23e41a-0f32-4a98-9c00-28925621b281/blob" width="100" height="100" alt="Generative AI Leader Certification (Google Cloud)"/></a>
<a href="https://www.credly.com/badges/5f4ebf9d-be6f-4c71-8236-1fae5fb029a2/"><img src="https://images.credly.com/size/150x150/images/df4166cd-84b7-444f-8972-ecc1e1f55783/blob" width="100" height="100" alt="HashiCorp Certified Vault Associate"/></a>
<a href="https://www.credly.com/badges/fb951e61-e2f1-4daf-95c1-f8c2c0ffa59b/"><img src="https://images.credly.com/size/150x150/images/d98ebbc2-1e29-408e-b6c2-07d3116cd10f/blob" width="100" height="100" alt="HashiCorp Certified Terraform Associate"/></a>
<a href="https://www.credly.com/badges/25bd6d32-714f-492e-ab3d-ac8cfed58412/"><img src="https://images.credly.com/size/150x150/images/6727cc49-654e-4d0d-8f17-0baa5e1be7f1/blob" width="100" height="100" alt="HashiCorp Certified: Terraform Associate (003)"/></a>
<a href="https://www.credly.com/badges/980518b6-9c13-4a80-9bf0-060c228cfa8b/"><img src="https://images.credly.com/size/150x150/images/e3c001fd-161d-433a-a7a4-049556d6112d/blob" width="100" height="100" alt="Aviatrix ACE Associate"/></a>
<a href="https://www.credly.com/badges/8f97b080-0927-4dcf-951c-caa7e98e837a/"><img src="https://images.credly.com/size/150x150/images/a2c14e0a-56cb-4990-809a-23b0850c1f96/Training_Badges_LFCA_for_acclaim.png" width="100" height="100" alt="LFCA"/></a>
<a href="https://www.credly.com/badges/3ce2f29e-b132-43a6-8183-582061666e59/"><img src="https://images.credly.com/size/150x150/images/6b924fae-3cd7-4233-b012-97413c62c85d/blob" width="100" height="100" alt="GitHub Copilot Certification"/></a>
<a href="https://www.credly.com/badges/4bab3107-3c22-482d-a1be-a130a4a4c89d/"><img src="https://images.credly.com/size/150x150/images/024d0122-724d-4c5a-bd83-cfe3c4b7a073/image.png" width="100" height="100" alt="GitHub Foundations Certification"/></a>
</p>

- Kubecost Technical Certification

See all badges → [Credly profile](https://www.credly.com/users/mahendran-selvakumar/badges)

<details>
<summary>Courses Completed</summary>

- [Calico Virtualization Operator - Level 1 – Tigera](https://www.credly.com/badges/e4705361-636c-47c1-ba6d-984d620f7966/)
- [Istio Service Mesh – KodeKloud](https://learn.kodekloud.com/user/certificate/6f917115-1fd5-4751-9b82-b4332d5ab9ac)
- [Kustomize – KodeKloud](https://learn.kodekloud.com/user/certificate/3238ae3c-b642-42b7-9512-3b7d63683b36)
- [Lens - Kubernetes IDE – KodeKloud](https://learn.kodekloud.com/user/certificate/96c6d981-4d6f-4acc-a898-0748f8f697c3)
- [HashiCorp Consul – Udemy](https://www.udemy.com/certificate/UC-a13c86ac-d64a-40e7-b658-68380b960e05/)
- [Kubernetes Administrator – Edureka](https://www.edureka.co/my-certificate/38da833a1b834eb65a746bbfc73263d3)
- [LFC102: Inclusive Open Source Community Orientation](https://www.credly.com/earner/earned/badge/eb5e395e-b3c7-4931-b91e-2ff56a51fab5)

</details>

---

### Open-Source Contributions and Exam Development

**Published packages**
- [multicloud-security-mcp](https://github.com/skmahe1077/multicloud-security-mcp): npm & PyPI
- [multicloud-costopti-mcp](https://github.com/skmahe1077/multicloud-costopti-mcp): npm & PyPI

**Exam Developer** (The Linux Foundation) and **Exam Contributor**

<p align="left">
<a href="https://www.credly.com/badges/4311de1e-7b41-4d71-b7b2-312d370a9764/"><img src="https://images.credly.com/size/150x150/images/cdd82cec-9864-4783-b705-33bb721630fe/blob" width="100" height="100" alt="Model Context Protocol Associate"/></a>
<a href="https://www.credly.com/badges/5fe57b39-d140-455d-9b15-40c5c6d5cc52/"><img src="https://images.credly.com/size/150x150/images/e765c235-1c94-4b04-9e79-be61f8c10507/blob" width="100" height="100" alt="PyTorch Certified Associate"/></a>
<a href="https://www.credly.com/badges/db4c2c1d-44d2-4f23-b7b7-5b6441c9ab90/"><img src="https://images.credly.com/size/150x150/images/2e0f4985-427d-47f6-a428-e34537b8b1d6/blob" width="100" height="100" alt="Secure AI Associate"/></a>
<a href="https://www.credly.com/badges/c85dd6db-42fc-4fdf-a0a0-a0e10f131015/"><img src="https://images.credly.com/size/150x150/images/fce0f8bc-4b6e-4979-a66a-5d5a8bee7a74/image.png" width="100" height="100" alt="Kubernetes and Cloud Native Associate"/></a>
<a href="https://www.credly.com/badges/cb8f22a9-8b76-4545-943b-5dc783493c91/"><img src="https://images.credly.com/size/150x150/images/79d6b937-c8b2-4283-8afe-cc3516f0d55e/image.png" width="100" height="100" alt="Linux Foundation Certified IT Associate"/></a>
<a href="https://www.credly.com/badges/cc3f9496-e616-407e-a74b-82106db661e0/"><img src="https://images.credly.com/size/150x150/images/4b9a5dd2-c8f1-4108-bc6f-69a58d458baf/blob" width="100" height="100" alt="Certified Cloud Native Platform Engineering Associate"/></a>
</p>

**Agentic AI Foundation contribution badges**: open-source MCP servers, technical tutorials, and conference talks
<p align="left">
<a href="https://www.credly.com/badges/1404d8db-32dd-485f-ac33-5f2c912fbbd1/"><img src="https://images.credly.com/size/150x150/images/12a8a579-1715-485d-a672-b5c03739050b/blob" width="100" height="100" alt="Build Along Boss"/></a>
<a href="https://www.credly.com/badges/3a28d4d5-5aa9-4433-9ac7-4a38d0ad32fc/"><img src="https://images.credly.com/size/150x150/images/6ff9fbc3-1c48-4f44-8e66-6f5de29f1353/blob" width="100" height="100" alt="Patch Pilot"/></a>
<a href="https://www.credly.com/badges/68d2d6ef-b79f-4535-ba0a-c27f5b60394b/"><img src="https://images.credly.com/size/150x150/images/f2321a7b-21b8-4cf7-93ca-d974e0f4b3e4/blob" width="100" height="100" alt="Room Rallier"/></a>
</p>

---

### Conference Talks and Professional Recognitions

**Talks**
- [Who Let the Agent in? Securing Agentic AI with Non-human Identity in Cloud Native Infrastructure](https://www.youtube.com/watch?v=yXCkXVS92zQ) – CNCF / KubeCon
- [Lightning Talk: How I Built My Laptop Into an MCP Server To Create Secure Cloud Native Infrastructure](https://www.youtube.com/watch?v=ZrBQcK8iC24) – CNCF / KubeCon (Agentics Day)
- [Terraform Beyond CRUD: Bringing Day-2 Operations into Code](https://www.youtube.com/watch?v=tJWjz4nTTvA) – HashiCorp
- [GSDC Learning Series: The Future of Forward Deployed Engineering](https://www.youtube.com/watch?v=2e8EUP9pcUQ) – Global Skill Development Council
- [Stop Managing Secrets Blindly: Building Effective MultiCloud Secrets Hygiene with HCP Vault Radar (26 min)](https://www.youtube.com/watch?v=hzbQky_8Y0Y) – HashiCorp
- [Stop Managing Secrets Blindly: Building Effective MultiCloud Secrets Hygiene with HCP Vault Radar (22 min)](https://www.youtube.com/watch?v=HE_36otw0BE) – HashiCorp
- [The Pivotal Role of HashiCorp Vault in AWS Cloud for Secure and Scalable Infrastructure](https://www.youtube.com/watch?v=RSFEfPBLHK8) – HashiCorp
- [Sentinel in Action: Policy as Code for Secure Terraform Workflows in HCP](https://www.youtube.com/watch?v=3C9sMUgULvY) – HashiCorp

See full playlist → [Tech Talks & Conference Sessions](https://www.youtube.com/playlist?list=PLvZUNgq8Zue_qSv8O00eZNqVBHsGITKap)

**Speaker recognitions**

<p align="left">
<a href="https://www.credly.com/badges/52b6e1fb-2a25-4226-84d1-b1af44bd789c/"><img src="https://images.credly.com/size/150x150/images/f86ee113-48da-4ae4-b3fc-f525d8806502/blob" width="100" height="100" alt="Agentics Day: MCP + Agents EU 2026"/></a>
<a href="https://www.credly.com/badges/7f2535a4-be02-4d30-80c5-6b4aa5dae777/"><img src="https://images.credly.com/size/150x150/images/4d20ca50-f858-4fa3-8c6e-43eeb1ab7d0b/blob" width="100" height="100" alt="Cloud Native AI + Inference Day North America 2026"/></a>
<a href="https://www.credly.com/badges/f4fe343a-b0a1-4da7-915d-7b5cb192463d/"><img src="https://images.credly.com/size/150x150/images/afb12fcc-7f09-4f72-883c-e04f00131e40/blob" width="100" height="100" alt="Cloud Native Sustainability Month 2026"/></a>
<a href="https://www.credly.com/badges/65b71c86-b1f8-46dc-8516-8604323bec92/"><img src="https://images.credly.com/size/150x150/images/9975053b-ceaf-4ce2-aab8-ae8b72e335eb/blob" width="100" height="100" alt="Organizer – Cloud Native Sustainability Month"/></a>
<a href="https://www.credly.com/badges/743b0920-c10b-415c-8b22-6b09d5e88895/"><img src="https://images.credly.com/size/150x150/images/fdb6fd14-fed3-4cac-94b9-dabd35a239d9/blob" width="100" height="100" alt="Hackathon for MCP and AI Agents 2026"/></a>
</p>

**Professional recognitions**

<p align="left">
<a href="https://www.credly.com/badges/f3f231a5-82cb-4a93-8a24-8d0160ca7023/"><img src="https://images.credly.com/size/150x150/images/3a60c41d-1baf-4041-9d32-712f033848d0/blob" width="100" height="100" alt="Agentic AI Foundation Ambassador"/></a>
<a href="https://www.credly.com/badges/1520bd9b-4a79-47b0-8b31-2b7bfb50ed68/"><img src="https://images.credly.com/size/150x150/images/613e5bb1-1fc5-4c2f-8de4-99bc0e9aa6ba/blob" width="100" height="100" alt="Agentic AI Foundation Senior Ambassador (Level 5)"/></a>
<a href="https://www.credly.com/badges/dd71c7de-c0e8-4061-8c05-abf658aaaaef/"><img src="https://images.credly.com/size/150x150/images/dc49432e-1d89-4a4b-9f18-4b05a9bf71b6/image.png" width="100" height="100" alt="AWS Ambassador"/></a>
<a href="https://www.credly.com/badges/8a732ea1-1003-457d-a7dd-d537ae23829b/"><img src="https://images.credly.com/size/150x150/images/1be1a923-f5bb-4001-94bf-468015bf1320/blob" width="100" height="100" alt="HashiCorp Ambassador 2025"/></a>
<a href="https://www.credly.com/badges/447708db-da74-4224-ba2c-b5d4b06d3cd1/"><img src="https://images.credly.com/size/150x150/images/067f61a9-e5b6-496c-98c4-d39364201753/Champions_2026.png" width="100" height="100" alt="IBM Champion 2026"/></a>
<a href="https://www.credly.com/badges/438e0344-dd24-467f-b05d-ead333258e57/"><img src="https://images.credly.com/size/150x150/images/5df0c934-baa6-4eaf-a58f-74045ffb4a42/Influencer_2026.png" width="100" height="100" alt="IBM Influencer 2026"/></a>
<a href="https://www.credly.com/badges/6496e38a-914d-44cd-be07-2134311c543f/"><img src="https://images.credly.com/size/150x150/images/90f87bfa-ca6a-4a82-9d5b-ef574883c28e/Advocate_2026.png" width="100" height="100" alt="IBM Advocate 2026"/></a>
<a href="https://www.credly.com/badges/72b15913-1ddd-4e55-a242-3f59bfe759a2/"><img src="https://images.credly.com/size/150x150/images/277a0aca-64a1-4c6e-ab91-cdba845a2335/Contributor_2026.png" width="100" height="100" alt="IBM Contributor 2026"/></a>
</p>

**Ambassador roles**
<p align="left">
<a href="https://aws.amazon.com/developer/community/community-builders/"><img src="https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2020/07/23/AWS-CBs-blog-image.png" width="100" height="100" alt="AWS Community Builder"/></a>
<a href="https://www.devopsinstitute.com/ambassadors/"><img src="https://www.devopsinstitute.com/wp-content/uploads/2022/05/DOI-Ambassador-Badge.png" width="100" height="100" alt="DevOps Institute Ambassador"/></a>
</p>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=skmahe1077&style=for-the-badge&color=6E56CF" alt="Profile Views" />
</p>

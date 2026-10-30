# Study Reference (as of Oct 22, 2026): Terraform Associate 004, CGOA, KCNA, CKA, CKS: tested objectives, exam facts, study materials and hands-on labs

**Bottom line:** All five exams have a current official objective list. Three of them were revised recently. [certqueen](https://www.certqueen.com/news_Terraform_Associate_Exam_Update_003_Retiring_004_Launching_on_January_8_2026_5282.html) Terraform Associate 004 replaced 003 in January 2026. KCNA moved to a four-domain blueprint on or after November 24, 2025. [github](https://github.com/cncf/curriculum/commits) [linuxfoundation](https://training.linuxfoundation.org/kcna-program-changes/) The CKA competencies were rewritten on February 18, 2025. [linuxfoundation](https://training.linuxfoundation.org/certified-kubernetes-administrator-cka-program-changes/) CKS dates from October 2024, with one Istio wording change in April 2025. [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/) [kodekloud](https://kodekloud.com/community/t/cks-course-inquiry-pod-to-pod-encryption-using-istio/476291) CGOA has not changed since it launched in February 2024. [linuxfoundation](https://www.linuxfoundation.org/press/training-and-certification-launches-gitops-associate-certification)

Before you book, check the Kubernetes version for each exam. Right now CKA runs on **v1.37** and CKS on **v1.35**. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) If your study materials were written before these revisions, assume they are out of date.

## TL;DR
- **Terraform Associate (004) is the current exam.** It is 1 hour, multiple choice, tests Terraform 1.12, costs $70.50 and does not include a free retake. [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate) It has 8 objective groups (37 lettered objectives) with no published weights. [trainingcamp](https://trainingcamp.com/what-is-terraform-associate/) Four topics are new compared with 003: lifecycle rules, custom conditions, ephemeral/write-only values, and HCP Terraform workspaces and projects. [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
- **The CNCF/LF exams:**
  - **CGOA:** 5 domains, 90-minute multiple choice, 75% to pass. [gnoseed](https://gnoseed.com/guides/certified-gitops-associate) [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-mc)
  - **KCNA:** 4 domains (44/28/16/12), 90-minute multiple choice, 75% to pass. [linuxfoundation](https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-associate-kcna-jp/) [open-exam-prep](https://open-exam-prep.com/blog/kubernetes-cloud-native-associate-kcna-exam-guide-2026)
  - **CKA:** 5 domains (25/15/20/10/30), 2-hour hands-on, 66% to pass, K8s v1.37. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/) [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
  - **CKS:** 6 domains (15/15/10/20/20/20), 2-hour hands-on, 67% to pass, K8s v1.35. You must have passed CKA at some point; it does not need to be active. [linuxfoundation +2](https://training.linuxfoundation.org/blog/now-updated-cks-exam/)
  - CGOA and KCNA cost $250; CKA and CKS cost $445. [linuxfoundation +3](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Your Talos homelab is a gap for CKA and CKS.** Talos has no SSH or kubeadm, but the exams test kubeadm install/upgrade, etcd snapshot and restore, static pods, kubelet/systemd troubleshooting, AppArmor, seccomp, Falco, kube-bench and audit-policy flags. Practise these on a throwaway kubeadm cluster (Vagrant/Multipass VMs) plus Killercoda and the two killer.sh sessions included with each exam. Use Talos for Helm, Kustomize, Gateway API, Cilium/Istio mTLS and GitOps practice.

---

## Key Findings (cross-exam summary)

| Exam | Format | Duration | Pass | Price | Retake | Validity | Version tested | Last curriculum change |
|---|---|---|---|---|---|---|---|---|
| Terraform Associate 004 | Multiple choice (true/false, multiple choice, multi-select) | 1 hr | Not published by HashiCorp | $70.50 + tax | **Not included** | 2 yrs | Terraform 1.12 | 004 live Jan 8, 2026 (003 retired Jan 7, 2026) |
| CGOA | Multiple choice, online proctored | 90 min | 75% | $250 | 1 included | 2 yrs | n/a | Launched Feb 21, 2024; no change since |
| KCNA | Multiple choice (60 questions) | 90 min | 75% | $250 | 1 included | 2 yrs | n/a | Updated no earlier than Nov 24, 2025 (curriculum commit Nov 24, 2025) |
| CKA | Hands-on (15–20 tasks) | 2 hr | 66% | $445 | 1 included | 2 yrs | **K8s v1.37** | Competencies revised Feb 18, 2025; CNCF PDF v1.35 posted Mar 3, 2026 |
| CKS | Hands-on (15–20 tasks) | 2 hr | 67% | $445 | 1 included | 2 yrs | **K8s v1.35** | Oct 15, 2024 revision; Istio added Apr 8, 2025; CNCF PDF v1.34 posted Oct 30, 2025 |

What this means: the multiple-choice exams (Terraform, CGOA, KCNA) mostly test vocabulary and precise wording. You will pass them with targeted reading plus practice questions. The hands-on exams (CKA, CKS) test speed with kubectl and with node-level work. For those, the bottleneck is reps on kubeadm-style nodes, not knowing the concepts.

---

## 1. HashiCorp Certified: Terraform Associate (004)

### Version and dates
- **Current exam:** Terraform Associate **(004)**. HashiCorp's certification page lists:
  - Assessment type: multiple choice [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
  - Format: online proctored [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
  - Credential expiration: 2 years [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
  - Duration: 1 hour [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
  - Version tested: **Terraform 1.12** [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
  - Price: "$70.50 USD, plus locally applicable taxes and fees. **Free retake not included.**" [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- **Dates (from third-party guides; HashiCorp did not state them on the pages fetched):**
  - 004 scheduling opened December 9, 2025. [cloudfluently](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition)
  - 003 could last be taken on January 7, 2026. [cloudfluently](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition)
  - 004 launched January 8, 2026. [cloudfluently](https://cloudfluently.com/blog/terraform-associate-003-vs-004-what-s-changed-and-how-to-transition)
  - 003 tested Terraform 1.3. [smenode-academy](https://smenode-academy.com/blog/terraform-certification-2026-is-it-still-worth-it-for-cloud-and-devops-engineers/)
- **Exam-day details:**
  - HashiCorp's official sample-questions page shows three question types: true/false, multiple choice and multi-select. [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) [cloudfluently](https://cloudfluently.com/blog/terraform-associate-004-exam-guide-everything-you-need-to-know)
  - Unofficial sources put the exam at about 57–60 questions. [udemy +2](https://www.udemy.com/course/terraform-associate-004-practice-exams/)
  - HashiCorp does not publish a passing score. The "~70%" figure seen online is unofficial. [examcert](https://www.examcert.app/blog/terraform-associate-guide/)
  - Third-party guides say it is delivered through Certiverse. [mindmeshacademy](https://www.mindmeshacademy.com/certifications/hashicorp/hashicorp-terraform-associate/study-guide)
- **Prerequisites (official):** "Basic terminal skills"; "Understanding of on-premises and cloud architecture." Professional experience is recommended but not required. [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- **Domain weights: not published.** Some prep sites quote percentages per domain (e.g., "~11%", "~19%"). [mindmeshacademy](https://www.mindmeshacademy.com/certifications/hashicorp/hashicorp-terraform-associate/study-guide) These are guesses. Ignore them.
- **Renewal:** you can renew a 004 credential by passing 004 again starting 6 months before it expires, or by passing a Professional or Advanced Terraform exam. [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)

### What changed from 003 to 004 (official "Content differences" list)
- **New topics:**
  - **4f:** `depends_on` and `create_before_destroy` lifecycle rules [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
  - **4g:** validate configuration using custom conditions [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
  - **4h:** ephemeral values and write-only arguments [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
  - **8c:** organize and use HCP Terraform workspaces and projects [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
- Tests Terraform **1.12**. [udemy](https://www.udemy.com/course/terraform-associate-004-practice-exams/) [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
- Includes HCP Terraform content. [udemy](https://www.udemy.com/course/terraform-associate-004-practice-exams/) [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
- The exam content list also links the **`moved`/`removed` blocks**, refresh-only mode, Vault provider secrets, dynamic credentials, drift detection, variable sets, run triggers, and OPA/Sentinel policy enforcement. [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

### Full official objective list (8 groups, 37 objectives), with the official docs and tutorials mapped to each
Source: developer.hashicorp.com/certifications/terraform-associate and the 004 exam content list (developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004).

**1. Infrastructure as Code (IaC) with Terraform**
- 1a Explain what IaC is [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 1b Describe the advantages of IaC patterns [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 1c Explain how Terraform manages multi-cloud, hybrid cloud, and service-agnostic workflows [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs/tutorials:* What is Terraform; Why Terraform; Multi-Cloud Deployment use case; tutorial "Introduction to Infrastructure as Code". [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**2. Terraform fundamentals**
- 2a Install and version Terraform providers [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 2b Describe how Terraform uses providers [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 2c Write Terraform configuration using multiple providers [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 2d Explain how Terraform uses and manages state [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs/tutorials:* Provider Requirements; Dependency Lock File; Provider Block Reference; How Terraform Works with Plugins; Purpose of Terraform State; tutorials "Lock and Upgrade Provider Versions", "Initialize Terraform Configuration", "Manage Resources in Terraform State". [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**3. Core Terraform workflow**
- 3a Describe the Terraform workflow [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 3b Initialize a Terraform working directory [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 3c Validate a Terraform configuration [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 3d Generate and review an execution plan [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 3e Apply changes to infrastructure [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 3f Destroy Terraform-managed infrastructure [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 3g Apply formatting and style adjustments [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs:* Core Workflow; `init`, `validate`, `plan`, `apply`, `destroy`, `fmt`; Resource Graph. [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**4. Terraform configuration**
- 4a Use and differentiate `resource` and `data` blocks [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4b Refer to resource attributes and create cross-resource references [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4c Use variables and outputs [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4d Understand and use complex types [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4e Write dynamic configuration using expressions and functions [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4f Define resource dependencies in configuration [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4g Validate configuration using custom conditions [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 4h Understand best practices for managing sensitive data, including secrets management with Vault [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs/tutorials:* Resources; Data Sources; Resource Addressing; References to Named Values; Variable/Output block references; Complex Types; Built-in Functions; "Validate Your Configuration"; "Use Checks to Validate Infrastructure"; "Validate Modules with Custom Conditions"; "Manage Sensitive Data"; Vault provider; "Protect Sensitive Input Variables"; "Inject Secrets into Terraform Using the Vault Provider". [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**5. Terraform modules**
- 5a Explain how Terraform sources modules [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 5b Describe variable scope within modules [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 5c Use modules in configuration [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 5d Manage module versions [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs/tutorials:* Find and Use Modules; Module Block Reference (incl. `version`); Module Composition; tutorials "Modules Overview", "Use Registry Modules", "Build and Use a Local Module". [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**6. Terraform state management**
- 6a Describe the local backend [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 6b Describe state locking [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 6c Configure remote state using the backend block [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 6d Manage resource drift and Terraform state [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs/tutorials:* Backend block; local backend; State Storage and Locking; Refactor State; Refresh-Only Mode; `moved` and `removed` block references; tutorials "Manage Resource Drift", "Use Refresh-Only Mode". [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**7. Maintain infrastructure with Terraform**
- 7a Import existing infrastructure into your Terraform workspace [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 7b Use the CLI to inspect state [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 7c Describe when and how to use verbose logging [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs:* `import` command and import blocks; `state` command; Debugging Terraform (`TF_LOG`, `TF_LOG_PATH`). [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

**8. HCP Terraform**
- 8a Use HCP Terraform to create infrastructure [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 8b Describe HCP Terraform collaboration and governance features [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 8c Describe how to organize and use HCP Terraform workspaces and projects [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- 8d Configure and use HCP Terraform integration [hashicorp](https://developer.hashicorp.com/certifications/terraform-associate)
- *Docs/tutorials:* Workspaces; Remote Operations; Explorer; Private Registry; Change Requests; Policy Enforcement; Projects; Health; Teams; Run Triggers; Variable Sets; the `cloud` block; `terraform login`; Migrate State; tutorials "Dynamic Credentials", "Drift Detection", "Enforce OPA Policies", "Connect Workspaces with Run Triggers", "Organize Workspaces with Projects". [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)

### Study materials
- **Official and free:**
  - Associate Prep (004) hub: developer.hashicorp.com/terraform/tutorials/certification-004. It contains the learning path (associate-study-004), the exam content list (associate-review-004) and the sample questions (associate-questions-004). [hashicorp +2](https://developer.hashicorp.com/terraform/tutorials/certification-004)
  - Terraform 1.12 versioned docs (paths contain `/v1.12.x/`). [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
  - A free HCP Terraform account (app.terraform.io).
  - The HashiCorp Sandbox. [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004)
- **Paid (reputable):**
  - Bryan Krausen's Udemy 004 practice exams: 6 tests × 57 questions, mapped to the 004 objectives. [udemy](https://www.udemy.com/course/terraform-associate-004-practice-exams/)
  - The Udemy "HashiCorp Certified Terraform Associate 004 Exam Prep Course" (video, labs, practice exam, HCP Terraform section). [udemy](https://www.udemy.com/course/hashicorp-certified-terraform-associate-004/)
  - KodeKloud Terraform Associate course and labs.
  - Pluralsight 004 path. [medium](https://hbayraktar.medium.com/hashicorp-terraform-associate-004-exam-guide-6dc04486c8c4)
- **Avoid "dumps" sites.** Several such sites rank highly for 004 searches.

### Hands-on labs mapped to objectives (do these on your homelab; 20–40 minutes each)
1. **(2a/2c/3b)** Write a config that uses two providers, one of them with an `alias` (e.g., `kubernetes` + `helm` pointed at Talos, or `random` + `local`). Pin versions with `~>`, then:
   - run `init`, read `.terraform.lock.hcl`, and run `init -upgrade`;
   - delete the lock file and observe what happens.
2. **(2d/6a/6b/6c)** Start with the local backend. Migrate to a remote backend (S3-compatible MinIO, or HCP Terraform) using `init -migrate-state`. Then run two concurrent `apply`s to see the lock error, and practise `force-unlock`.
3. **(3c/3d/3g)** Break formatting and syntax on purpose. Run `fmt -check -recursive`, then `validate`, then `plan -out=tfplan` and `show -json tfplan | jq`.
4. **(4d/4e)** Build a `map(object({...}))` variable. Drive resources with `for_each`, `dynamic` blocks, conditionals, and the `cidrsubnet`/`lookup`/`merge` functions; test them in `terraform console`. [medium](https://hbayraktar.medium.com/hashicorp-terraform-associate-004-exam-guide-6dc04486c8c4)
5. **(4f)** Force an ordering with `depends_on`. Set `lifecycle { create_before_destroy = true }` and watch the plan's replacement order. Also try `prevent_destroy` and `ignore_changes`.
6. **(4g)** Add three kinds of check:
   - a variable `validation` block;
   - a resource `precondition`/`postcondition`;
   - a top-level `check` block with a `data` source assertion.
   Then make each one fail.
7. **(4h)** Mark a variable or output `sensitive = true` and confirm it still appears in plain text in state. [hashicorp](https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-questions-004) Then:
   - use an `ephemeral` variable or resource, or a write-only argument (`*_wo`) on a provider that supports it;
   - read a secret from your Vault with the Vault provider.
8. **(5a–5d)** Call one local module and one registry module with a `version` constraint. Pass inputs and consume outputs, and confirm that the child module cannot see root variables.
9. **(6d/7a/7b)** Do the state and import exercises:
   - Change a resource by hand to create drift, then run `plan -refresh-only` and `apply -refresh-only`.
   - Rename a resource and add a `moved` block.
   - Stop managing a resource with a `removed` block that sets `lifecycle { destroy = false }`.
   - Use an `import` block plus `plan -generate-config-out=gen.tf`.
   - Use `state list`, `state show` and `state mv`.
10. **(7c)** Run `TF_LOG=TRACE TF_LOG_PATH=./tf.log terraform plan`, plus `TF_LOG_PROVIDER`.
11. **(8a–8d)** On a free HCP Terraform account:
    - create a project with two workspaces (CLI-driven via the `cloud` block, and VCS-driven);
    - attach a variable set;
    - add a run trigger;
    - enable drift detection/health if your tier allows;
    - attach an OPA or Sentinel policy set;
    - set up dynamic provider credentials.

---

## 2. Certified GitOps Associate (CGOA): Linux Foundation / CNCF / CD Foundation

### Version and exam format
- Launched **February 21, 2024**. [linuxfoundation](https://www.linuxfoundation.org/press/training-and-certification-launches-gitops-associate-certification) There is no versioned revision since.
- Online, proctored, **multiple choice, 90 minutes**. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-gitops-associate-cgoa/)
- **$250**, including **two exam attempts** and a 12-month eligibility window. Valid **2 years**. No prerequisites. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-gitops-associate-cgoa/) [gnoseed](https://gnoseed.com/guides/certified-gitops-associate)
- **Passing score:** 75%, the standard for LF multiple-choice exams. This comes from the LF Multiple Choice FAQ: "A score of 75% or above must be earned to pass." [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-mc) The question count is unofficially reported as 60. [no-slop](https://no-slop.blog/blog/how-to-ace-your-linux-foundation-cncf-exams)
- No external resources are allowed during LF multiple-choice exams. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
- **Weights conflict between sources.** One LF press release lists Tooling at "4 percent". [linuxfoundation](https://www.linuxfoundation.org/press/training-and-certification-launches-gitops-associate-certification) The LF exam page, the CNCF launch blog and every other source give **14%**. [cncf](https://www.cncf.io/blog/2024/02/21/launching-the-new-gitops-associate-certification-cgoa/) [gnoseed](https://gnoseed.com/guides/certified-gitops-associate) 14% is correct, because only 14% makes the domains add up to 100%.

### Domains and competencies (official LF exam page / CNCF curriculum)
- **GitOps Terminology: 20%**
  - Continuous
  - Declarative Description
  - Desired State
  - State Drift
  - State Reconciliation
  - GitOps Managed Software System
  - State Store
  - Feedback Loop
  - Rollback [linuxfoundation](https://trainingportal.linuxfoundation.org/courses/certified-gitops-associate-cgoa)
- **GitOps Principles: 30%**
  - Declarative
  - Versioned and Immutable
  - Pulled Automatically
  - Continuously Reconciled [linuxfoundation](https://trainingportal.linuxfoundation.org/courses/certified-gitops-associate-cgoa)
- **Related Practices: 16%**
  - Configuration as Code (CaC)
  - Infrastructure as Code (IaC)
  - DevOps and DevSecOps
  - CI and CD [linuxfoundation](https://training.linuxfoundation.org/certification/certified-gitops-associate-cgoa/)
- **GitOps Patterns: 20%**
  - Deployment and Release Patterns
  - Progressive Delivery Patterns
  - Pull vs. Event-driven
  - Architecture Patterns (in-cluster and external reconciler, state store management, etc.) [linuxfoundation](https://training.linuxfoundation.org/certification/certified-gitops-associate-cgoa/)
- **Tooling: 14%**
  - Manifest Format and Packaging
  - State Store Systems (Git and alternatives)
  - Reconciliation Engines (Argo CD, Flux, and alternatives)
  - Interoperability with Notifications, Observability, and Continuous Integration Tools [github +2](https://github.com/otkd/CGOA-Study-Guide)

What this means: half the exam (Terminology + Principles) is essentially the OpenGitOps glossary and principles documents, word for word. Your Argo CD experience mostly helps with the 14% Tooling domain [gnoseed](https://gnoseed.com/guides/certified-gitops-associate) and the 20% Patterns domain. **Memorize the exact OpenGitOps v1.0.0 wording:**
1. "A system managed by GitOps must have its desired state expressed declaratively." [github](https://github.com/open-gitops/documents/blob/v1.0.0/PRINCIPLES.md) [opengitops](https://opengitops.dev/)
2. "Desired state is stored in a way that enforces immutability, versioning and retains a complete version history." [github](https://github.com/open-gitops/documents/blob/v1.0.0/PRINCIPLES.md) [opengitops](https://opengitops.dev/)
3. "Software agents automatically pull the desired state declarations from the source." [github](https://github.com/open-gitops/documents/blob/v1.0.0/PRINCIPLES.md) [opengitops](https://opengitops.dev/)
4. "Software agents continuously observe actual system state and attempt to apply the desired state." [github](https://github.com/open-gitops/documents/blob/v1.0.0/PRINCIPLES.md) [opengitops](https://opengitops.dev/)

Distractors often target subtle points:
- "Continuous" does not mean instantaneous. [github](https://github.com/otkd/CGOA-Study-Guide)
- Desired state excludes persistent application data. [opengitops](https://opengitops.dev/blog/1.0-announcement/) [github](https://github.com/otkd/CGOA-Study-Guide)
- A `latest` image tag breaks "versioned". [opengitops](https://opengitops.dev/blog/1.0-announcement/)
- Pushing from CI violates "pulled". [obsium](https://obsium.io/blog/gitops-vs-devops/)

### Study materials
- **Official and free:**
  - opengitops.dev: Principles v1.0.0 [opengitops](https://opengitops.dev/) and the Glossary (github.com/open-gitops/documents). [opengitops](https://opengitops.dev/blog/1.0-announcement/)
  - LF free courses: *Introduction to GitOps (LFS169)* and *Introduction to DevOps and SRE (LFS162)*. [github](https://github.com/otkd/CGOA-Study-Guide)
  - Argo CD docs (argo-cd.readthedocs.io), Argo Rollouts docs, Flux docs (fluxcd.io/flux/concepts), Flagger docs.
  - The CGOA curriculum PDF in github.com/cncf/curriculum. [github](https://github.com/huats/curriculum) [cncf](https://www.cncf.io/training/certification/cgoa/)
- **Unofficial but useful:**
  - otkd/CGOA-Study-Guide on GitHub. [github](https://github.com/otkd/CGOA-Study-Guide) It is community-made, not endorsed, and maps each competency to glossary text. [github](https://github.com/otkd/CGOA-Study-Guide)
  - The CNCF-hosted blog "How to ace the CGOA exam" (Giorgi Keratishvili, Oct 2024). [cncf](https://www.cncf.io/blog/2024/10/30/how-to-ace-the-certified-gitops-associate-cgoa-exam/)
- **Paid:** KodeKloud CGOA course; [devopscube](https://devopscube.com/linux-foundation-certification/) Udemy CGOA practice exams (quality varies; pick recent, well-reviewed ones); LF THRIVE-ONE bundle ($495 with the exam). [linuxfoundation](https://training.linuxfoundation.org/certification-catalog/)

### Hands-on labs (you already run Argo CD, so focus on the gaps)
1. **(Terminology: drift, reconciliation, rollback)** Run `kubectl edit` against an Argo CD-managed Deployment. Watch the OutOfSync status and self-heal (`selfHeal: true`). Then do `git revert` and watch the rollback.
2. **(Pulled vs event-driven)** Install **Flux** next to Argo CD on a separate namespace or cluster. Compare a polling interval with a webhook receiver. Explain why a webhook still counts as "pull" when the agent fetches from the state store. [github](https://github.com/otkd/CGOA-Study-Guide)
3. **(State store alternatives)** Use Flux `OCIRepository`: push manifests as an OCI artifact to a registry and reconcile from that instead of Git.
4. **(Progressive delivery)** Deploy Argo Rollouts canary and blue-green, or Flagger with Istio, which you already have.
5. **(Architecture patterns)** Compare an in-cluster reconciler (Flux per cluster) with an external hub (one Argo CD managing several clusters). Then compare an app-of-apps layout with ApplicationSet.
6. **(Interop)** Wire Argo CD Notifications or the Flux notification-controller to Slack/webhooks. Expose controller metrics to Prometheus.
7. **(Tooling: manifest formats)** Render the same app with plain YAML, Kustomize overlays and a Helm chart, all through Argo CD.

---

## 3. Kubernetes and Cloud Native Associate (KCNA)

### Version and exam format
- **Current blueprint:** the LF program-changes page says KCNA "will be updated no earlier than November 24, 2025". [linuxfoundation](https://training.linuxfoundation.org/kcna-program-changes/) The CNCF curriculum repo has a "KCNA Exam Curriculum" commit dated **Nov 24, 2025**. [github](https://github.com/cncf/curriculum/commits)
- Online, proctored, **multiple choice, 90 minutes**, 60 questions (per LF multiple-choice instructions). [linuxfoundation](https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-associate-kcna-jp/) [open-exam-prep](https://open-exam-prep.com/practice/kcna)
- **75% to pass.** [open-exam-prep](https://open-exam-prep.com/practice/kcna)
- **$250**, including one retake and 12-month eligibility. Valid 2 years. Beginner level, no prerequisites. [github +2](https://github.com/cncf/curriculum/tree/master/kcna)
- Passing CKA or CKAD automatically renews KCNA (LF Multiple Choice FAQ). [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-mc)
- **What changed:** the domains went from five to four. **Observability was folded into Cloud Native Architecture**, and the competency names were rewritten. [computingforgeeks](https://computingforgeeks.com/kcna-study-guide/) The old weights were Fundamentals 46 / Orchestration 22 / Architecture 16 / Observability 8 / App Delivery 8. [passitexams](https://passitexams.com/study-guide/kcna/) **Any guide that still lists those five domains is out of date.** [certcrush](https://www.certcrush.app/blog/kcna-explained-domains-cost-worth-it-2026)

### Domains and competencies (official LF page + CNCF curriculum README)
- **Kubernetes Fundamentals: 44%** [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md)
  - Kubernetes Core Concepts
  - Administration
  - Scheduling
  - Containerization [linuxfoundation](https://training.linuxfoundation.org/kcna-program-changes/)
- **Container Orchestration: 28%** [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md)
  - Networking
  - Security
  - Troubleshooting
  - Storage [linuxfoundation](https://training.linuxfoundation.org/kcna-program-changes/)
- **Cloud Native Application Delivery: 16%** [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md)
  - Application Delivery
  - Debugging [linuxfoundation](https://training.linuxfoundation.org/kcna-program-changes/)
- **Cloud Native Architecture: 12%** [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md)
  - Observability
  - Cloud Native Ecosystem and Principles
  - Cloud Native Community and Collaboration [linuxfoundation](https://training.linuxfoundation.org/kcna-program-changes/)

The official list is coarse: competency names only. In practice, expect questions on:
- control-plane components;
- Pods, Deployments, Services, ConfigMaps and Secrets;
- RBAC;
- taints, tolerations and affinity;
- CRI/OCI;
- CNI and Services/DNS;
- PV/PVC/StorageClass;
- `kubectl logs`/`describe`/`events`;
- GitOps/CI/CD;
- Prometheus, OpenTelemetry and metrics/logs/traces;
- CNCF project maturity (Sandbox/Incubating/Graduated), TAGs and SIGs;
- autoscaling and serverless.

Given your experience, this is mostly ecosystem trivia plus exact definitions. A short sprint should be enough.

### Study materials
- **Official and free:**
  - CNCF curriculum repo, kcna/ folder and KCNA_Curriculum.pdf. [github](https://github.com/cncf/curriculum/blob/master/KCNA_Curriculum.pdf) [github](https://github.com/cncf/curriculum/tree/master/kcna)
  - LF free *Introduction to Kubernetes (LFS158)*.
  - *Introduction to Cloud Infrastructure Technologies* (edX). [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md)
  - kubernetes.io Concepts.
  - CNCF Landscape and glossary (glossary.cncf.io).
  - freeCodeCamp KCNA course (YouTube). [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md)
- **Paid:** LF *Kubernetes and Cloud Native Essentials (LFS250)*, the official course; [github](https://github.com/cncf/curriculum/blob/master/kcna/README.md) [linuxfoundation](https://training.linuxfoundation.org/blog/kubernetes-and-cloud-native-essentials-training-and-kcna-certification-now-available/) KodeKloud KCNA; Udemy practice tests. Before you buy any practice test, check that it uses the **4-domain** blueprint.

### Hands-on labs
Use kind or k3d on a laptop, or your Talos cluster.
1. Deploy, scale and roll back a Deployment. Inspect ReplicaSets.
2. Apply a taint, a toleration and nodeAffinity, and watch a Pod stay Pending.
3. Create a PVC through a StorageClass.
4. Write a NetworkPolicy deny-all, then add an allow rule.
5. Create a ServiceAccount, Role and RoleBinding, and test with `kubectl auth can-i`.
6. Break an image tag and debug with `describe`, `events` and `logs`; try `kubectl debug` with an ephemeral container.
7. Install kube-prometheus-stack, query a metric, and explain metrics vs logs vs traces.
8. Browse landscape.cncf.io and classify 15 projects by maturity level.

---

## 4. Certified Kubernetes Administrator (CKA)

### Version and exam format (official LF page and FAQ, fetched Oct 2026)
- **Kubernetes v1.37.** The LF exam page and FAQ say so explicitly. The environment is "aligned with the most recent K8s minor version within approximately 4 to 8 weeks of the K8s release date". [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- The CNCF curriculum PDF currently linked is **CKA_Curriculum_v1.35.pdf**, [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/) committed March 3, 2026. [github](https://github.com/huats/curriculum) [github](https://github.com/cncf/curriculum/commits) That file tracks the version number only; the competencies are unchanged.
- **Format:** online, proctored, **performance-based**, solved from a command line, **2 hours**. [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md) [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Tasks:** 15–20. This figure is from the LF "Important Instructions: CKA and CKAD" page. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/tips-cka-and-ckad)
- **Pass mark:** **66%** (LF FAQ). [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md) [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
- **Price:** **$445** exam only; $625 with THRIVE-ONE; $645 with LFS258. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Included:** 12-month eligibility, **two exam attempts** (one retake), and **two killer.sh simulator sessions**. [killercoda](https://killercoda.com/cka) Each session gives 36 hours [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) of access and 17 questions, and the two sessions use different question sets. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Validity:** 2 years. CKAs earned before April 1, 2024 were valid for 3 years. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
- **Prerequisites:** none. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Allowed resources (LF "Resources Allowed"):**
  - kubernetes.io/docs (its search is allowed, but you must not open external results); [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - kubernetes.io/blog; [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - helm.sh/docs; [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **CKA only:** gateway-api.sigs.k8s.io; [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - task-specific links in the Quick Reference box; [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - /usr/share docs and distribution packages. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
- **Exam environment:** tasks run on designated SSH hosts. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/tips-cka-and-ckad) You will SSH to nodes and use `sudo` there.

### Domains and every competency (official, effective Feb 18, 2025, still current)
- **Storage: 10%** [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md)
  - Implement storage classes and dynamic volume provisioning
  - Configure volume types, access modes and reclaim policies
  - Manage persistent volumes and persistent volume claims [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Troubleshooting: 30%** [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md)
  - Troubleshoot clusters and nodes
  - Troubleshoot cluster components
  - Monitor cluster and application resource usage
  - Manage and evaluate container output streams
  - Troubleshoot services and networking [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Workloads & Scheduling: 15%** [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md)
  - Understand application deployments and how to perform rolling update and rollbacks
  - Use ConfigMaps and Secrets to configure applications
  - Configure workload autoscaling
  - Understand the primitives used to create robust, self-healing, application deployments
  - Configure Pod admission and scheduling (limits, node affinity, etc.) [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Cluster Architecture, Installation & Configuration: 25%** [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md)
  - Manage role based access control (RBAC)
  - Prepare underlying infrastructure for installing a Kubernetes cluster
  - Create and manage Kubernetes clusters using kubeadm
  - Manage the lifecycle of Kubernetes clusters
  - Implement and configure a highly-available control plane
  - Use Helm and Kustomize [computingforgeeks](https://computingforgeeks.com/best-kubernetes-certification-books/) to install cluster components
  - Understand extension interfaces (CNI, CSI, CRI, etc.)
  - Understand CRDs, install and configure operators [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- **Services & Networking: 20%** [github](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md)
  - Understand connectivity between Pods
  - Define and enforce Network Policies
  - Use ClusterIP, NodePort, LoadBalancer service types and endpoints
  - Use the Gateway API to manage Ingress traffic
  - Know how to use Ingress controllers and Ingress resources
  - Understand and use CoreDNS [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

### What changed (Feb 18, 2025, the most recent competency change)
- The domains and weights did not change. [devtoolhub](https://devtoolhub.com/cka-vs-ckad-vs-cks/)
- **Added:**
  - Helm and Kustomize
  - Gateway API
  - CRDs and operators [computingforgeeks](https://computingforgeeks.com/best-kubernetes-certification-books/)
  - extension interfaces (CNI/CSI/CRI) [computingforgeeks](https://computingforgeeks.com/best-kubernetes-certification-books/)
  - HA control plane [computingforgeeks](https://computingforgeeks.com/best-kubernetes-certification-books/)
  - workload autoscaling
  - Pod admission
- Dropped from the explicit list: "etcd backup/restore". Tasks on it still appear under cluster lifecycle; treat it as fair game (community reports agree).
- Since then, only the Kubernetes version has been bumped (to v1.37 as of Oct 2026).
- Unofficial reports mention native sidecars and ephemeral containers appearing in tasks. [github](https://github.com/amirakupov/ps-cka) These are not separately listed competencies.

### Talos homelab caveat: topics that need kubeadm or node-level access
Practise these on a kubeadm VM lab, not Talos:
- `kubeadm init/join`, token create, and certificate commands (`kubeadm certs check-expiration/renew`)
- **cluster upgrade:** `kubeadm upgrade plan/apply/node`, apt-mark/unhold kubeadm/kubelet/kubectl, `drain`/`uncordon`
- **etcd:** `etcdctl snapshot save/restore` with certificate flags, then repointing the etcd static-pod `hostPath`
- static pods in `/etc/kubernetes/manifests`, and editing kube-apiserver/scheduler/controller-manager manifests
- `systemctl status/restart kubelet`, `journalctl -u kubelet`, `/var/lib/kubelet/config.yaml`, kubelet certificates
- `crictl ps/logs/inspect`, containerd configuration, and CNI files in `/etc/cni/net.d`
- preparing infrastructure: swap off, kernel modules `br_netfilter`/`overlay`, sysctls, installing a container runtime
- HA control plane with stacked etcd and `--control-plane-endpoint`

**Fine on Talos:** RBAC, Helm/Kustomize, Gateway API (Cilium supports it), NetworkPolicies, CoreDNS, PV/PVC, HPA, scheduling, CRDs/operators.

### Study materials
- **Official and free:**
  - kubernetes.io docs, especially the Tasks section, "Upgrading kubeadm clusters" and "Operating etcd". This is also what you get during the exam.
  - gateway-api.sigs.k8s.io guides (HTTPRoute, traffic splitting, TLS).
  - helm.sh/docs.
  - CNCF curriculum PDF (github.com/cncf/curriculum).
  - LF "Important Instructions: CKA and CKAD" and FAQ.
  - Free LF *Introduction to Kubernetes (LFS158)*.
  - **Killercoda free CKA scenarios** (killercoda.com/cka). Kim Wüstkamp, who built killer.sh, has moved his own scenarios into a paid "CKA Scenario Course". The community scenarios are still free. [killercoda](https://killercoda.com/cka) [killercoda](https://killercoda.com/killer-shell-cka)
- **Paid:**
  - **Mumshad Mannambeth's KodeKloud/Udemy CKA course**, updated for the 2025 curriculum, with labs and mock exams.
  - **LF LFS258 Kubernetes Fundamentals** (+$200 bundle).
  - **killer.sh**: 2 sessions included with the exam. [killercoda](https://killercoda.com/cka) It is harder than the real exam, so use it as the final gate. [no-slop](https://no-slop.blog/blog/how-to-ace-your-linux-foundation-cncf-exams)
  - Benjamin Muschko, *CKA Study Guide, 2nd ed.* (O'Reilly), rewritten for the 2025 syllabus and targeting K8s 1.33 per its companion repo. [computingforgeeks](https://computingforgeeks.com/best-kubernetes-certification-books/)
  - Techiescamp/devopscube CKA guide (unofficial, regularly updated). [github +2](https://github.com/techiescamp/cka-certification-guide/blob/main/SYLLABUS.md)

### Hands-on labs per competency
Build the lab first: three VMs (1 control plane + 2 workers) with Vagrant, Multipass or Proxmox, created with kubeadm one minor version behind current so you can practise the upgrade.
1. **Infrastructure/kubeadm:** script node prep (modules, sysctls, containerd with `SystemdCgroup=true`), then run `kubeadm init` with a pod CIDR and install Cilium or Calico. Rebuild it from scratch three times until you can do it without notes.
2. **Lifecycle:** upgrade the control plane, then each worker, by one minor version. Renew certificates.
3. **etcd:** create a namespace, take a snapshot, delete the namespace, restore to a new data directory, and fix the manifest.
4. **HA:** add a second control-plane node behind HAProxy/kube-vip using `--upload-certs`.
5. **RBAC:** create a user certificate via CSR → Role/ClusterRole → binding → kubeconfig context → `auth can-i --as`.
6. **Helm/Kustomize:** `helm repo add`/install/upgrade/rollback with `--set` and `-f`; `helm template`; `kubectl apply -k` with base and overlays, patches and namePrefix.
7. **CRDs/operators:** install cert-manager or an operator through its CRDs. Practise `kubectl get crd` and `kubectl explain` on custom resources.
8. **Gateway API:** install the CRDs and a controller (Cilium/Envoy Gateway/NGINX Gateway Fabric). Create a GatewayClass, a Gateway and an HTTPRoute with path matching plus weighted backends. Then migrate an existing Ingress to it.
9. **Networking:** default-deny NetworkPolicy plus namespace/pod-selector allows. Debug DNS with `nslookup` from a busybox Pod. Edit the CoreDNS Corefile.
10. **Workloads:** rolling update and rollback; HPA (needs metrics-server); requests and limits with a LimitRange/ResourceQuota; nodeAffinity; taints; PriorityClass.
11. **Storage:** StorageClass (local-path), PV/PVC with access modes, Retain vs Delete reclaim, volume expansion.
12. **Troubleshooting drills (30%):** break things on purpose and fix them against a timer:
    - wrong kubelet config path;
    - stopped kubelet;
    - typo in a kube-apiserver static-pod manifest;
    - broken CNI;
    - wrong Service selector;
    - `kubectl top` without metrics-server.

---

## 5. Certified Kubernetes Security Specialist (CKS)

### Version and exam format
- **Kubernetes v1.35** (LF FAQ: "The CKS exam environment is currently running Kubernetes v1.35"). [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) It lags CKA by two minor versions.
- The CNCF curriculum PDF is **CKS_Curriculum v1.34**, committed Oct 30, 2025, so the PDF trails the exam version. [github](https://github.com/huats/curriculum) [github](https://github.com/cncf/curriculum/commits)
- **Format:** performance-based, **2 hours**, 15–20 tasks (unofficial count). [adamtheautomator](https://adamtheautomator.com/cks-certification-study-guide/)
- **Pass mark:** **67%**. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
- **Price:** **$445**; $625 with THRIVE-ONE; $645 with LFS260. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
- **Included:** two attempts, 12-month eligibility, **two killer.sh sessions**. [killercoda](https://killercoda.com/cks) Valid **2 years**. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
- **Prerequisite:** LF says candidates "must have taken and passed the CKA exam prior to attempting the CKS exam". [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) An LF blog clarifies that the CKA "can be a status of Achieved, Renewed or Expired". So, **contrary to the common claim, an active CKA is no longer required.** [linuxfoundation](https://training.linuxfoundation.org/blog/now-updated-cks-exam/) Some older third-party guides still say "active". [examcert](https://www.examcert.app/blog/cks-study-guide-2026/)
- **New since June 18, 2026:** under the CARE program, earning or recertifying CKS on or after that date automatically extends your CKA's expiry to match. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)
- **Allowed resources:**
  - kubernetes.io/docs and /blog [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **falco.org/docs** [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **Bom** docs (kubernetes-sigs.github.io/bom/cli-reference) [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **etcd.io/docs** [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **NGINX Ingress Controller** docs [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **docs.cilium.io** [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - **istio.io/latest/docs** [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
  - the Quick Reference links on each task [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)
- Trivy and AppArmor docs are **not** on the official list, even though some blogs claim they are. [devopscube](https://devopscube.com/cks-exam-guide-tips/)

### Domains and every competency (official, Oct 15, 2024 revision + April 8, 2025 Istio wording; current LF page)
- **Cluster Setup: 15%**
  - Use Network security policies to restrict cluster level access
  - Use CIS benchmark to review the security configuration of Kubernetes components (etcd, kubelet, kubedns, kubeapi)
  - Properly set up Ingress with TLS
  - Protect node metadata and endpoints
  - Verify platform binaries before deploying [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)
- **Cluster Hardening: 15%**
  - Use Role Based Access Controls to minimize exposure
  - Exercise caution in using service accounts (e.g. disable defaults, minimize permissions on newly created ones)
  - Restrict access to Kubernetes API
  - Upgrade Kubernetes to avoid vulnerabilities [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)
- **System Hardening: 10%**
  - Minimize host OS footprint (reduce attack surface)
  - Using least-privilege identity and access management
  - Minimize external access to the network
  - Appropriately use kernel hardening tools such as AppArmor, seccomp [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)
- **Minimize Microservice Vulnerabilities: 20%**
  - Use appropriate pod security standards
  - Manage Kubernetes secrets
  - Understand and implement isolation techniques (multi-tenancy, sandboxed containers, etc.)
  - Implement Pod-to-Pod encryption (Cilium, Istio) [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
- **Supply Chain Security: 20%**
  - Minimize base image footprint
  - Understand your supply chain (e.g. SBOM, CI/CD, artifact repositories)
  - Secure your supply chain (permitted registries, sign and validate artifacts, etc.)
  - Perform static analysis of user workloads and container images (e.g. Kubesec, KubeLinter) [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)
- **Monitoring, Logging and Runtime Security: 20%**
  - Perform behavioral analytics to detect malicious activities
  - Detect threats within physical infrastructure, apps, networks, data, users and workloads
  - Investigate and identify phases of attack and bad actors within the environment
  - Ensure immutability of containers at runtime
  - Use Kubernetes audit logs to monitor access [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)

**Weight source conflict:** the cncf.io CKS page still shows the pre-2024 weights (Cluster Setup 10%, System Hardening 15%). [cncf](https://www.cncf.io/training/certification/cks/) The LF exam page, the LF program-changes page and the v1.32+ curriculum PDFs all show **Cluster Setup 15% / System Hardening 10%**. [linuxfoundation +2](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist-cks-jp/) Use the LF numbers.

### What changed
- **Oct 15, 2024:**
  - Weights moved between Cluster Setup and System Hardening. [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)
  - PSP/OPA wording replaced by "pod security standards". [compendium](https://www.compendium.pl/training-pdf/4015) [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/)
  - Added SBOM/CI/CD/artifact repositories, signing, KubeLinter, Cilium pod-to-pod encryption, and "Upgrade Kubernetes". [linuxfoundation](https://training.linuxfoundation.org/cks-program-changes/) [dev](https://dev.to/ptuladhar3/cilium-everything-you-need-to-know-for-cks-31pa)
- **Apr 8, 2025:** the encryption competency became "(Cilium, Istio)". [kodekloud](https://kodekloud.com/community/t/cks-course-inquiry-pod-to-pod-encryption-using-istio/476291)
  - KodeKloud staff said publicly that it was "unclear" what kind of tasks this implies. [kodekloud](https://kodekloud.com/community/t/cks-course-inquiry-pod-to-pod-encryption-using-istio/476291)
  - Community guides say the Istio mesh is pre-installed on the exam and you only need to enable or verify STRICT mTLS (PeerAuthentication). Treat this as unofficial. [stephane-robert](https://blog.stephane-robert.info/docs/conteneurs/orchestrateurs/kubernetes/securiser/mtls-pod-to-pod/)
- No CKS competency changes are announced for 2026. Only the K8s version moves.

### Talos homelab caveat: node-level CKS topics
Practise these on kubeadm VMs:
- **kube-bench**, and fixing what it reports in kube-apiserver/kubelet/etcd manifests and configs
- **audit logging** (`--audit-policy-file`, `--audit-log-path`, volume mounts in the apiserver static pod)
- **AppArmor** (`apparmor_parser`, `aa-status`, Pod `securityContext.appArmorProfile`)
- **seccomp** profiles in `/var/lib/kubelet/seccomp`
- **Falco** rules and output files on the node (`/etc/falco/falco_rules.local.yaml`, journal)
- ImagePolicyWebhook admission configuration on the apiserver
- verifying binaries with `sha512sum`
- disabling services and removing packages, and closing open ports (`ss`/`netstat`)
- kubelet `--anonymous-auth`/authorization-mode
- encryption at rest (EncryptionConfiguration + apiserver flag)
- RuntimeClass with gVisor/Kata

Talos enforces much of this by default, which is good for production but means you can't practise it there. Your Pod Security Admission, Cilium, Istio, Vault and CIS experience maps well to the PSS, encryption, secrets and NetworkPolicy competencies.

### Study materials
- **Official and free:**
  - kubernetes.io security docs: Pod Security Standards/Admission, RBAC good practices, Auditing, Encrypting Secret Data at Rest, Restrict a Container's Syscalls with seccomp, AppArmor, RuntimeClass, ImagePolicyWebhook.
  - Falco docs; Cilium transparent encryption (WireGuard/IPsec) docs; Istio PeerAuthentication/mTLS docs.
  - bom docs (SBOM), Trivy docs, Kubesec, KubeLinter.
  - CIS Kubernetes Benchmark; kube-bench repo.
  - **Killercoda free CKS scenarios** (killercoda.com/cks). [killercoda](https://killercoda.com/cks)
  - Kubernetes Goat (vulnerable-by-design cluster). [github](https://github.com/robbiejvmw/certified-kubernetes-security-specialist)
- **Paid:**
  - **Kim Wüstkamp's Killer Shell CKS course** (Udemy, with Killercoda challenges). [medium](https://wuestkamp.medium.com/k8s-cks-course-with-browser-challenges-a3fbba781959)
  - **KodeKloud CKS**: Mumshad's course, with a Cilium encryption lab. [kodekloud](https://kodekloud.com/community/t/cks-cours-lab-on-istio-installation-use-with-no-lesson-about-istio/467974) It is weaker on Istio; pair it with KodeKloud's Istio/ICA material. [kodekloud](https://kodekloud.com/community/t/cks-course-inquiry-pod-to-pod-encryption-using-istio/476291)
  - **LF LFS260 Kubernetes Security Essentials** ($645 bundle). [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
  - killer.sh, the 2 included sessions. [killercoda](https://killercoda.com/cks)
  - Muschko's *CKS Study Guide* (O'Reilly). Check that the edition matches the 2024 curriculum.

### Hands-on labs per competency
Use the same kubeadm VM lab as for CKA.
1. **CIS:** run kube-bench (as a Job and on the node). Fix three FAILs: kubelet `anonymous-auth=false`, `authorization-mode=Webhook`, apiserver `--profiling=false`.
2. **Ingress TLS:** create a TLS Secret with openssl and add an Ingress `tls:` block. Verify with `curl -k -v`.
3. **Node metadata:** use a NetworkPolicy egress deny to block 169.254.169.254.
4. **Binaries:** download kubelet/kubectl and compare SHA512 hashes against the release checksums.
5. **RBAC/ServiceAccounts:** find an overly permissive ClusterRoleBinding. Set `automountServiceAccountToken: false`. Create a least-privilege SA with a bound projected token.
6. **API access:** turn off anonymous auth, check `--authorization-mode=Node,RBAC`, change the Service type away from NodePort, and test with `curl https://<api>:6443`.
7. **Upgrade:** do a kubeadm patch upgrade, the same as the CKA lab.
8. **System hardening:**
   - write and load an AppArmor profile, then attach it to a Pod via `securityContext`;
   - apply a custom seccomp `Localhost` profile and `RuntimeDefault`;
   - remove an unused package and service;
   - find listening ports.
9. **PSS:** label namespaces `pod-security.kubernetes.io/enforce=restricted`, then fix a failing Pod (runAsNonRoot, drop ALL capabilities, no privilege escalation, seccomp).
10. **Secrets:**
    - enable EncryptionConfiguration (aescbc/secretbox);
    - verify with `etcdctl get /registry/secrets/... | hexdump`;
    - re-encrypt existing Secrets with `kubectl get secrets -A -o json | kubectl replace -f -`.
11. **Isolation:** install gVisor (runsc), create a RuntimeClass, and run a Pod with `runtimeClassName`.
12. **Pod-to-pod encryption:**
    - Cilium: `cilium install --encryption wireguard`, then verify with `cilium-dbg status | grep Encryption`. [sailor](https://sailor.sh/blog/cks-pod-to-pod-encryption-cilium-wireguard-ipsec-transparent-encryption/) [dev](https://dev.to/ptuladhar3/cilium-everything-you-need-to-know-for-cks-31pa)
    - Istio: label a namespace for sidecar injection, set PeerAuthentication `STRICT`, and confirm that a plaintext client from a non-mesh namespace fails. [rx-m](https://rx-m.com/lesson/cks-implement-pod-to-pod-encryption-by-use-of-mtls/)
13. **Supply chain:**
    - multi-stage/distroless Dockerfile rewrite;
    - `trivy image` and filtering by HIGH/CRITICAL;
    - `bom generate` an SPDX SBOM;
    - `kubesec scan` / `kube-linter lint`;
    - restrict registries with ImagePolicyWebhook or Kyverno/Gatekeeper;
    - sign and verify with cosign.
14. **Runtime:**
    - Falco: write a custom rule (shell spawned in a container, or a write under /etc), change the output format, and find the offending Pod from the logs;
    - make a container immutable (`readOnlyRootFilesystem: true` plus an emptyDir for /tmp);
    - write an audit policy that logs Secret access at Metadata/RequestResponse level, wire it into the apiserver manifest, and query the log with `jq`.

---

## Recommendations (sequencing and ADHD-friendly method)
1. **Suggested order:** CGOA → KCNA → Terraform 004 → CKA → CKS.
   - CGOA and KCNA are fast wins with a lot of overlap.
   - Terraform 004 is cheap but has no free retake, so do one full practice set before booking.
   - CKS needs the CKA pass first. Taking CKS later also extends your CKA validity (CARE rule since June 18, 2026).
2. **Build one disposable kubeadm lab and keep it for both CKA and CKS.** Use Vagrant or Multipass with a reset script. Pin it one minor version behind the exam so upgrade practice works: v1.36 → v1.37 for CKA, v1.34 → v1.35 for CKS. Keep Talos for GitOps, Gateway API and mesh work.
3. **Work in short loops.** Turn each competency bullet above into a 15–25-minute timed task card. Answer it from the allowed docs only, then log the exact doc URL that solved it. That URL list becomes your bookmark map for exam day. For multiple-choice exams, finish each session with 10 practice questions on the domain you just studied.
4. **Use killer.sh last.** Open the first session about 10 days before the exam and the second 2–3 days before. Each session gives 36 hours; redo every question you missed.
5. **Re-check the version and curriculum page in the week you book.** The CKA and CKS versions shift within 4–8 weeks of each Kubernetes release. [linuxfoundation](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks)

## Caveats
- **Unofficial figures:**
  - Terraform 004's question count (~57–60) and passing score are unofficial; HashiCorp publishes neither, and it publishes no domain weights.
  - The CKS task count is unofficial.
  - The claim that Istio is pre-installed on the CKS exam is community-reported only.
- **Source conflicts I resolved:**
  - CGOA Tooling 4% in one LF press release vs 14% everywhere else: used 14%.
  - CKS weights on cncf.io (older) vs the LF exam page: used the LF weights.
  - The CKS prerequisite: LF now accepts an expired CKA; some guides still say "active".
- **Lagging curriculum PDFs:** the CNCF PDFs (CKA v1.35, CKS v1.34) trail the live exam versions (v1.37 and v1.35). Only the version number differs; the competencies are the same. I could not fetch the PDFs directly, so the competency lists come from the matching LF exam and program-changes pages.
- **Prices:** list prices as of Oct 2026. LF runs frequent 30–40% sales, including one during Cybersecurity Awareness Month at the time of writing. [linuxfoundation](https://training.linuxfoundation.org/certification/certified-gitops-associate-cgoa/) [linuxfoundation](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

> **How to read:** Technical keywords English mein rakhe hain. Explanation simple Hinglish mein hai, taaki concept samajh aaye aur interview mein English terminology ke saath explain bhi kar sako.

# AZURE PIPELINES
**Detailed Study Notes | Indian Hinglish Explanation**

Beginner to Intermediate • YAML • Agents • CI/CD • Terraform Infra Pipeline • DevSecOps

Prepared from the uploaded DevOps Insiders repository notes and code samples.

---

# Contents
- 1. Azure Pipelines ka basic concept
- 2. CI, Continuous Delivery aur Continuous Deployment
- 3. Pipeline hierarchy: stages, jobs, steps, tasks
- 4. Agents aur agent pools
- 5. Triggers, branches aur PR workflow
- 6. YAML pipeline ka structure
- 7. Variables, parameters aur service connections
- 8. Job dependencies, conditions aur approvals
- 9. Artifacts: build once, deploy many times
- 10. Terraform Infrastructure Pipeline
- 11. DevSecOps scanning tools
- 12. Application pipeline examples: Node, Java, Python, Docker/ACR
- 13. Environments vs Deployment Groups
- 14. Troubleshooting checklist
- 15. Interview revision and glossary
- 16. Repository coverage

> **Core formula:** Pipeline → Stages → Jobs → Steps/Tasks. Agent woh machine hai jahan job execute hota hai.

# 1. Azure Pipelines ka basic concept
Azure Pipelines, Azure DevOps ka automation engine hai. Iska kaam code ya infrastructure changes ko automatically validate, build, test aur deploy karna hai. Developer baar-baar manually commands chalaye, uske badle pipeline defined steps execute karti hai.

Simple example: developer ne Git repository mein Terraform code push kiya. Pipeline start hui, agent ne repository checkout ki, Terraform install kiya, lint/security scan chalaya, terraform init aur plan execute kiya. Main branch par approval milne ke baad apply se Azure resources create/update hue.

## Azure DevOps ke important building blocks
| Component | Kaam | Easy Hinglish meaning |
| --- | --- | --- |
| Organization | Top-level Azure DevOps boundary | Company ka main office |
| Project | Repos, Boards, Pipelines ko group karta hai | Ek project/team ka department |
| Repository | Source code aur YAML store karta hai | Code ki almari |
| Pipeline | Automation workflow | Kaam karne ki poori recipe |
| Agent | Job execute karne wali machine | Ramu jo actual kaam karta hai |
| Agent Pool | Agents ka group | Ramuon ka group / duty roster |
| Service Connection | External service/Azure se secure connection | Authorized entry pass |
| Artifact | Build ka packaged output | Ready-made parcel jo deploy hoga |
| Environment | Dev/QA/Prod deployment target | Kis jagah release karna hai |

## Classic Pipeline vs YAML Pipeline
| Classic Pipeline | YAML Pipeline |
| --- | --- |
| GUI se configure hoti hai | YAML file se configure hoti hai |
| Tasks UI mein add/reorder karte hain | Tasks code mein define hote hain |
| Configuration ka kuch hissa UI mein reh sakta hai | Definition repository mein version-controlled rehti hai |
| Quick visual setup ke liye useful | Repeatability, review, GitOps aur code review ke liye better |

> **Yaad rakh:** Classic mein mouse se pipeline banate ho. YAML mein pipeline ka code likhte ho. Repo ki notes YAML / Pipeline as Code ko preferred approach batati hain.

# 2. CI, Continuous Delivery aur Continuous Deployment
## Continuous Integration (CI)
CI ka matlab: har code change ko frequently integrate karo aur automated checks chalao. Commit ya Pull Request par build, lint, unit tests aur code/security analysis run hote hain. Bug jaldi pakad mein aata hai.

- Code checkout
- Dependencies install
- Linting / formatting checks
- Static code analysis and dependency scan
- Unit tests and coverage
- Build/package
- Artifact publish

## Continuous Delivery
CI successful hone ke baad application Dev/QA/Staging tak automatically pahunch sakti hai. Production deployment se pehle release manager ya authorized approver ki approval required ho sakti hai. Matlab release ready hai, lekin production mein bhejne ka final button insaan daba sakta hai.

## Continuous Deployment
Saare automated tests, quality gates aur policies pass hote hi production deployment bhi automatically ho jata hai. Is model mein normal release ke liye manual approval nahi hoti.

| Stage | Typical work |
| --- | --- |
| CI | Checkout → lint/security → build/test → artifact |
| Continuous Delivery | Artifact → Dev/QA → tests → production approval |
| Continuous Deployment | All gates pass → production automatically |

> **Difference in one line:** Delivery mein production release ke liye approval gate ho sakta hai; Deployment mein passing pipeline khud production deploy kar deti hai.

# 3. Pipeline hierarchy: stages, jobs, steps, tasks
```text
Pipeline
  └── Stage (Build / Test / Deploy)
        └── Job (TerraformPlan / UnitTests / DeployApp)
              └── Steps (commands or tasks)
                    ├── Task: Terraform init
                    ├── Script: terraform validate
                    └── Task: publish artifact
```

| Term | Definition | Example |
| --- | --- | --- |
| Pipeline | Complete automated workflow | TodoApp-CI-CD |
| Stage | Major phase of workflow | Build, Scanning, Deploy |
| Job | Steps ka collection; runs on an agent or server | TerraformInitPlan |
| Step | Job ke andar ek action | Run terraform init |
| Task | Reusable Azure DevOps task | PowerShell@2, Docker@2, TerraformTask@5 |
| Script | Inline shell/PowerShell command | terraform fmt -check |

## Execution rules
- Ek job ke steps normally sequence mein chalte hain: Step 1 complete, phir Step 2.
- Jobs without dependency can run in parallel, subject to available agent/parallel-job capacity.
- dependsOn lagaya toh dependent job pehle wale job ka wait karega.
- Stage ke andar multiple jobs ho sakte hain; pipeline mein multiple stages ho sakte hain.
- Job apna agent select karta hai. Pool job level par override bhi ho sakta hai.

```yaml
jobs:
- job: Lint
  steps:
  - script: echo "Linting code"

- job: Build
  dependsOn: Lint
  steps:
  - script: echo "Build after Lint"
```

Is example mein Build job, Lint job ke complete hone ke baad chalega. Agar `dependsOn` hata doge, dono independent jobs parallel chal sakte hain.

# 4. Agents aur Agent Pools
Pipeline YAML khud machine par code execute nahi karti. Job ko execute karne ke liye agent chahiye. Agent repository checkout karta hai, required tools available karta hai aur job ke commands run karta hai.

## Agent types
| Type | Kaun manage karta hai? | Use case |
| --- | --- | --- |
| Microsoft-hosted | Microsoft | Quick start; managed VM image; common tools preinstalled |
| Self-hosted | Aap / organization | Apna laptop, on-prem VM, Azure VM, custom software, private network access |

## Agent Pool
Pool agents ka group hota hai. Pipeline-level pool default set kar sakte ho. Kisi specific job mein doosra pool doge toh woh job us pool par chalega. Repo examples mein `Default` aur custom pool names jaise `agents-ka-jhund` use hue hain.

```yaml
 # Microsoft-hosted Linux agent
pool:
  vmImage: ubuntu-latest

# Self-hosted pool (example)
pool:
  name: MyMacAgentPool
```

## MacBook par self-hosted agent
Tumhara local Mac agent hai toh agent machine hi tumhara Mac hai. YAML mein us pool ka exact name select karo. Job usi machine par run hoga, isliye Terraform, Azure CLI, Git, Python/Node aur scan tools Mac par installed hone chahiye.

```yaml
steps:
- bash: |
    echo "Agent OS:"
    uname -a
    echo "Terraform:"
    terraform version
    echo "Azure CLI:"
    az version
  displayName: Check tools on my Mac agent
```

> **Mac vs Windows:** Repo mein Windows agent setup ka command `config.cmd` diya hai. macOS/Linux ke liye shell-based agent configuration use hoti hai, `.cmd` file nahi. Mac job mein `bash:` ya compatible `script:` step practical choice hai.

Agent online hona zaroori hai. Agar self-hosted agent offline hai, pipeline job queue mein wait karega ya run nahi hoga. Local agent process/service ko active rakho. Different jobs different agents par ja sakte hain; isliye ek job ke local folder ko doosre job mein automatically available maan kar mat chalo. Files share karni hain toh pipeline artifact use karo.

# 5. Triggers, branches aur PR workflow
Trigger define karta hai ki pipeline kab start ho. Repo ke examples branch push aur path filters dikhate hain.

## Common trigger examples
```yaml
# Run on one branch
trigger:
- develop

# Run on multiple branches / branch patterns
trigger:
- main
- develop
- feature/*
- release/*

# Disable CI push trigger
trigger: none
```

```yaml
trigger:
  branches:
    include:
    - develop
  paths:
    include:
    - src/**
    - package.json
    exclude:
    - README.md
```

Branch trigger ka matlab branch par push aane par pipeline auto-run hogi. Path filter unnecessary runs kam karta hai, jaise sirf docs badle toh app build run na karna.

## PR validation vs normal push trigger
Repo ka practical workflow feature branch se PR create karna, reviewers add karna aur PR ke saath CI checks attach karna hai. Azure Repos mein branch policy ke through Build Validation require ki ja sakti hai. PR tabhi merge hona chahiye jab required checks pass hon. PR validation ko normal push trigger samajh kar mix mat karo; repo ke examples mein branch policies + CI status checks ka pattern use hua hai.

## GitFlow branch mapping
| Branch | Typical pipeline behaviour | Environment |
| --- | --- | --- |
| feature/* | PR validation: lint, tests, SonarQube, Terraform plan | No production deployment |
| develop | CI and automatic deployment | Dev |
| release/* | QA, integration, E2E and load tests | QA / Staging |
| main | Protected branch; production pipeline with manual approval | Production |
| hotfix/* | Urgent fix, validate and controlled release | Production hotfix |

- Require peer reviews on main/develop.
- Require passing CI/build validation status checks.
- Link work items where organization process requires it.
- Avoid direct push/force push to protected branches.

# 6. YAML pipeline ka structure
YAML indentation-sensitive hoti hai. Parent-child relation spaces se banta hai. Tabs avoid karo. `displayName` sirf human-friendly label hai; `job`/`stage` actual identifier hai.

```yaml
trigger:
- develop

pool:
  vmImage: ubuntu-latest

variables:
  appName: todo-ui

stages:
- stage: Build
  displayName: Build application
  jobs:
  - job: CompileAndTest
    displayName: Compile and test
    steps:
    - script: echo "Install dependencies"
      displayName: Install dependencies
    - script: echo "Run tests"
      displayName: Unit tests

- stage: Deploy
  displayName: Deploy application
  dependsOn: Build
  jobs:
  - job: DeployDev
    steps:
    - script: echo "Deploy to Dev"
```

## YAML keywords quick meaning
| Keyword | Purpose |
| --- | --- |
| trigger | Push/branch trigger configuration |
| pool | Agent pool or hosted image |
| stages | Major pipeline phases |
| jobs | Execution units |
| steps | Commands/tasks inside a job |
| task | Azure DevOps task reference with version, e.g. PowerShell@2 |
| script / bash / pwsh | Inline command execution |
| displayName | Readable name in run logs |
| variables | Reusable values |
| parameters | User-selected/configuration inputs |
| dependsOn | Execution dependency |
| condition | Condition for running a stage/job/step |

> **YAML ka golden rule:** Pehle structure likho: trigger → pool → variables → stages → jobs → steps. Phir actual tasks fill karo.

# 7. Variables, Parameters aur Service Connections
## Variables
Variables repeated values ko ek jagah rakhne ke liye hain. Example: working directory, image name, environment name. Azure Pipelines mein macro variable syntax `$(variableName)` hoti hai.

```yaml
variables:
  workDir: $(System.DefaultWorkingDirectory)/infra
  imageName: todo-ui

steps:
- script: echo "Working directory is $(workDir)"
```

## Parameters
Parameters pipeline start/compile time par input dete hain. Repo mein `environment` parameter dev/prod choose karta hai aur `${{ parameters.environment }}` se path construct hota hai.

```yaml
parameters:
- name: environment
  displayName: Select environment
  type: string
  values:
  - dev
  - prod

variables:
  workDir: $(System.DefaultWorkingDirectory)/environments/${{ parameters.environment }}
```

| Syntax | Typical use |
| --- | --- |
| $(name) | Runtime macro variable substitution |
| ${{ parameters.name }} | Compile-time parameter/template expression |

## Useful predefined variables from the repo examples
| Variable | Meaning |
| --- | --- |
| $(System.DefaultWorkingDirectory) | Checked-out source working directory |
| $(Build.SourcesDirectory) | Source checkout directory |
| $(Agent.ToolsDirectory) | Agent tool cache directory |
| $(Build.SourceBranch) | Full source branch ref, e.g. refs/heads/main |
| $(Build.BuildId) | Unique build/run ID; useful for artifact/image versioning |

## Variable Groups and Secrets
Repo examples use a variable group for SonarQube credentials. Variable groups centralize shared values. Secrets should be marked secret and accessed securely, not printed in logs.

## Service Connection
Service Connection Azure DevOps aur Azure ke beech secure trust/authorization bridge hai. Terraform task ko subscription aur backend access ke liye service connection ka naam diya jata hai. Correct RBAC scope zaroori hai: Subscription, Resource Group ya specific resource.

- Legacy pattern: Service Principal with Client ID + Client Secret + Tenant ID + Subscription ID.
- Preferred direction highlighted in repo: Workload Identity Federation, jisme long-lived client secret maintain karne ki zaroorat nahi hoti.
- Alternative secret handling: Azure Key Vault or secret variables/variable groups.
- Do not hard-code client secrets, passwords, subscription credentials or private keys inside YAML/Terraform files.

> **Security alert:** Uploaded repository ke kuch teaching snippets mein credential-shaped values plain text mein dikhte hain. Is guide mein unhe repeat nahi kiya gaya. Agar woh real credentials the, unhe exposed maan kar rotate/revoke karo, aur Git history/logs bhi review karo.

# 8. Job dependencies, conditions aur approvals
## dependsOn
Job ya stage ko kisi doosre job/stage ke complete hone ke baad chalana ho toh `dependsOn` use hota hai. Independent jobs parallel chal sakte hain.

```yaml
jobs:
- job: TerraformPlan
  steps:
  - script: echo "Plan"

- job: SecurityScan
  steps:
  - script: echo "Scan"

- job: TerraformApply
  dependsOn:
  - TerraformPlan
  - SecurityScan
  steps:
  - script: echo "Apply after checks"
```

## condition
Condition batati hai ki stage/job/step kis situation mein execute hona chahiye. Repo example Deploy stage ko sirf main branch par run karta hai.

```yaml
condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')
```

Practical pattern: branch condition ke saath `succeeded()` bhi lagao, taaki previous required stage fail hui ho toh deploy na ho.

```yaml
condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
```

## Optional scan parameter
```yaml
parameters:
- name: ScanningRequired
  type: string
  values:
  - 'true'
  - 'false'

# Inside a job
condition: eq(${{ parameters.ScanningRequired }}, 'true')
```

Repo example optional tfsec job ke liye parameter use karta hai. Real projects mein security scans ko production policy ke hisaab se mandatory rakho; optional switch sirf justified cases mein do.

## ManualValidation
Terraform plan dekhne ke baad authorized person se approval lena ho toh ManualValidation task use hota hai. Repo sample mein approval job `pool: server` par run hoti hai, kyunki yeh agentless/server job hai. TerraformApply job approval ke baad dependent job ke roop mein run hota hai.

```yaml
jobs:
- job: ManualApproval
  pool: server
  steps:
  - task: ManualValidation@1
    inputs:
      notifyUsers: platform-team@example.com
      instructions: Review the Terraform plan before approval.

- job: TerraformApply
  dependsOn: ManualApproval
  pool:
    name: MyMacAgentPool
  steps:
  - script: echo "Run apply after approval"
```

> **Production rule:** Terraform plan output ko review karo. Apply ko main/protected branch aur approval ke baad hi allow karo. Approval task khud Azure resources create nahi karta; apply job actual deployment karta hai.

# 9. Artifacts: Build once, deploy many times
Artifact build job ka output hota hai, jaise React `build/` folder, Java JAR/WAR, package, ya deployment bundle. Build pipeline artifact publish karti hai; deployment stage usi artifact ko download karke target environment mein deploy karti hai.

```yaml
steps:
- task: PublishPipelineArtifact@1
  displayName: Publish build output
  inputs:
    targetPath: $(System.DefaultWorkingDirectory)/build/
    artifact: todo-ui
    publishLocation: pipeline
```

```yaml
steps:
- task: DownloadPipelineArtifact@2
  displayName: Download build output
  inputs:
    buildType: current
    artifactName: todo-ui
    targetPath: $(System.DefaultWorkingDirectory)/build_artifacts
```

Important principle: application ko har environment ke liye alag-alag rebuild mat karo. Build once, artifact ko Dev → QA → Prod promote karo. Isse tested binary aur deployed binary same rehte hain.

# 10. Terraform Infrastructure Pipeline
Infra Pipeline ka purpose Terraform code ko safely Azure infrastructure mein convert karna hai. Repo ke examples Terraform installer/task, Azure Storage remote backend, tfsec, TFLint, manual validation aur apply dikhate hain.

## Recommended logical sequence
1. Checkout Terraform repository.
1. Terraform version install/verify.
1. `terraform fmt -check` se formatting validate.
1. IaC scan: Checkov / tfsec; lint: TFLint.
1. `terraform init` se provider aur backend initialize.
1. `terraform validate` se configuration validation.
1. `terraform plan` se proposed changes inspect.
1. Plan ko review/artifact ke roop mein retain karo.
1. Protected branch + approval ke baad `terraform apply`.

## Terraform commands yaad rakho
| Command | Kaam | Hinglish mnemonic |
| --- | --- | --- |
| terraform init | Provider/backend initialize; modules/plugins download | Setup kar |
| terraform fmt -check | Formatting verify | Code saaf hai? |
| terraform validate | Configuration syntax/consistency check | Config sahi hai? |
| terraform plan | Proposed changes preview | Kya badlega? |
| terraform apply | Plan execute; actual infra changes | Ab deploy kar |

## Remote backend and state
Repo examples Azure Storage Account + container + state key use karte hain. Backend config mein service connection, storage account, container aur key specify hote hain. Dev aur Prod ke liye separate state key rakhna important hai, taaki environments ka state mix na ho.

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstateexample"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"
  }
}
```

## Repository-style Terraform YAML example
Neeche wala sample repo ke pattern ko simplify karta hai. Task names/versions Azure DevOps organization mein installed Terraform extension par depend karte hain. Service connection, storage account aur working directory apne setup ke hisaab se replace karo.

```yaml
trigger:
- feature/*
- main

pool:
  name: MyMacAgentPool

variables:
  workDir: $(System.DefaultWorkingDirectory)/environments/dev

stages:
- stage: BuildAndPlan
  displayName: Terraform Init and Plan
  jobs:
  - job: TerraformPlan
    steps:
    - task: TerraformInstaller@1
      inputs:
        terraformVersion: 'latest'

    - task: TerraformTask@5
      displayName: Terraform Init
      inputs:
        provider: azurerm
        command: init
        workingDirectory: $(workDir)
        backendServiceArm: 'YOUR-AZURE-SERVICE-CONNECTION'
        backendAzureRmStorageAccountName: 'YOUR-STATE-STORAGE'
        backendAzureRmContainerName: tfstate
        backendAzureRmKey: dev.terraform.tfstate

    - task: TerraformTask@5
      displayName: Terraform Plan
      inputs:
        provider: azurerm
        command: plan
        workingDirectory: $(workDir)
        environmentServiceNameAzureRM: 'YOUR-AZURE-SERVICE-CONNECTION'

- stage: Deploy
  dependsOn: BuildAndPlan
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - job: ManualApproval
    pool: server
    steps:
    - task: ManualValidation@1
      inputs:
        notifyUsers: platform-team@example.com
        instructions: Review the Terraform plan before approving.

  - job: TerraformApply
    dependsOn: ManualApproval
    pool:
      name: MyMacAgentPool
    steps:
    - task: TerraformTask@5
      displayName: Terraform Init
      inputs:
        provider: azurerm
        command: init
        workingDirectory: $(workDir)
        backendServiceArm: 'YOUR-AZURE-SERVICE-CONNECTION'
        backendAzureRmStorageAccountName: 'YOUR-STATE-STORAGE'
        backendAzureRmContainerName: tfstate
        backendAzureRmKey: dev.terraform.tfstate

    - task: TerraformTask@5
      displayName: Terraform Apply
      inputs:
        provider: azurerm
        command: apply
        workingDirectory: $(workDir)
        environmentServiceNameAzureRM: 'YOUR-AZURE-SERVICE-CONNECTION'
```

> **Important production improvement:** Repo ke teaching sample mein approval ke baad apply task run hota hai, lekin plan file ko artifact ke roop mein save/apply nahi kiya gaya. Mature production design mein `terraform plan -out=tfplan` save karo, approval ke baad wahi exact plan artifact download karke `terraform apply tfplan` karo. Isse reviewer jis plan ko approve kare, wahi execute hota hai.

## Feature branch vs main branch behaviour
| Branch | Allowed work |
| --- | --- |
| feature/* | Format, validate, security scan, plan; no production apply |
| main | Plan + approval + apply / deployment |

# 11. DevSecOps scanning tools
Repo mein scanners ko alag categories mein divide kiya gaya hai. Har tool har pipeline mein zaroori nahi. App language, infrastructure type aur risk ke hisaab se select karo.

| Scan type | Kya check karta hai? | Repo tools/examples |
| --- | --- | --- |
| SAST / Static analysis | Source code ke bugs, code smells, insecure patterns | SonarQube, Semgrep, Checkmarx |
| SCA / Dependency scan | Third-party packages ki known vulnerabilities | Retire.js, Snyk, Black Duck |
| Secrets scan | Code/repository mein leaked passwords, tokens, keys | Gitleaks |
| IaC scan | Terraform/cloud configuration misconfiguration | Checkov, tfsec |
| IaC lint | Terraform style/provider configuration issues | TFLint |
| Container scan | Docker image OS/package vulnerabilities | Trivy, Prisma |
| DAST | Running application par dynamic security testing | OWASP ZAP |

## Infra pipeline mein kis order mein?
- Terraform fmt + validate: formatting/configuration errors pakdo.
- TFLint: Terraform-specific linting.
- Checkov / tfsec: IaC security misconfiguration scan.
- Terraform init + plan: cloud provider/backend ke saath proposed changes check.
- Manual approval: plan review.
- Apply: authorized deployment.

## `continueOnError` ka matlab
Repo ke CI lint samples kuch tasks par `continueOnError: true` use karte hain. Iska matlab task fail hone par bhi pipeline aage chal sakti hai. Learning/reporting phase mein useful ho sakta hai, lekin strict quality/security gate mein risky hai.

> **Rule:** Agar security scan pass hona compulsory hai, toh us failure ko silently ignore mat karo. `continueOnError: true` hatao ya explicit warning-only policy document karo.

# 12. Application pipeline examples: Node, Java, Python, Docker/ACR
## Node.js / React UI
- NodeTool task se Node version set karo.
- `npm install` / preferably lockfile-based clean install.
- Biome, Stylelint, yamllint, markdownlint se linting.
- `npm run build` se production bundle.
- `PublishPipelineArtifact@1` se build folder publish.
- Deploy stage mein artifact download karke VM/NGINX ya hosting target par copy.

## Java Maven
- Maven compile: `mvn clean compile`.
- Unit tests: `mvn test`.
- SonarQube analysis and coverage.
- Package: `mvn package` se JAR/WAR.
- Test results publish using `PublishTestResults@2`.
- Artifact publish; deployment VM par systemd service se app manage; health endpoint check.

## Python backend
```yaml
steps:
- task: UsePythonVersion@0
  inputs:
    versionSpec: 3.10

- script: |
    python -m venv venv
    source venv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
  displayName: Install dependencies

- script: |
    source venv/bin/activate
    pytest tests/ --junitxml=test-results.xml
  displayName: Run tests

- script: |
    source venv/bin/activate
    flake8 .
  displayName: Lint Python
```

## Docker image → Azure Container Registry
```yaml
variables:
  acrName: axionacr.azurecr.io
  imageName: axion-ui

pool:
  vmImage: ubuntu-latest

steps:
- task: Docker@2
  displayName: Login to ACR
  inputs:
    command: login
    containerRegistry: 'acr-service-connection'

- task: Docker@2
  displayName: Build and Push
  inputs:
    command: buildAndPush
    repository: $(imageName)
    dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)
      latest
```

> **Image tagging:** `latest` convenient hai, lekin production tracking ke liye immutable tag jaise `$(Build.BuildId)` ya Git commit SHA zaroor rakho. Sirf `latest` par depend mat karo.

# 13. Environments vs Deployment Groups
| Deployment Groups | Environments |
| --- | --- |
| Classic Release pipeline model | Modern YAML pipeline deployment model |
| VMs par deployment agent register hota hai | Dev/QA/Prod targets ko environment mein register kar sakte ho |
| Classic UI ke saath coupled | YAML/Git ke saath version-controlled workflow |
| Older/classic pattern | Repo notes modern YAML environments ko prefer karti hain |

Environment ek logical target hai, jaise Dev, Stage, Prod. Ismein VM, Kubernetes cluster ya deployment target register ho sakta hai. Approvals, checks, locks aur deployment traceability jaise controls support hote hain.

Repo ka security point: public internet par VM ke SSH port 22 ya RDP 3389 ko unnecessarily expose mat karo. Target VM par agent-based outbound polling ka pattern use kiya ja sakta hai; agent Azure DevOps se HTTPS/443 par outbound connect karta hai.

# 14. Troubleshooting checklist
| Symptom | Likely reason | Check / fix |
| --- | --- | --- |
| Job queued, start nahi hota | Agent offline / pool mismatch | Agent status, correct pool name, agent service running |
| `terraform` not found | Agent par Terraform missing / PATH issue | Install task or install binary; run `terraform version` |
| `az` not found | Azure CLI missing | Install Azure CLI on self-hosted agent; verify `az version` |
| Service connection authorization error | Pipeline ko connection permission nahi | Authorize pipeline; verify subscription scope and RBAC |
| Terraform backend 403 | Wrong identity or Storage data-plane permission | Check backend service connection, storage roles, tenant/subscription |
| Terraform task missing | Extension not installed or task version mismatch | Install/authorize correct extension or use CLI scripts |
| Wrong Terraform folder | workingDirectory / workDir path incorrect | Echo path; use `$(System.DefaultWorkingDirectory)` |
| YAML parse/indentation error | Indentation or invalid key hierarchy | Spaces only; validate YAML; inspect line and parent nesting |
| PowerShell/Bash command fails | Wrong shell or syntax for OS | Mac/Linux use Bash-compatible commands; Windows cmd syntax alag hai |
| Deploy runs on feature branch | Branch condition missing/wrong | Check full ref `refs/heads/main` and `succeeded()` |
| Security scan fails but pipeline passes | continueOnError enabled | Remove it for mandatory gates |

## Self-hosted Mac quick preflight
```bash
git --version
terraform version
az version
python3 --version
node --version
which terraform
which az
```

# 15. Interview revision and glossary
## 20-second interview answer: What is Azure Pipelines?
> **Answer:** Azure Pipelines is a CI/CD service in Azure DevOps that automates build, test and deployment. A YAML pipeline defines triggers, stages, jobs and steps. Jobs execute on Microsoft-hosted or self-hosted agents. Service connections provide secure access to Azure or other services, and artifacts carry validated build outputs into deployment stages.

## Quick interview questions
**Q. Pipeline aur agent mein difference?**

Pipeline workflow definition hai; agent woh machine hai jo job execute karti hai.

**Q. Agent pool kya hai?**

Agents ka logical group. Job us pool se available agent leta hai.

**Q. Stage vs Job?**

Stage major phase hai; job stage ke andar execution unit hai.

**Q. Job parallel kab chalega?**

Jab dependency/order constraint na ho aur agent capacity available ho.

**Q. dependsOn kya karta hai?**

Ek job/stage ko doosre ke complete hone par dependent banata hai.

**Q. trigger kya karta hai?**

Pipeline ko branch push ya defined event par start karta hai.

**Q. YAML pipeline kyun prefer karte hain?**

Pipeline as Code, version control, code review, repeatability aur GitOps.

**Q. Service connection kyun?**

Pipeline ko Azure resources par authenticate/authorize karne ka secure connection.

**Q. SPN aur WIF?**

SPN app identity hai; WIF federated trust se long-lived client secret ki dependency kam/hatata hai.

**Q. Artifact kya hai?**

Build output/package jo baad ke deployment stages use karte hain.

**Q. Build once deploy many?**

Ek tested artifact banao, same artifact ko Dev/QA/Prod promote karo.

**Q. Terraform init vs plan vs apply?**

Init backend/providers setup; plan proposed changes; apply actual changes.

**Q. ManualValidation ka use?**

Sensitive deployment se pehle human approval gate.

**Q. tfsec/Checkov kya karte hain?**

Terraform/IaC configuration ki security misconfigurations scan karte hain.

**Q. TFLint kya karta hai?**

Terraform code linting and configuration checks.

**Q. continueOnError kab avoid karna chahiye?**

Jab scan/test mandatory release gate ho; warna failure ke bawajood pipeline continue ho sakti hai.

**Q. Environment kya hai?**

Named deployment target like Dev, QA, Prod, with deployment history and checks.

**Q. Deployment Group vs Environment?**

Deployment Group classic release model; Environment modern YAML deployment target model.

**Q. main branch par kya controls?**

PR mandatory, reviewer approval, CI status checks, no direct push.

**Q. Prod deployment safe kaise banate ho?**

Protected branch, scan/test gates, reviewed plan, approval, least-privilege service connection, immutable artifact/plan.

## One-page memory map
```text
AZURE PIPELINES
|
+-- Trigger: Kab run hogi?
|   +-- branch push / PR validation / path filters
|
+-- Pool + Agent: Kahan execute hoga?
|   +-- Microsoft-hosted / Self-hosted Mac or VM
|
+-- Structure: Kaise organized hai?
|   +-- Stage -> Job -> Step/Task
|
+-- CI: Code sahi hai?
|   +-- lint -> scan -> test -> build -> artifact
|
+-- CD: Deploy kaise hoga?
|   +-- artifact -> environment -> approval -> release
|
+-- Infra: Terraform ka flow?
    +-- fmt -> validate -> scan -> init -> plan -> approve -> apply
```

# 16. Repository coverage
Yeh guide uploaded repository ke pipeline-focused notes aur YAML/code samples ko consolidate karta hai. Main coverage:

- ClassNotes 067–076: agents, Azure Pipelines basics, service principals, YAML structure, jobs, stages, pools and Terraform plan/apply examples.
- ClassNotes 098–110: pipeline recap, infrastructure deployment, GitFlow, CI linting, OWASP/DevSecOps, SonarQube.
- ClassNotes 112–114: CI security stages, continuous delivery, artifacts and deployment groups vs environments.
- ClassNotes 116–118: Java Maven pipeline, Python backend pipeline and enterprise lifecycle use case.
- ClassNotes 202–206: GitFlow with pipeline triggers, quality gates, database migration CI, Docker/ACR build-push and Kubernetes deployment flow.
- CodeSamples/Terraform/todoapp-iac-framework/pipelines/dev.yaml: Terraform init/plan, tfsec scan, manual validation and apply pattern.

> **Final study advice:** Pehle agent + one simple YAML pipeline khud run karo. Phir jobs/dependencies, stages/conditions, Terraform plan, manual approval, apply aur artifact deployment add karo. Sirf YAML ratna nahi; har task ka input, output, agent aur failure behaviour samajhna hai.

# 🚀 Section 14: Azure DevOps & CI/CD Pipelines

> **🔰 Beginner Tip:** Manually running `docker build`, `docker push`, and `kubectl apply` every time a developer fixes a typo is slow and error-prone! **CI/CD Pipelines** act like a robotic assembly line 🤖: the moment you push code to Git, the robot compiles it, runs unit tests, builds the Docker image, pushes it to ACR, asks for manager approval, and deploys it to Kubernetes!

---

## 📌 14.1 Introduction to Azure DevOps

### 🎬 The 5 Pillars of Azure DevOps

```mermaid
graph TD
    ADO["🛠️ Azure DevOps"] --> Boards["📋 Azure Boards<br>(Agile Work Items, Sprints)"]
    ADO --> Repos["🗂️ Azure Repos<br>(Git Code Repositories & PRs)"]
    ADO --> Pipes["🚀 Azure Pipelines<br>(Automated CI/CD YAML Workflows)"]
    ADO --> Test["🧪 Azure Test Plans<br>(Manual & Exploratory Testing)"]
    ADO --> Art["📦 Azure Artifacts<br>(Private NuGet/npm Packages)"]
```

### 🔄 CI vs CD Explained

| Stage | Full Name | What Happens Automatically |
|-------|-----------|----------------------------|
| **🔨 CI** | **Continuous Integration** | Developer pushes code → Pipeline compiles code → Runs xUnit tests → Builds & pushes Docker image to ACR |
| **🚀 CD** | **Continuous Delivery / Deployment** | Pipeline takes the tested Docker image → Deploys to `Dev` → `QA` → `UAT` → `Staging` → `Production` AKS namespaces (with manual approval gates!) |

---

## 📌 14.2 Git Branches, Pull Requests & Environments Strategy

### 🎬 Animated Multi-Environment Branching Flow

```
👨‍💻 Developer writes code in feature/login
        │
        ▼ (Pull Request + Code Review)
🌿 dev branch     ──► Triggers CI/CD ──► Deploys to AKS [dev namespace]
        │
        ▼ (Pull Request)
🌿 qa branch      ──► Triggers CI/CD ──► Deploys to AKS [qa namespace]
        │
        ▼ (Pull Request)
🌿 uat branch     ──► Triggers CI/CD ──► Deploys to AKS [uat namespace]
        │
        ▼ (Pull Request)
🌿 staging branch ──► Triggers CI/CD ──► Deploys to AKS [staging namespace]
        │
        ▼ (Pull Request + Approval Gate ✅)
👑 main / prod    ──► Triggers CI/CD ──► Deploys to AKS [prod namespace]
```

---

## 📌 14.3 Service Connections, Variable Groups & Environments

Before a pipeline can talk to Azure resources, we configure three things in Azure DevOps:

```
1️⃣ SERVICE CONNECTIONS (Project Settings → Service Connections)
   ├── 🐳 Docker Registry Connection   ──► Connects Pipeline to Azure Container Registry (ACR)
   ├── ☸️ Kubernetes Connection        ──► Connects Pipeline to AKS Cluster
   └── 🔐 Azure Resource Manager (ARM) ──► Connects Pipeline to Azure Key Vault

2️⃣ VARIABLE GROUPS (Pipelines → Library)
   Store environment-specific variables per microservice & environment:
   • products-microservice-dev     (k8sNamespace: 'dev', tag: 'dev')
   • products-microservice-qa      (k8sNamespace: 'qa',  tag: 'qa')
   • products-microservice-prod    (k8sNamespace: 'prod', tag: 'prod')

3️⃣ ENVIRONMENTS & APPROVALS (Pipelines → Environments)
   • Create environments: dev, qa, uat, staging, prod
   • Add "Approvals and Checks" ──► Pipeline pauses before deploying until
     Tech Lead clicks "Approve"! ✋✅
```

---

## 📌 14.4 Understanding Multi-Stage `azure-pipelines.yml`

### 📝 Complete Multi-Stage Pipeline Structure

```yaml
trigger:
  - dev
  - qa
  - uat
  - staging
  - prod

resources:
  - repo: self

variables:
  dockerRegistryServiceConnection: 'ecommerce-acr-connection'
  imageRepository: 'products-microservice'
  containerRegistry: 'ecommerceacr.azurecr.io'
  dockerfilePath: '$(Build.SourcesDirectory)/ProductsMicroService.API/Dockerfile'
  tag: '$(Build.BuildId)'
  vmImageName: 'ubuntu-latest'

stages:
  # 🔐 STAGE 0: Fetch Secrets from Azure Key Vault
  - stage: KeyVault
    displayName: Fetch Key Vault Secrets
    jobs:
      - job: GetSecrets
        pool:
          vmImage: $(vmImageName)
        steps:
          - task: AzureKeyVault@2
            inputs:
              azureSubscription: 'ecommerce-rg-connection'
              KeyVaultName: 'products-kv'
              SecretsFilter: '*'

  # 🔨 STAGE 1: Build & Push Docker Image to ACR
  - stage: Build
    displayName: Build and Push Stage
    jobs:
      - job: Build
        pool:
          vmImage: $(vmImageName)
        steps:
          - task: Docker@2
            displayName: Build and push image to ACR
            inputs:
              command: buildAndPush
              repository: $(imageRepository)
              dockerfile: $(dockerfilePath)
              containerRegistry: $(dockerRegistryServiceConnection)
              tags: |
                $(tag)

  # 🧪 STAGE 2: Run Unit Tests & Publish Test Results
  - stage: Test
    displayName: Execute Unit Tests
    dependsOn: Build
    jobs:
      - job: TestJob
        pool:
          vmImage: $(vmImageName)
        steps:
          - task: DotNetCoreCLI@2
            displayName: Restore NuGet Packages
            inputs:
              command: 'restore'
              projects: '**/*.csproj'
          - task: DotNetCoreCLI@2
            displayName: Build Tests
            inputs:
              command: 'build'
              projects: '**/*Tests.csproj'
          - task: DotNetCoreCLI@2
            displayName: Run Unit Tests
            inputs:
              command: 'test'
              projects: '**/*Tests.csproj'
              publishTestResults: true

  # 🚀 STAGE 3: Deploy to DEV Environment (Only if branch is 'dev')
  - stage: DeployDev
    displayName: Deploy to Dev
    dependsOn: Test
    condition: and(succeeded(), eq(variables['Build.SourceBranchName'], 'dev'))
    variables:
      - group: products-microservice-dev
    jobs:
      - deployment: DeployToDev
        environment: 'dev' # Triggers Approval Check!
        pool:
          vmImage: $(vmImageName)
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: KubernetesManifest@1
                  displayName: Deploy to AKS Dev Namespace
                  inputs:
                    action: 'deploy'
                    connectionType: 'kubernetesServiceConnection'
                    kubernetesServiceConnection: 'aks-dev-connection'
                    namespace: 'dev'
                    manifests: |
                      $(Build.SourcesDirectory)/k8s/products-deployment.yaml
                      $(Build.SourcesDirectory)/k8s/products-service.yaml
                    containers: |
                      $(containerRegistry)/$(imageRepository):$(tag)
```

---

## 📌 14.5 Azure Key Vault Integration

### 🎬 Why Azure Key Vault?

```
❌ BAD: Hardcoding passwords, connection strings, or keys in Git / YAML files
✅ GOOD: Store secrets in Azure Key Vault 🔐

How it works:
1. Create Key Vault: `az keyvault create --name products-kv --resource-group ecommerce-rg`
2. Assign yourself "Key Vault Administrator" role in Azure Portal (IAM)
3. Add secret: `az keyvault secret set --vault-name products-kv --name imageRepository --value "products-microservice"`
4. Assign the Azure DevOps Service Connection the "Key Vault Secrets User" role in IAM!
5. Use `AzureKeyVault@2` task in pipeline ──► Downloads secrets as pipeline variables `$(secretName)`!
```

### 📝 Key Takeaways
- [ ] **Azure Pipelines** uses declarative YAML (`Stages` → `Jobs` → `Steps/Tasks`)
- [ ] Request free **Microsoft-hosted parallelism** (or use a **Self-Hosted Agent** on your PC) to run pipelines on free accounts
- [ ] Use branch conditions (`eq(variables['Build.SourceBranchName'], 'dev')`) so pushes to `dev` only deploy to the `dev` AKS namespace
- [ ] **Variable Groups** keep environment-specific values organized outside YAML code
- [ ] **Azure Key Vault** protects sensitive secrets; remember to grant **"Key Vault Secrets User"** RBAC role to your DevOps Service Principal!

> 🚀 **Next:** How do we replace Ocelot with a managed cloud gateway, add B2C Single Sign-On, and use Azure Service Bus? Let's explore **APIM, Microsoft Entra ID B2C & Azure Service Bus**!

# 🛒 E-Commerce Platform — End-to-End Azure CI/CD Deployment

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Key Vault](https://img.shields.io/badge/Key_Vault-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

A full-stack e-commerce application deployed to **Azure App Service** with a fully automated **CI/CD pipeline** using **GitHub Actions**, **Federated Credentials**, and **Blue-Green Deployment** strategy.

## 🏗️ Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│   GitHub     │────▶│  GitHub Actions   │────▶│  Azure App Service  │
│  Repository  │     │  (CI/CD Pipeline) │     │  (Blue-Green Slots) │
└─────────────┘     └──────────────────┘     └─────────────────────┘
                            │                          │
                    ┌───────▼───────┐          ┌───────▼───────┐
                    │ Federated     │          │  Azure Key    │
                    │ Credentials   │          │  Vault        │
                    └───────────────┘          └───────────────┘
```

## ✨ Features

- **Full-Stack E-Commerce App** — Login authentication, database-driven catalog, customized UI
- **Azure Infrastructure** — Resource Group, App Service Plan, App Service provisioned via Azure CLI & ARM
- **Passwordless Deployment** — Azure App Registration with Federated Credentials & Managed Identity
- **Multi-Stage CI/CD** — Automated build, test, and blue-green deployment via GitHub Actions YAML pipeline
- **Secrets Management** — GitHub Secrets + Azure Key Vault, zero hardcoded credentials

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Cloud** | Azure App Service, Azure Resource Manager, Azure CLI |
| **CI/CD** | GitHub Actions, YAML Pipelines |
| **Security** | Azure Key Vault, Federated Credentials, Managed Identity, GitHub Secrets |
| **Deployment** | Blue-Green Deployment Strategy |

## 📂 Project Structure

```
├── .github/
│   └── workflows/
│       └── deploy.yml          # Multi-stage CI/CD pipeline
├── src/                        # Application source code
├── infra/
│   ├── setup-resources.sh      # Azure resource provisioning script
│   └── arm-template.json       # ARM template for infrastructure
├── .gitignore
└── README.md
```

## 🚀 Deployment Pipeline

```yaml
# Simplified pipeline overview
Stages:
  1. Build       → Install dependencies, run tests, create artifact
  2. Deploy-Staging → Deploy to staging slot (Blue)
  3. Smoke-Test   → Validate staging deployment
  4. Swap-Slots   → Swap staging ↔ production (Green)
```

## 🔐 Security Highlights

- **Zero hardcoded credentials** across the entire pipeline
- **Federated Identity** — GitHub OIDC token exchange with Azure AD, no client secrets
- **Managed Identity** — App Service accesses Key Vault without stored passwords
- **RBAC** — Least-privilege access for service principals

## 📖 Setup & Usage

```bash
# 1. Provision Azure infrastructure
az group create --name rg-ecommerce --location eastus
az appservice plan create --name asp-ecommerce --resource-group rg-ecommerce --sku B1
az webapp create --name app-ecommerce --resource-group rg-ecommerce --plan asp-ecommerce

# 2. Configure federated credentials (see infra/ for details)

# 3. Push to main branch to trigger CI/CD pipeline
git push origin main
```

---

**Author:** [Rasabathula Sahasra](https://github.com/rsahasra2009) | DevOps Engineer

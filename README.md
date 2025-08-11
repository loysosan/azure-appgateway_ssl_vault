# Azure Application Gateway with SSL from Key Vault (Terraform)

Provision an Azure Application Gateway (Standard_v2) and bind an SSL certificate stored in Azure Key Vault using a User Assigned Managed Identity. Managed identity is granted minimal Key Vault access via an access policy.

- Source files:
  - [main.tf](main.tf)
  - [provider.tf](provider.tf)
  - [variables.tf](variables.tf)
  - [.gitignore](.gitignore)

## What it deploys

- Resource Group (name from code or variables in [main.tf](main.tf))
- Virtual Network and subnets (App Gateway subnet included)
- User Assigned Managed Identity for App Gateway SSL access
- Application Gateway (Standard_v2) with:
  - Public frontend
  - HTTP/HTTPS listeners
  - Backend pool and HTTP settings
  - SSL certificate reference pulled from Key Vault
- Key Vault access policy for the managed identity to read secrets

Note: The project expects an existing Key Vault:
- Name: platform-vault-ssl
- Resource Group: platform-ssl-certs
Adjust in [main.tf](main.tf) under data "azurerm_key_vault" "existing" if needed.

## Architecture

- App Gateway gets its SSL certificate from Key Vault using a User Assigned Managed Identity.
- Terraform creates an access policy to allow Get/List secrets on that Key Vault.
- HTTPS listener uses the certificate name configured in the gateway.

## Prerequisites

- macOS/Linux shell, Terraform >= 1.4, Azure CLI >= 2.45
- Azure subscription with permissions to:
  - Create networking, identities, and App Gateway resources
  - Set Key Vault access policies on the target Key Vault
- An SSL certificate stored as a Key Vault secret (PFX) with a known secret name

## Quick start

1) Sign in and select subscription:
````bash
az login
az account set --subscription "<SUBSCRIPTION_ID>"
terraform-azure-gms-infra
│
├── modules
│   ├── vnet
│   ├── app_service
│   ├── application_gateway
│   ├── sql_database
│   ├── key_vault
│   ├── managed_identity
│
├── environments
│   ├── prod-us-east
│   │     main.tf
│   │     variables.tf
│   │     terraform.tfvars
│   │
│   ├── prod-eu
│         main.tf
│         variables.tf
│         terraform.tfvars
│
├── backend
│     backend.tf
│
├── provider.tf
├── variables.tf
└── README.md

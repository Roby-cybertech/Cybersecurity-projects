# Active Directory Configuration

I set up `robytech.local` like a small company would: department OUs, security groups, and a separate place for service accounts.

## OU Layout

```text
robytech.local
└── RobyTech
    ├── Departments
    │   ├── IT
    │   ├── Operations
    │   ├── HR
    │   ├── Finance
    │   └── Sales
    ├── Groups
    ├── Computers
    └── ServiceAccounts
        └── SQL Service

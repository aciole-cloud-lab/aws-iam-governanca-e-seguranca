# AWS — IAM, Governança e Segurança da Informação

Repositório principal do meu portfólio prático na **AWS**, focado em gestão de identidade e acesso (IAM), princípio do menor privilégio, criptografia de dados, auditoria forense e conformidade operacional.

## 🎯 Objetivos e Competências Demonstradas

* **Gestão de Identidades e Acessos (IAM):** Criação e governança de usuários, grupos (`EC2-Admin`, `EC2-Support`, `S3-Support`), políticas de senha e análise de permissões granulares.
* **Proteção de Dados e Criptografia:** Criação e controle de chaves simétricas no **AWS KMS** (`MyKMSKey`) e criptografia/descriptografia de arquivos sensíveis via **AWS Encryption CLI**.
* **Auditoria e Resposta a Incidentes:** Configuração de trilhas de auditoria no **AWS CloudTrail** com logs criptografados no S3, análise investigativa em Linux (`grep`, `python3`) e **Amazon Athena**, seguida de contenção de exposição de acesso.
* **Hardening e Governança de Patches:** Automação de conformidade e atualização de sistemas operacionais Linux e Windows com **AWS Systems Manager (Patch Manager)**.
* **Governança de Recursos e Armazenamento (Complementares):** Padronização de inventário via *tags* na AWS CLI e controle de políticas/bloqueio de acesso público em buckets **Amazon S3**.

## 📁 Estrutura do Repositório

```text
aws-iam-governanca-e-seguranca/
├── README.md
├── 01-iam-controle-de-acesso-menor-privilegio/
│   ├── README.md
│   └── politicas/
├── 02-kms-criptografia-de-dados/
│   ├── README.md
│   └── comandos-cli.sh
├── 03-cloudtrail-auditoria-e-resposta-incidentes/
│   ├── README.md
│   └── queries-athena.sql
├── 04-systems-manager-patch-governance/
│   ├── README.md
│   └── evidencias/
└── complementares/
    ├── governanca-tags-aws-cli/
    │   └── README.md
    └── governanca-s3-e-permissoes/
        └── README.md

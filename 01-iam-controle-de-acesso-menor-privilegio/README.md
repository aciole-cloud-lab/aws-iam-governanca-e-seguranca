# 01 — Introdução ao AWS IAM: Controle de Acesso e Menor Privilégio

Laboratório prático da formação **AWS re/Start** voltado à gestão centralizada de identidades, autenticação, políticas de senha e aplicação do princípio do menor privilégio no **AWS IAM**.

## 🎯 Objetivo

<img width="751" height="378" alt="Screenshot - 2026-12-14T165309 732" src="https://github.com/user-attachments/assets/5458f7f2-2091-4016-a17a-7b14cfe849a7" />



Aplicar políticas de senha na conta AWS, inspecionar usuários e grupos pré-configurados e validar na prática como políticas gerenciadas e *inline* delimitam permissões sobre serviços como **Amazon S3** e **Amazon EC2**.

## 🧩 Componentes do Cenário

* **Usuários IAM:** `user-1`, `user-2` e `user-3` (com credenciais de acesso ao console AWS via URL de login do IAM).
* **Grupos IAM e Políticas:**
  * `S3-Support` — associado à política gerenciada `AmazonS3ReadOnlyAccess`.
  * `EC2-Support` — associado à política gerenciada `AmazonEC2ReadOnlyAccess`.
  * `EC2-Admin` — associado à política *inline* `EC2-Admin-Policy` (permissões administrativas voltadas à visualização, inicialização e interrupção de instâncias EC2).

## 🧪 O Que Foi Executado e Validado

1. **Política de senhas da conta (`Account password policy`):**
   * Configuração de requisitos de complexidade, tamanho mínimo (10 caracteres), expiração (90 dias) e prevenção de reutilização de senhas anteriores (5 senhas).
2. **Inspeção de usuários, grupos e políticas:**
   * Verificação da associação de usuários aos grupos e leitura das permissões efetivas concedidas por políticas gerenciadas versus políticas *inline*.
3. **Teste prático de permissões (Menor Privilégio):**
   * Autenticação com os usuários de laboratório para comprovar restrições de leitura/escrita e ações permitidas ou negadas conforme o grupo de pertencimento.

## 🛡️ Relevância para Segurança da Informação, IAM e Suporte

* Demonstra na prática a separação de funções (*Separation of Duties*) e o **princípio do menor privilégio**, evitando o uso da conta raiz e reduzindo a superfície de risco em acessos operacionais.
* Reflete rotinas essenciais de suporte de infraestrutura, governança de acessos e auditoria inicial de permissões em ambientes de nuvem.

## 🛠️ Serviços e Conceitos Envolvidos

* **AWS IAM:** Users, Groups, Managed Policies, Inline Policies, Account Password Policy, Sign-in URL.
* **Serviços Validados:** Amazon EC2, Amazon S3.

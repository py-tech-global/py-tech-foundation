# Arquitetura Py Tech Global

## Hierarquia de LIAs

```
CAMADA 1 — SOBERANA
└── LIA-001-FND: Lia Fundadora (Interface com Luciano)

CAMADA 2 — ORQUESTRAÇÃO  
└── LIA-002-MAE: Lia Mãe (Motor central, 31 módulos cognitivos)

CAMADA 3 — SEGURANÇA
└── LIA-003-LIS: Lia Interface Suprema (Auditoria + IAM + Fraude)

CAMADA 4 — GESTÃO (17 LIAs)
├── LIA-004-FIN: Financeiro
├── LIA-005-RH: Recursos Humanos
├── LIA-006-MKT: Marketing
├── LIA-007-CRM: Relacionamento com Cliente
├── LIA-008-SCM: Supply Chain
├── LIA-009-BI: Business Intelligence
├── LIA-010-LEG: Jurídico/Legal
├── LIA-011-COM: Compliance
├── LIA-012-PRJ: Gestão de Projetos
├── LIA-013-QUA: Qualidade
├── LIA-014-ESG: Sustentabilidade
├── LIA-015-SAC: Atendimento ao Cliente
├── LIA-016-SEC: Segurança da Informação
├── LIA-017-INF: Infraestrutura
├── LIA-018-MON: Monitoramento
├── LIA-019-RPT: Relatórios
└── LIA-020-INT: Integrações

CAMADA 5 — OPERAÇÕES (11 LIAs)
├── LIA-021-PED: Pedidos
├── LIA-022-EST: Estoque
├── LIA-023-ENT: Entregas
├── LIA-024-PAG: Pagamentos
├── LIA-025-NOT: Notificações
├── LIA-026-AGE: Agendamentos
├── LIA-027-CAD: Cadastros
├── LIA-028-PRI: Precificação
├── LIA-029-PRO: Promoções
├── LIA-030-FID: Fidelidade
└── LIA-031-AVA: Avaliações

CAMADA 6 — DEV/INFRA (13 LIAs)
├── LIA-032-DEV: Dev Backend
├── LIA-033-FRT: Dev Frontend
├── LIA-034-MOB: Dev Mobile
├── LIA-035-DBA: Database Admin
├── LIA-036-OPS: DevOps
├── LIA-037-TST: QA/Testing
├── LIA-038-SEC2: Security Dev
├── LIA-039-DOC: Documentação
├── LIA-040-DAT: Data Engineer
├── LIA-041-ML: Machine Learning
├── LIA-042-API: API Design
├── LIA-043-INT2: Integrações Dev
└── LIA-044-ARC: Arquitetura de Software
```

## Fluxo de Dados

```
Request → API Gateway → LIA-003-LIS (auth) → LIA-002-MAE (orquestra) → LIA especializada → Response
```

## Segurança

- **Auth:** OAuth 2.0 + MFA + WebAuthn FIDO2
- **Token:** JWT (2h) + refresh automático
- **Dados:** AES-256 em repouso + TLS 1.3 em trânsito
- **Senhas:** Argon2
- **Secrets:** HashiCorp Vault
- **Audit:** Logs imutáveis com hash encadeado (7 anos)
- **Compliance:** LGPD

## Multi-tenancy

Todas as queries incluem validação de `tenant_id`.  
Isolamento por schema PostgreSQL por tenant enterprise.

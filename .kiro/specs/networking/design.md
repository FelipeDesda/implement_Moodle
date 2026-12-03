# Design — Módulo Terraform: networking

## Visão geral

O módulo `networking` encapsula todos os recursos de rede da infraestrutura Moodle. Ele é invocado pelo `main.tf` raiz antes dos módulos `compute` e `database`, que dependem dos seus outputs para obter os IDs de VPC e subnets.

## Topologia de rede

```
Internet
    │
    ▼
Internet Gateway (aws_internet_gateway.main)
    │
    ▼
Route Table pública  ──────────────────────────────────────────────
  0.0.0.0/0 → IGW                                                   │
    │                                                                │
    ▼                                                                │
Subnet pública 10.0.1.0/24 (us-east-1a)           Subnets privadas (sem rota para IGW)
  └── EC2 Moodle (SG: sg-app)                        ├── 10.0.2.0/24 (us-east-1a)
        │ porta 5432                                  └── 10.0.3.0/24 (us-east-1b)
        ▼                                                   │
      RDS PostgreSQL (SG: sg-db) ◄────────────────────────┘
```

## Decisões de design

### Bloco CIDR da VPC: `10.0.0.0/16`
Oferece 65 536 endereços, mais do que suficiente para o ambiente educacional. O `/16` é o padrão recomendado pela AWS para VPCs de propósito geral e deixa espaço para crescimento sem conflito com ranges tipicamente usados em redes locais (`192.168.0.0/16`).

### Uma subnet pública, duas privadas
A EC2 precisa de IP público para receber tráfego HTTP e SSH. O RDS não precisa de IP público — fica em subnets privadas. O AWS DB Subnet Group exige ao menos duas AZs, por isso duas subnets privadas em `us-east-1a` e `us-east-1b`. Não há necessidade de segunda subnet pública porque não há Load Balancer neste cenário.

### Sem NAT Gateway
No Learn Lab, o RDS não precisa iniciar conexões com a internet — só recebe conexões da EC2. Portanto, não é necessário NAT Gateway nas subnets privadas. Isso reduz custo (NAT Gateway custa ~USD 0,045/h) e evita um recurso que pode não estar disponível na conta do Learn Lab.

### Security Groups separados por módulo, regra de ingresso RDS no raiz
O Security Group da EC2 (`sg-app`) é criado no módulo `compute`; o do RDS (`sg-db`) é criado no módulo `database`. A regra `aws_security_group_rule` que liga os dois (`source_security_group_id = sg-app`) fica no `main.tf` raiz para evitar dependência circular entre módulos.

### Variáveis parametrizadas com defaults seguros
Todos os CIDRs e AZs são variáveis com defaults documentados. O `ssh_allowed_cidr` não tem default no módulo de rede (recebe o valor do root module), incentivando o aluno a restringir ao seu IP.

## Estrutura de arquivos do módulo

```
terraform/modules/networking/
├── main.tf        # Recursos: VPC, IGW, subnets, route table, SG EC2, SG RDS
├── variables.tf   # Declaração de todas as variáveis de entrada
└── outputs.tf     # Exports: vpc_id, subnet IDs, SG IDs
```

## Recursos Terraform criados

| Recurso | Nome lógico | Descrição |
|---|---|---|
| `aws_vpc` | `main` | VPC principal da infraestrutura |
| `aws_internet_gateway` | `main` | Saída para internet da subnet pública |
| `aws_subnet` | `public` | Subnet pública para EC2 |
| `aws_subnet` | `private_a` | Subnet privada AZ-a para RDS |
| `aws_subnet` | `private_b` | Subnet privada AZ-b para DB Subnet Group |
| `aws_route_table` | `public` | Route table com rota 0.0.0.0/0 → IGW |
| `aws_route_table_association` | `public` | Associa route table à subnet pública |

> Os Security Groups (`sg-app` e `sg-db`) ficam nos módulos `compute` e `database` respectivamente, pois cada módulo gerencia o SG do recurso que provê.

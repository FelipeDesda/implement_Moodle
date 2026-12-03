# Tasks — Módulo Terraform: networking

## Status geral
Módulo implementado e validado (`terraform validate` e `terraform plan` executados com sucesso).

---

## Tarefas

- [x] **TASK-01** — Criar `terraform/modules/networking/variables.tf`
  - Declarar variáveis: `vpc_cidr`, `public_subnet_cidr`, `private_subnet_a_cidr`, `private_subnet_b_cidr`, `availability_zone_a`, `availability_zone_b`, `environment`, `project_name`.
  - Todas as variáveis com `description` e `type = string`.

- [x] **TASK-02** — Criar `aws_vpc.main` em `main.tf`
  - CIDR via `var.vpc_cidr`.
  - `enable_dns_hostnames = true` e `enable_dns_support = true`.
  - Tags com `Name`, `Environment`.

- [x] **TASK-03** — Criar `aws_internet_gateway.main`
  - Vinculado à VPC via `vpc_id = aws_vpc.main.id`.

- [x] **TASK-04** — Criar as três subnets
  - `aws_subnet.public`: CIDR `var.public_subnet_cidr`, AZ `var.availability_zone_a`, `map_public_ip_on_launch = true`.
  - `aws_subnet.private_a`: CIDR `var.private_subnet_a_cidr`, AZ `var.availability_zone_a`.
  - `aws_subnet.private_b`: CIDR `var.private_subnet_b_cidr`, AZ `var.availability_zone_b`.

- [x] **TASK-05** — Criar `aws_route_table.public` e associação
  - Route `0.0.0.0/0 → aws_internet_gateway.main.id`.
  - `aws_route_table_association.public` vinculando a route table à subnet pública.

- [x] **TASK-06** — Criar `terraform/modules/networking/outputs.tf`
  - Exportar: `vpc_id`, `vpc_cidr`, `internet_gateway_id`, `public_subnet_id`, `private_subnet_a_id`, `private_subnet_b_id`, `public_route_table_id`.

- [x] **TASK-07** — Validar formatação e sintaxe
  - `terraform fmt -check -recursive` sem diff.
  - `terraform validate` sem erros.

- [x] **TASK-08** — Executar `terraform plan` e capturar evidência
  - Plan executado sem erros.
  - Screenshot salvo em `evidencias/terraform apply.png`.

- [x] **TASK-09** — Implementar `aws_security_group_rule` no `main.tf` raiz
  - Regra de ingresso 5432 no SG do RDS com `source_security_group_id` apontando para o SG da EC2.
  - Criada no `main.tf` raiz (fora dos módulos) para evitar dependência circular.

- [ ] **TASK-10** — Adicionar segunda subnet pública (opcional para ALB futuro)
  - Criar `aws_subnet.public_b` em `us-east-1b` com CIDR `10.0.4.0/24`.
  - Associar à mesma route table pública.
  - Necessário se o ambiente evoluir para Application Load Balancer com múltiplas AZs.

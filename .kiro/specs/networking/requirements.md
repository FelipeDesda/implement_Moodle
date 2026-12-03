# Requirements — Módulo Terraform: networking

## Contexto

O módulo `networking` provisiona toda a camada de rede da infraestrutura Moodle na AWS, dentro das restrições do AWS Academy Learner Lab (região `us-east-1`, sem Route 53, ACM, CloudFront ou IAM personalizado).

## Requisitos funcionais

### REQ-01 — VPC
- Criar uma VPC com bloco CIDR `10.0.0.0/16` na região `us-east-1`.
- Habilitar `enable_dns_hostnames` e `enable_dns_support` para que os recursos internos resolvam nomes DNS da AWS.
- Parametrizar o CIDR via variável `vpc_cidr` com default `10.0.0.0/16`.

### REQ-02 — Subnets públicas
- Criar pelo menos 1 subnet pública com CIDR `10.0.1.0/24` na AZ `us-east-1a`.
- A subnet pública deve ter `map_public_ip_on_launch = true` para que a EC2 receba IP público automaticamente.

### REQ-03 — Subnets privadas
- Criar pelo menos 2 subnets privadas em AZs diferentes (`us-east-1a` e `us-east-1b`), exigência do AWS DB Subnet Group para RDS.
- CIDRs: `10.0.2.0/24` (AZ a) e `10.0.3.0/24` (AZ b).
- As subnets privadas **não** devem ter `map_public_ip_on_launch`.

### REQ-04 — Internet Gateway e Route Table pública
- Criar um Internet Gateway e anexá-lo à VPC.
- Criar uma route table pública com rota `0.0.0.0/0 → IGW`.
- Associar a route table à subnet pública.
- As subnets privadas **não** devem ter rota para o IGW.

### REQ-05 — Security Group da EC2 (`sg-app`)
- Permitir entrada HTTP na porta 80 de qualquer origem (`0.0.0.0/0`) para acesso ao Moodle.
- Permitir entrada SSH na porta 22 restrita ao CIDR configurado em `ssh_allowed_cidr` (nunca `0.0.0.0/0` em produção).
- Permitir saída irrestrita (`0.0.0.0/0`) para downloads de imagens Docker, atualizações de pacotes e conexão ao RDS.

### REQ-06 — Security Group do RDS (`sg-db`)
- Criar o Security Group do RDS sem regras de ingresso fixas no próprio recurso.
- A regra de ingresso na porta 5432 deve referenciar o Security Group da EC2 como origem, não um CIDR fixo.
- Essa regra é criada como `aws_security_group_rule` separado no `main.tf` raiz para evitar dependência circular entre os módulos `compute` e `database`.

### REQ-07 — Outputs obrigatórios
O módulo deve expor os seguintes outputs para consumo pelos módulos `compute` e `database`:
- `vpc_id`
- `vpc_cidr`
- `internet_gateway_id`
- `public_subnet_id`
- `private_subnet_a_id`
- `private_subnet_b_id`
- `public_route_table_id`

## Restrições do AWS Learn Lab

- Usar somente recursos disponíveis no Learn Lab: `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_route_table`, `aws_route_table_association`, `aws_security_group`, `aws_security_group_rule`.
- **Não** criar `aws_nat_gateway`, `aws_eip`, `aws_route53_*`, `aws_acm_*` ou qualquer recurso IAM.
- Região fixa: `us-east-1`.
- O RDS não precisa de NAT Gateway porque as subnets privadas só precisam receber conexões da EC2, não de acesso à internet.

## Critérios de aceitação

- `terraform validate` passa sem erros.
- `terraform fmt -check -recursive` passa sem diff.
- `terraform plan` executa sem erros e lista os recursos esperados.
- Os Security Groups isolam corretamente: nenhum acesso externo direto ao RDS.

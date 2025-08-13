# Cloud-Fit API

## Objetivo do Projeto

Este projeto é uma API REST simples desenvolvida com FastAPI em Python. Ela possui uma rota `/status` que retorna `{ "status": "ok" }`, servindo como exemplo de aplicação e base para integrações futuras.

## Como rodar localmente

1. Instale o Python 3.10 ou superior.
2. Instale as dependências:
   ```bash
   pip install fastapi uvicorn pytest
   ```
3. Execute a API:
   ```bash
   uvicorn app.main:app --reload
   ```
4. Acesse `http://localhost:8000/status` para verificar o status.
5. Para rodar os testes:
   ```bash
   pytest tests/
   ```

## Documentação da Infraestrutura

A infraestrutura é provisionada via Terraform e inclui:
- 1 instância EC2 (Ubuntu)
- 1 grupo de segurança liberando a porta 80
- 1 bucket S3 para armazenamento

Os arquivos de configuração estão em `infra/main.tf`. Para aplicar:
```bash
cd infra
terraform init
terraform apply
```

## Documentação do CI/CD

A pipeline do GitHub Actions está definida em `.github/workflows/ci-cd.yml` e realiza:
- Instalação das dependências
- Execução dos testes
- Passo de deploy (placeholder, configure conforme sua necessidade)

Para personalizar o deploy, edite o passo `Deploy (placeholder)` no workflow.

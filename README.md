# Cloud-Fit API

## Projeto criado apenas com prompts

### Prompt inicial

Dentro deste workspace, gere um projeto de uma api REST simples com uma rota /status que retorna um { status: "ok" } em python utilizando fastApi criando também os devidos testes de unidade.

Adicione um script terraform com os seguintes requisitos:

- 1 instancia EC2
- 1 grupo de segurança com porta 80 liberada
- 1 bucket de armazenamento

Adicione uma pipeline CI/CD do github actions que:

- Instale as dependências
- Rode os testes
- Faz o deploy

Adicione no README do repositório:

- O objetivo do projeto
- Como rodar localmente
- Documentação da infraestrutura
- Documentação do CI/CD

### Inconsistências

- Faltou a lib httpx
- Não criava um ambiente virtual venv
- Não instalava a partir do requirements.txt
- Não adicionava os arquivos __init__.py nas pastas /app e /tests, o que é uma boa prática e evita erros de `module not found` muito comuns em python

Todos os problemas foram corrigidos utilizando prompts.

## Objetivo do Projeto

Este projeto é uma API REST simples desenvolvida com FastAPI em Python. Ela possui uma rota `/status` que retorna `{ "status": "ok" }`, servindo como exemplo de aplicação e base para integrações futuras.


## Como rodar localmente

1. Instale o Python 3.10 ou superior.
2. Crie e ative um ambiente virtual:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Execute a API:
   ```bash
   uvicorn app.main:app --reload
   ```
5. Acesse `http://localhost:8000/status` para verificar o status.
6. Para rodar os testes:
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

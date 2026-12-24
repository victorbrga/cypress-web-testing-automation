# Cypress + BDD: Testes Exploratórios e Automação E2E

Projeto de portfólio de QA: testes exploratórios manuais documentados em BDD e automação E2E com Cypress sobre uma aplicação web de gestão de formulários e bancos de dados.

## 🎯 Objetivo

Explorar a aplicação, identificar comportamentos inesperados (bugs, inconsistências de UX e falhas de validação) e documentá-los de forma clara, no padrão **cenário, passos de reprodução e resultado observado**. Cada caso de teste tem uma **evidência em vídeo**.

Além da documentação manual, os fluxos mais críticos foram automatizados com **Cypress**, para demonstrar também a parte técnica de automação de testes.

## 🧪 Onde encontrar os casos de teste

Os casos estão na pasta [`docs/`](./docs), com **um arquivo por funcionalidade**:

| Arquivo | Funcionalidade |
|---|---|
| [`docs/login.md`](./docs/login.md) | Tela de Login |
| [`docs/dashboard.md`](./docs/dashboard.md) | Tela inicial (pós-login) |
| [`docs/bancosdedados.md`](./docs/bancosdedados.md) | Módulo de Bancos de Dados |
| [`docs/formularios.md`](./docs/formularios.md) | Módulo de Formulários |

Cada caso segue o formato **BDD** (Given/When/Then) e contém:

- **Cenário** (Dado/Quando/Então): o comportamento esperado
- **Resultado observado**: o que aconteceu e o impacto para o usuário
- **Evidência**: vídeo da reprodução

| Emoji | Significado |
|---|---|
| ✅ | Funciona como esperado |
| ❌ | Não funciona como esperado (bug ou falha) |
| ⚠️ | Funciona parcialmente ou é uma proposta de melhoria |

## 🎥 Sobre as evidências

Todos os casos incluem um link de vídeo com a reprodução do cenário, para validar o passo a passo sem depender só da descrição.

## ⚙️ Automação (Cypress)

Os fluxos críticos foram automatizados com Cypress (JavaScript), com um comando customizado `cy.login()` para reaproveitar a autenticação.

### Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior

### Como rodar

```bash
git clone https://github.com/victorbrga/NOVO-NOME.git
cd NOVO-NOME
npm install

# Defina a URL da aplicação testada
export CYPRESS_BASE_URL="https://url-da-aplicacao"

# Modo interativo
npm run cy:open

# Ou via terminal (headless)
npm run cy:run
```

## 🛠️ Tecnologias

Cypress, JavaScript, BDD (Given/When/Then), Git e GitHub.

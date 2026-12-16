# 🚀 Cypress API Automation - Exercício de automação

**Testes profissionais de API com Cypress utilizando Page Object Model (POM) + relatórios HTML**

[![Cypress Tests](https://img.shields.io/badge/tests-8%20passing-brightgreen)](https://github.com/adityadwic/Cypress-API-Automation)
[![Test Reports](https://img.shields.io/badge/reports-HTML%20%2B%20Markdown-blue)](./cypress/reports/)
[![Cypress](https://img.shields.io/badge/cypress-13.3.1-green)](https://cypress.io)
[![Node.js](https://img.shields.io/badge/node-18.20.5-green)](https://nodejs.org)

Este projeto demonstra testes de automação de API de nível empresarial para o site [Automation Exercise](https://automationexercise.com), utilizando Cypress e práticas modernas, incluindo o padrão de projeto Page Object Model, relatórios abrangentes de testes e integração de CI/CD.

## 🎯 Visão geral

Este repositório contém testes de automação de API prontos para produção que validam as APIs do Automation Exercise com Cypress. A implementação segue padrões da indústria, com arquitetura limpa, componentes reutilizáveis, cobertura abrangente de testes e **relatórios profissionais de testes em HTML**.

### 🔗 APIs testadas

| API | Endpoint | Método | Descrição |
|-----|----------|--------|-----------|
| **API 1** | `/api/productsList` | GET | Obtém a lista completa de produtos |
| **API 3** | `/api/brandsList` | GET | Obtém a lista completa de marcas |

## ✨ Principais recursos

- 🏗️ **Page Object Model (POM)** - Separação clara entre a lógica dos testes e as interações com APIs
- 📊 **Relatórios HTML** - Relatórios interativos do Mochawesome com gráficos e métricas
- 🛠️ **Funções utilitárias** - Métodos reutilizáveis de validação e auxílio
- 🎨 **Comandos personalizados** - Funcionalidades aprimoradas do Cypress para testes de API
- 🔍 **Testes abrangentes** - Validação de respostas, testes de desempenho e tratamento de erros
- 🔄 **Testes de integração** - Validação da consistência entre APIs
- 📝 **Gerenciamento de dados de teste** - Geração e gerenciamento centralizados dos dados de teste
- 🚀 **Testes de desempenho** - Validação e otimização do tempo de resposta
- 🛡️ **Tratamento de erros** - Testes abrangentes de cenários de erro
- 📋 **Pronto para CI/CD** - Fluxo de trabalho do GitHub Actions incluído
- 🎯 **Taxa de aprovação de 100%** - Os 8 testes passam consistentemente

## 🏛️ Arquitetura do projeto

```text
cypress/
├── e2e/
│   └── API-AutomationExerice/
│       ├── simple-api-tests.cy.js          ✅ Testes principais (8/8 aprovados)
│       ├── products-api.cy.js              📦 Testes da API de produtos com POM
│       ├── brands-api.cy.js                🏷️ Testes da API de marcas com POM
│       └── complete-api-suite.cy.js        🔄 Testes de integração
├── support/
│   ├── commands.js                         🛠️ Comandos personalizados do Cypress
│   ├── e2e.js                              ⚙️ Configuração global dos testes
│   ├── pages/
│   │   └── AutomationExerciseAPI.js        📄 Page Object Model
│   └── utils/
│       ├── APIUtils.js                     🔧 Funções utilitárias de API
│       └── TestDataFactory.js             🏭 Gerador de dados de teste
├── reports/                                📊 Relatórios de teste (gerados automaticamente)
│   ├── html/
│   │   └── merged-report.html              🎯 Relatório HTML interativo
│   └── *.json                              📄 Dados brutos dos testes
docs/
├── REPORTING.md                            📋 Guia de relatórios
└── TEST_REPORT.md                          📊 Últimos resultados dos testes
```

## 🚀 Início rápido

### Pré-requisitos

- [Node.js](https://nodejs.org/) (v14 ou superior)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/)

### Instalação

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/adityadwic/Cypress-API-Automation.git
   cd Cypress-API-Automation
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

## 🧪 Executando os testes

### Execução rápida dos testes

```bash
# 🎯 Gera os testes com relatórios HTML (RECOMENDADO)
npm run test:report

# Executa todos os testes
npm test

# Executa os testes principais
npm run test:simple

# Executa testes específicos de API
npm run test:products      # Somente a API de produtos
npm run test:brands        # Somente a API de marcas
npm run test:complete      # Suíte completa de testes
npm run test:all           # Todos os testes de API

# Executa os testes em diferentes modos
npm run test:headed        # Modo com interface gráfica
npm run test:chrome        # Navegador Chrome
npm run test:firefox       # Navegador Firefox
```

### 📊 Relatórios de testes

<img width="1439" height="843" alt="cypress-test-report" src="https://github.com/user-attachments/assets/f176896a-9f69-4ada-89a0-7841a25489e9" />

```bash
# Gera e visualiza os relatórios HTML
npm run test:report       # Executa os testes e gera o relatório
npm run generate:report   # Gera o relatório a partir dos dados existentes
npm run report:open       # Abre o relatório HTML no navegador
npm run clean:reports     # Remove os relatórios antigos
```

### Modo interativo do Cypress

```bash
# Abre o Test Runner do Cypress
npm run test:open
```

## 📊 Resultados dos testes e relatórios

### 🎯 Situação atual dos testes

**✅ 8/8 testes aprovados (taxa de sucesso de 100%)**

| Suíte de testes | Situação | Duração | Cobertura |
|-----------------|----------|---------|-----------|
| API de produtos | ✅ 3/3 | ~1,2 s | GET e tratamento de erros |
| API de marcas | ✅ 3/3 | ~1,1 s | GET, validação e tratamento de erros |
| Desempenho | ✅ 1/1 | ~0,7 s | Tempo de resposta menor que 5 s |
| Integração | ✅ 1/1 | ~0,8 s | Consistência entre APIs |

### 📈 Relatórios HTML dos testes

O projeto gera **relatórios HTML interativos** com Mochawesome:

**Recursos:**

- 📊 Gráficos e diagramas visuais
- 🎯 Estatísticas de testes aprovados e reprovados
- ⏱️ Métricas de desempenho
- 🔍 Resultados detalhados dos testes
- 💻 Visualização compatível com navegador

**Localização do relatório:** `cypress/reports/html/merged-report.html`

**Acesso rápido:**

```bash
npm run test:report    # Gera um novo relatório
npm run report:open    # Visualiza o relatório mais recente
```

### 📋 Detalhes da cobertura dos testes

✅ **Testes aprovados:**

1. API de produtos - validação da requisição GET
2. API de produtos - tratamento de erro do método POST
3. API de marcas - validação da requisição GET
4. API de marcas - verificação das marcas esperadas
5. API de marcas - tratamento de erro do método POST
6. Testes de desempenho para ambas as APIs
7. Consistência dos dados entre as APIs
8. Tratamento de erros para endpoints inválidos

## 🏗️ Implementação do Page Object Model

### Objeto de página da API (`AutomationExerciseAPI.js`)

```javascript
import AutomationExerciseAPI from '../../support/pages/AutomationExerciseAPI.js';

const apiPage = new AutomationExerciseAPI();

// Obtém todos os produtos
apiPage.getAllProducts().then((response) => {
  // Lógica do teste
});

// Obtém todas as marcas
apiPage.getAllBrands().then((response) => {
  // Lógica do teste
});
```

### Funções utilitárias (`APIUtils.js`)

```javascript
import APIUtils from '../../support/utils/APIUtils.js';

// Valida o código de status
APIUtils.validateStatusCode(response, 200);

// Valida a estrutura da resposta
APIUtils.validateProductsListStructure(response);

// Registra detalhes da resposta
APIUtils.logResponseDetails(response, 'Nome do teste');
```

### Comandos personalizados

```javascript
// Requisição de API aprimorada com registro
cy.apiRequest('GET', 'https://automationexercise.com/api/productsList');

// Valida a resposta da API
cy.validateApiResponse(response, 200);

// Chamadas específicas da API Automation Exercise
cy.automationExerciseApi('/productsList');
```

## 🎯 Cobertura dos testes

### Validação da API

- ✅ Requisições HTTP bem-sucedidas (GET)
- ✅ Validação do método HTTP (POST, PUT e DELETE não são permitidos)
- ✅ Validação da estrutura da resposta
- ✅ Validação dos tipos de dados
- ✅ Validação dos códigos de resposta

### Testes de desempenho

- ✅ Validação do tempo de resposta (menos de 5 segundos)
- ✅ Tratamento de requisições concorrentes
- ✅ Recursos de testes de carga

### Tratamento de erros

- ✅ Métodos HTTP inválidos
- ✅ Endpoints inválidos
- ✅ Requisições malformadas
- ✅ Cenários de erro de rede

### Testes de integração

- ✅ Consistência dos dados entre APIs
- ✅ Validação da relação entre marcas e produtos
- ✅ Verificação da integridade dos dados

## 🛠️ Configuração

### Scripts do pacote (`package.json`)

```json
{
  "scripts": {
    "test": "cypress run",
    "test:open": "cypress open",
    "test:simple": "cypress run --spec 'cypress/e2e/API-AutomationExerice/simple-api-tests.cy.js'",
    "test:products": "cypress run --spec 'cypress/e2e/API-AutomationExerice/products-api.cy.js'",
    "test:brands": "cypress run --spec 'cypress/e2e/API-AutomationExerice/brands-api.cy.js'",
    "test:complete": "cypress run --spec 'cypress/e2e/API-AutomationExerice/complete-api-suite.cy.js'",
    "test:all": "cypress run --spec 'cypress/e2e/API-AutomationExerice/*.cy.js'",
    "test:headed": "cypress run --headed",
    "test:chrome": "cypress run --browser chrome",
    "test:firefox": "cypress run --browser firefox",
    "test:report": "npm run test:simple && npm run generate:report",
    "generate:report": "mochawesome-merge cypress/reports/*.json > cypress/reports/merged-report.json && marge cypress/reports/merged-report.json --reportDir cypress/reports/html",
    "clean:reports": "rm -rf cypress/reports",
    "report:open": "open cypress/reports/html/merged-report.html"
  }
}
```

### Configuração do Cypress (`cypress.config.js`)

```javascript
module.exports = defineConfig({
  e2e: {
    baseUrl: 'https://automationexercise.com',
    requestTimeout: 10000,
    responseTimeout: 10000,
    retries: { runMode: 2, openMode: 1 },
    env: { apiBaseUrl: 'https://automationexercise.com/api' }
  },
  reporter: 'mochawesome',
  reporterOptions: {
    reportDir: 'cypress/reports',
    overwrite: false,
    html: true,
    json: true,
    timestamp: 'mmddyyyy_HHMMss'
  }
});
```

## 📈 Integração de CI/CD

Este projeto está **pronto para produção** para integração de CI/CD com geração automatizada de relatórios de testes.

### Fluxo de trabalho do GitHub Actions (`.github/workflows/api-tests.yml`)

```yaml
name: 🚀 Testes de automação de API
on:
  push:
    branches: [ master, main ]
  pull_request:
    branches: [ master, main ]
  schedule:
    - cron: '0 6 * * *'  # Diariamente às 6h

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x, 20.x]

    steps:
      - name: 📥 Checkout do repositório
        uses: actions/checkout@v4

      - name: 🔧 Configuração do Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: 📦 Instalação das dependências
        run: npm ci

      - name: 🧪 Execução dos testes de API
        run: npm run test:report

      - name: 📊 Upload dos relatórios de teste
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: test-reports-node-${{ matrix.node-version }}
          path: cypress/reports/html/
          retention-days: 30

      - name: 📈 Publicação do resumo dos testes
        if: always()
        run: |
          echo "## 🧪 Resumo dos resultados dos testes" >> $GITHUB_STEP_SUMMARY
          echo "- **Versão do Node:** ${{ matrix.node-version }}" >> $GITHUB_STEP_SUMMARY
          echo "- **Situação dos testes:** $(if [ $? -eq 0 ]; then echo '✅ APROVADOS'; else echo '❌ REPROVADOS'; fi)" >> $GITHUB_STEP_SUMMARY
```

### Testes locais de CI/CD

```bash
# Simula um ambiente de CI
npm ci                    # Instalação limpa
npm run clean:reports     # Remove relatórios anteriores
npm run test:report       # Gera novos relatórios
npm run report:open       # Visualiza os resultados
```

## 📚 Documentação

- 📄 **[TEST_REPORT.md](./TEST_REPORT.md)** - Resultados e análises completas dos testes
- 📊 **[REPORTING.md](./REPORTING.md)** - Guia completo dos recursos de relatórios de testes
- 🏗️ **[cypress/support/](./cypress/support/)** - Documentação do Page Object Model e das funções utilitárias
- 📋 **[cypress/reports/html/](./cypress/reports/html/)** - Relatórios HTML interativos dos testes

## 🛠️ Tecnologias utilizadas

| Componente | Tecnologia | Versão |
|------------|------------|--------|
| **Framework de testes** | Cypress | 13.3.1 |
| **Ambiente de execução** | Node.js | 18.20.5+ |
| **Relatórios** | Mochawesome | 7.1.3 |
| **Arquitetura** | Page Object Model | Personalizada |
| **CI/CD** | GitHub Actions | Mais recente |

## 🤝 Contribuições

### Fluxo de desenvolvimento

1. **Faça um fork do repositório**
2. **Crie uma branch de recurso**

   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Faça suas alterações**
4. **Execute os testes e gere os relatórios**

   ```bash
   npm run test:report
   ```

5. **Faça o commit das alterações**

   ```bash
   git commit -m 'Add some amazing feature'
   ```

6. **Envie a branch**

   ```bash
   git push origin feature/amazing-feature
   ```

7. **Abra uma solicitação de pull**

### Padrões de código

- ✅ Siga o padrão Page Object Model
- ✅ Inclua cobertura abrangente de testes
- ✅ Inclua tratamento adequado de erros
- ✅ Atualize a documentação
- ✅ Garanta que todos os testes sejam aprovados

## 👨‍💻 Autor

**Aditya Dwi Cahyono**

- 🐙 GitHub: [@adityadwic](https://github.com/adityadwic)
- 📁 Repositório: [Cypress-API-Automation](https://github.com/adityadwic/Cypress-API-Automation)
- 🌐 Site: [automationexercise.com](https://automationexercise.com)

## 🔗 Links úteis

- 📖 [Documentação do Cypress](https://docs.cypress.io/)
- 🎯 [Site Automation Exercise](https://automationexercise.com/)
- 🌐 [Guia de testes de API com Cypress](https://docs.cypress.io/guides/guides/network-requests)
- 📊 [Documentação do Mochawesome](https://github.com/adamgruber/mochawesome)
- 🏗️ [Melhores práticas do Page Object Model](https://docs.cypress.io/guides/references/best-practices)

## 📊 Situação do projeto

| Métrica | Situação |
|---------|----------|
| **Testes** | ✅ 8/8 aprovados (100%) |
| **Cobertura** | ✅ Ambas as APIs cobertas |
| **Desempenho** | ✅ Tempo de resposta menor que 5 s |
| **Relatórios** | ✅ HTML + Markdown |
| **CI/CD** | ✅ GitHub Actions pronto |
| **Documentação** | ✅ Completa |

---

## 🚀 Comandos rápidos

```bash
# Clone e configure
git clone https://github.com/adityadwic/Cypress-API-Automation.git
cd Cypress-API-Automation
npm install

# Execute os testes com relatórios
npm run test:report

# Abra o relatório HTML
npm run report:open

# Visualize na interface do Cypress
npm run test:open
```

---

⭐ **Adicione uma estrela a este repositório se você o achar útil!**

🐛 **Encontrou um problema?** [Crie uma issue](https://github.com/adityadwic/Cypress-API-Automation/issues)

💡 **Tem sugestões?** [Inicie uma discussão](https://github.com/adityadwic/Cypress-API-Automation/discussions)

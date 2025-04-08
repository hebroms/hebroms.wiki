
## 📥 Instalação

### Pré-requisitos
- [Visual Studio Code](https://code.visualstudio.com/) (ou outra IDE)
- [Node.js](https://nodejs.org/) (v16 ou superior)

### Passo a Passo

1. **Instale os plugins recomendados no VSCode**:
   - [Cypress Helper](https://marketplace.visualstudio.com/items?itemName=Shelex.vscode-cy-helper)
   - [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
   - [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)

2. **Instale o Cypress**:
   ```bash
   npm install cypress --save-dev
   ```
Abra o Cypress:

   ```bash
npx cypress open
   ```
## 📂 Estrutura do Projeto (Padrão Cypress)

   ```bash
cypress/
├── e2e/               # Testes end-to-end
│   ├── specs/         # Arquivos de teste
│   └── support/       # Configurações e comandos
├── fixtures/          # Dados estáticos
├── plugins/           # Extensões do Cypress
└── videos/            # Gravações de execução (opcional)
   ```
## 🛠 Desenvolvendo Testes
1. Criando um Teste Básico

```bash
// cypress/e2e/specs/login.cy.js
describe('Teste de Login', () => {
  it('Deve fazer login com sucesso', () => {
    cy.visit('/login')
    cy.get('#username').type('usuario@exemplo.com')
    cy.get('#password').type('senha123')
    cy.get('#login-btn').click()
    cy.url().should('include', '/dashboard')
  })
})
```
2. Page Objects (Padrão Recomendado)

```bash
// cypress/support/pages/LoginPage.js
class LoginPage {
  visit() {
    cy.visit('/login')
  }

  fillEmail(email) {
    cy.get('#username').type(email)
  }

  fillPassword(password) {
    cy.get('#password').type(password)
  }

  submit() {
    cy.get('#login-btn').click()
  }
}

export default new LoginPage()
```
3. Usando Page Objects nos Testes

```bash
// cypress/e2e/specs/login.cy.js
import LoginPage from '../support/pages/LoginPage'

describe('Teste de Login com Page Objects', () => {
  it('Deve fazer login com sucesso', () => {
    LoginPage.visit()
    LoginPage.fillEmail('usuario@exemplo.com')
    LoginPage.fillPassword('senha123')
    LoginPage.submit()
    cy.url().should('include', '/dashboard')
  })
})
```
## ▶️ Execução
**Modo Interativo (GUI)**
```bash
npx cypress open
```
**Modo Headless (CI/CD)**
```bash
npx cypress run --spec "cypress/e2e/specs/login.cy.js"
```
Executando Todos os Testes
```bash
npx cypress run
```
## 🔍 Seletores e Boas Práticas
**Melhores Seletores**

```bash
// Prefira data-testid
cy.get('[data-testid="login-button"]')

// Ou roles acessíveis
cy.findByRole('button', { name: /login/i })
```
Comandos Customizados

```bash
// cypress/support/commands.js
Cypress.Commands.add('login', (email, password) => {
  cy.visit('/login')
  cy.get('#username').type(email)
  cy.get('#password').type(password)
  cy.get('#login-btn').click()
})

// Uso no teste
cy.login('usuario@exemplo.com', 'senha123')
```
## ✅ Boas Práticas
**Organização:**

 - Separe testes por funcionalidade

 - Use Page Objects para reutilização

**Seletores:**

 - Prefira data-testid sobre classes CSS

 - Evite seletores muito genéricos como div > button

**Asserções:**

```bash
// Ruim
cy.get('.success-message')

// Bom
cy.get('[data-testid="success-message"]')
  .should('be.visible')
  .and('contain', 'Login realizado')
```
**Dados:**

 - Use fixtures para dados mockados

 - Considere usar Faker.js para dados dinâmicos

## 📚 Recursos Úteis
[Documentação Oficial do Cypress](https://docs.cypress.io/)

[Best Practices do Cypress](https://docs.cypress.io/guides/references/best-practices)

[Testing Library para Cypress](https://testing-library.com/docs/cypress-testing-library/intro)
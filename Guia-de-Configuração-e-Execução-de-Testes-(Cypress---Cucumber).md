## 📥 Instalação

### Pré-requisitos
- [Visual Studio Code](https://code.visualstudio.com/) (ou outra IDE)
- [Node.js](https://nodejs.org/) (v16 ou superior)

### Passo a Passo

1. **Instale os plugins recomendados no VSCode**:
   - [Cucumber (Gherkin) Full Support](https://marketplace.visualstudio.com/items?itemName=alexkrechik.cucumberautocomplete)
   - [CodeTogether](https://marketplace.visualstudio.com/items?itemName=genuitecllc.codetogether)
   - [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
   - [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)

2. **Clone o repositório**:
   ```bash
   git clone <url-do-repositorio>
   ```
3. **Instale as dependências:**
   ```bash
   npm install
   ```
4. **Habilite formatação automática:**

   - Acesse: File > Preferences > Settings (ou Ctrl + ,)
   - Busque por "Format on Save" e marque a opção

## 📂 Estrutura do Projeto
```bash
projeto/
├── config/          # Configurações por ambiente
├── integration/     # Features e steps
│   ├── common/      # Steps compartilhados
│   └── features/    # Arquivos .feature
├── plugins/         # Plugins do Cypress
└── support/
    ├── components/  # Componentes reutilizáveis
    ├── elements/    # Mapeamento de elementos
    ├── factory/     # Dados de teste
    ├── fixture/     # Dados mockados
    ├── pages/       # Page Objects
    └── utils/       # Funções auxiliares
   ```
## 🛠 Desenvolvendo Testes
1. **Criando uma Feature**
```bash
# integration/features/login.feature
Feature: Login

  Scenario: Login válido
    Given Eu estou na página de login
    When Preencho credenciais válidas
    Then Devo ver o dashboard
```
2. **Implementando Steps**

```bash
// integration/features/login/login.steps.js
import { Given, When, Then } from '@badeball/cypress-cucumber-preprocessor';

Given('Eu estou na página de login', () => {
  cy.visit('/login');
});

When('Preencho credenciais válidas', () => {
  cy.get('#email').type('user@example.com');
  cy.get('#password').type('senha123');
  cy.get('#login-btn').click();
});
```
3. **Page Objects (Exemplo)**
```bash
// support/pages/LoginPage.js
class LoginPage {
  visit() {
    cy.visit('/login');
  }

  fillCredentials(email, password) {
    cy.get('#email').type(email);
    cy.get('#password').type(password);
  }
}

export default new LoginPage();
```
## ▶️ Execução
### Modo Interativo
```bash
npx cypress open
```
### Modo Headless (CI)
```bash
npx cypress run --spec "cypress/integration/features/login.feature"
```

## 🔍 Localizando Elementos
Método | Exemplo | Quando Usar
-- | -- | --
Por ID | cy.get('#username') | IDs únicos
Por Data Attribute | cy.get('[data-test="btn"]') | Melhor prática
Por Texto | cy.contains('Login') | Textos estáveis


## ✅ Boas Práticas
 - Use data-testid para seletores
 - Mantenha testes independentes
 - Use factories para dados de teste
 - Adicione hooks para pré-condições

## 📚 Recursos
[Documentação Cypress](https://docs.cypress.io/)

[Cypress Cucumber Plugin](https://github.com/badeball/cypress-cucumber-preprocessor)
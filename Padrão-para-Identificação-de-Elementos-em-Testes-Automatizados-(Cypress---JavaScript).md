## 1. Introdução
Este documento estabelece um padrão para identificação de elementos front-end visando:
- ✅ Facilitação da automação com Cypress + JavaScript
- 🛠 Melhoria na manutenibilidade dos testes
- 📚 Aumento da legibilidade e confiabilidade
- 🔄 Compatibilidade com Page Objects

## 2. Diretrizes Gerais
| Princípio | Descrição |
|-----------|-----------|
| **Identificação única** | Todos os elementos devem ter atributos dedicados à automação |
| **Independência de implementação** | Evitar dependência de classes CSS ou IDs dinâmicos |
| **Nomeclatura intuitiva** | Nomes devem descrever a função do elemento |
| **Consistência** | Padrão aplicável em toda a aplicação |

## 3. Padrão de Identificação
### 3.1 Atributo Recomendado
```html
<!-- Padrão recomendado -->
<button data-testid="button-submit">Enviar</button>
<input data-testid="input-email" type="email" />
<div data-testid="modal-confirmation">...</div>
```

### 3.2 Convenções de Nomeclatura
Tipo | Padrão | Exemplos
-- | -- | --
Elementos básicos | tipo-função | button-submit, input-email
Componentes | componente-tipo | modal-confirm, dropdown-menu
Listas | lista-item-posição | user-list-item-1, product-item-3

### 3.3 Componentes Dinâmicos
```html
<!-- Opção 1: Posição na lista -->
<li data-testid="user-item-1">Usuário A</li>
<li data-testid="user-item-2">Usuário B</li>

<!-- Opção 2: ID do registro -->
<li data-testid="user-item-${id}">Usuário Dinâmico</li>
```
Run HTML
## 4. Implementação Técnica
### 4.1 Estrutura de Arquivos
```bash
cypress/
├── support/
│   ├── pages/
│   │   ├── LoginPage/
│   │   │   ├── elements.ts
│   │   │   └── index.ts
```
### 4.2 Exemplo de elements.ts
```typescript
// Centralização de seletores
export const LoginElements = {
  emailInput: '[data-testid="input-email"]',
  passwordInput: '[data-testid="input-password"]',
  submitButton: '[data-testid="button-submit"]',
  errorMessage: '[data-testid="text-error"]'
};
```
### 4.3 Exemplo de Page Object
```typescript
import { LoginElements } from './elements';

class LoginPage {
  // Element Getters
  email = () => cy.get(LoginElements.emailInput);
  password = () => cy.get(LoginElements.passwordInput);
  
  // Actions
  login(email: string, password: string) {
    this.email().type(email);
    this.password().type(password);
    cy.get(LoginElements.submitButton).click();
  }
}

export default new LoginPage();
```
## 5. Vantagens da Padronização
Benefício | Impacto
-- | --
Manutenção simplificada | Atualizações centralizadas em um único arquivo
Redução de falhas | Menos quebras por mudanças no DOM
Colaboração eficiente | Alinhamento claro entre Devs e QAs
Reutilização | Componentes compartilháveis entre testes

## 6. Melhores Práticas
Evitar:

```javascript
// Frágil (depende de classe CSS)
cy.get('.btn-primary')

// Complexo (depende de hierarquia)
cy.get('div > form > button')
```
Preferir:

```javascript
// Robusto (usa atributo dedicado)
cy.get('[data-testid="button-submit"]')

// Semântico (Testing Library)
cy.findByRole('button', { name: /submit/i })
```
## 7. Conclusão
Esta padronização oferece:

* 🏗 Estrutura sólida para automação

* 🔍 Fácil localização de elementos

* 🔄 Alta capacidade de manutenção

* 🤝 Alinhamento entre times
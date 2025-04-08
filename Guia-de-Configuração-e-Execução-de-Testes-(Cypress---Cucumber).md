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









































































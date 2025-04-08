# Padrão para Documentação de Casos de Teste

## 1. Introdução
Este documento estabelece o padrão para:
- 📝 Criação de casos de teste
- ▶️ Execução de testes
- 🔍 Rastreamento de resultados

**Objetivos**:
- Garantir documentação clara e organizada
- Facilitar colaboração entre times
- Melhorar rastreabilidade dos testes

## 2. Estrutura do Caso de Teste

### 2.1 Campos Obrigatórios

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Módulo** | Área/funcionalidade testada | `Login`, `Checkout` |
| **Título** | Nome descritivo do caso | `Login com credenciais válidas` |
| **Pré-condições** | Requisitos para execução | `Usuário cadastrado ativo` |
| **Status** | Estado atual | `Não iniciado`, `Falhou` |
| **Tipo** | Manual/Automatizado | `Automatizado` |
| **Responsável** | Executor do teste | `QA João` |

### 2.2 Template Completo
**Módulo**: [Nome do módulo]  
**Título**: [Descrição objetiva]  
**Pré-condições**:  
- [Condição 1]  
- [Condição 2]  

**Descrição (BDD)**:  

```gherkin
Given [Contexto inicial]
When [Ação executada]
Then [Resultado esperado]
```

**Status**: [Não iniciado/Em execução/Passou/Falhou/Bloqueado]  
**Tipo**: [Manual/Automatizado]  
**Responsável**: [Nome do executor]  
**Observações**:  
- [Notas relevantes]  
## 3. Exemplo Prático
### 3.1 Caso de Teste Válido

**Módulo**: Autenticação  
**Título**: Login com credenciais válidas  

**Pré-condições**:  
- Usuário cadastrado no sistema  
- Serviço de autenticação online  

**Descrição (BDD)**:  
```gherkin
Given Acesso à página de login
When Preencho email válido
And Preencho senha correta
And Clico no botão "Entrar"
Then Sou redirecionado para o dashboard
```

**Status**: Passou  
**Tipo**: Automatizado  
**Responsável**: QA Maria  
**Observações**:  
- Teste executado na versão 2.1.0  
### 3.2 Caso com Falha

**Módulo**: Pagamentos  
**Título**: Validação de cartão expirado  

**Pré-condições**:  
- Usuário logado  
- Carrinho com itens  

**Descrição (BDD)**:  
```gherkin
Given Estou na página de checkout
When Insiro cartão com validade expirada
And Clico em "Finalizar compra"
Then Vejo mensagem "Cartão expirado"
```
**Status**: Falhou  
**Tipo**: Manual  
**Responsável**: QA Carlos  
**Observações**:  
- Mensagem exibida difere do esperado  
- Bug reportado #JIRA-123  
## 4. Boas Práticas
### 4.1 Para Escrita de Casos
✅ **Títulos objetivos:**

* `"Cadastro com CPF inválido"` (bom)

* `"Testar campo CPF"` (ruim)

✅ **Pré-condições específicas:**

* `"Usuário com perfil Admin"` (bom)

* `"Configuração padrão"` (ruim)

✅ **Steps atomizados:**

```gherkin
When Preencho campo "Nome" com "João"  # Bom
When Preencho formulário               # Ruim
```
### 4.2 Para Execução
* Atualizar status imediatamente após execução

* Registrar evidências (prints, logs)

* Documentar blocos com detalhes do ambiente

## 5. Fluxo de Trabalho Recomendado

```mermaid
graph TD
    A[Criação do caso] --> B[Revisão pelo time]
    B --> C[Priorização]
    C --> D[Execução]
    D --> E{Passou?}
    E -->|Sim| F[Relatório]
    E -->|Não| G[Reportar bug]
    G --> H[Re-testar após correção]
```
## 6. Ferramentas Recomendadas

Finalidade | Ferramenta
-- | --
Gerenciamento | JIRA, TestRail
Automação | Cypress, Selenium
Colaboração | Confluence, Notion

## 7. Conclusão
Esta padronização garante:

* 🗂 Organização consistente

* 🔄 Fácil manutenção

* 👥 Alinhamento da equipe

* 📊 Melhor análise de resultados
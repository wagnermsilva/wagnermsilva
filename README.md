<h1 align="center">Wagner de Melo</h1>

<p align="center">
  <b>Analista de Qualidade de Software Sênior</b><br>
  Engenharia de Qualidade · Automação E2E · Performance · IA aplicada à qualidade<br>
  Pernambuco, Brasil · mais de 7 anos em testes de software
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/wagnermelos/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
</p>

---

## Sobre

Trabalho com qualidade de software de ponta a ponta: do entendimento do requisito ao teste automatizado que roda no pipeline. Não me limito a executar testes. Analiso risco, investigo a causa de falhas, automatizo o que se repete e deixo evidência do que foi validado.

Uso inteligência artificial como ferramenta de engenharia de qualidade. Construo skills e automações com **Claude Code** para padronizar a escrita de testes, gerar evidências e relatórios de execução e reduzir trabalho repetitivo. O foco é a solução técnica e o resultado dela, não a ferramenta.

Pós-graduado em **Inteligência Artificial** e em **Gestão da Qualidade de Software**.

## Como a qualidade acontece no meu trabalho

```mermaid
flowchart TD
    A[Requisito ou tela] --> B[Explorar o ambiente real]
    B --> C[Mapear cenários e riscos]
    C --> D[Automatizar o que se repete]
    D --> E[Executar até ficar estável]
    E --> F[Evidência por passo]
    F --> G[Relatório com o que passou, o que falhou e o que ficou pendente]
    G --> H[Achados para o time]
    H -.->|regressão| D
```

Dois princípios guiam esse fluxo: seletor só entra depois de visto no ambiente real, e o que não foi validado aparece no relatório como pendente.

## Investigação de uma falha

```mermaid
flowchart TD
    A[Teste falhou] --> B{Falha do teste ou do sistema?}
    B -->|Seletor, tempo, dado| C[Corrigir o teste e rodar de novo]
    B -->|Comportamento do sistema| D[Reproduzir manualmente]
    D --> E[Registrar passos, esperado, obtido e evidência]
    E --> F{O que o requisito diz?}
    F -->|Contraria| G[Bug]
    F -->|Não está claro| H[Dúvida para o time]
    F -->|Está de acordo| I[Comportamento esperado]
```

## IA no ciclo de teste

```mermaid
flowchart LR
    S[Skill com o padrão do projeto] --> C[Claude Code escreve o teste]
    C --> R[Execução real]
    R --> V{Verde?}
    V -->|Não| X[Ajuste por causa raiz]
    X --> R
    V -->|Sim| E[Evidências e relatório]
    E --> H[Revisão humana antes de entrar no projeto]
```

A IA acelera a escrita e a repetição. A decisão sobre o que testar, o que é bug e o que entra no projeto continua sendo minha.

---

## Competências

### Inteligência artificial aplicada à qualidade
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=anthropic&logoColor=white)
Claude e Claude Code · skills · automação assistida por IA · engenharia de prompts · geração de evidências e relatórios

### Automação de testes
![Cypress](https://img.shields.io/badge/Cypress-17202C?style=flat&logo=cypress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
Cypress · Page Object · `cy.session` · BDD e Gherkin · evidência por passo

### Testes de API e backend
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
REST · Postman · Swagger · SoapUI · validação de integrações

### Performance e CI/CD
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat&logo=k6&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
k6 (smoke, carga, estresse, pico e resistência) · GitHub Actions · Bitbucket Pipelines

### Dados e monitoramento
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
SQL · Oracle · MongoDB · Grafana · Metabase · Amplitude (uso profissional, sem projeto público)

### Engenharia e estratégia de qualidade
Planejamento de testes · análise de riscos · testes exploratórios · regressão · E2E · gestão de defeitos · documentação · Scrum e Kanban · Jira, Azure DevOps, Xray e Zephyr

---

## Projetos

| Projeto | Problema que resolve | Como funciona | Validação |
|---|---|---|---|
| [qarena-cypress-framework](https://github.com/wagnermsilva/qarena-cypress-framework) | Mostrar um framework E2E organizado, em vez de scripts soltos | Page Object em classes, `cy.session`, massa de dados gerada e evidência por passo, contra o ambiente público [QARENA](https://qarenaqa.vercel.app/) | Executado localmente: 12 de 16 cenários passam; 4 falham de propósito, porque o ambiente contraria os requisitos que o próprio QARENA publica. O CI roda o spec Home |
| [claude-code-skill-cypress-e2e](https://github.com/wagnermsilva/claude-code-skill-cypress-e2e) | Cada pedido de teste ao Claude Code sair num estilo diferente | Skill com o fluxo do projeto e templates de Page Object, spec e evidência | Templates validados por sintaxe; a skill ainda não foi medida com avaliações automatizadas |
| [k6-performance-profiles](https://github.com/wagnermsilva/k6-performance-profiles) | Testar performance sem apontar carga para ambiente de terceiros | Cinco perfis de carga, jornada de compra e trava de segurança contra alvo remoto, com API fictícia local | Executado localmente: smoke completo; carga, estresse, pico e resistência em escala reduzida |
| [Repositório de Testes QARENA](https://claude.ai/artifact/MSsE6AomPoB8DPCmq8atXA) | Cenários e evidências espalhados | Página interativa com cenários, evidências e achados, em modo claro e escuro | 16 cenários e 4 achados da execução de 16/12/2026 |
| [evidence-report-generator](https://github.com/wagnermsilva/evidence-report-generator) | Evidências por passo espalhadas em pastas de prints | Lê a pasta `Área / Cenário / NN - passo.png` e um JSON de resultados e gera um relatório HTML com resumo, filtro e tema claro e escuro, sem dependências | Executado em 16/12/2026 sobre 11 cenários e 14 prints do framework QARENA (7 passaram, 4 falharam), com os caminhos de erro testados; sem testes automatizados |


## Como trabalho

- Cada cenário é um teste executável, com evidência do que foi validado.
- Dado de teste é fictício e gerado na execução.
- O que não foi validado é dito como tal, sem inflar resultado.

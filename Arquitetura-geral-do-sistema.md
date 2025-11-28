# Arquitetura Geral do Sistema

Aqui vou explicar como o GitPersona está organizado por dentro. A ideia foi manter as coisas separadas e organizadas, para facilitar tanto o entendimento quanto futuras modificações.

## Visão Geral

O projeto usa uma **arquitetura em camadas**, que é basicamente uma forma de organizar o código onde cada "andar" tem sua responsabilidade específica e não se mistura com os outros.

### Informações Principais

- **Padrão Arquitetural**: Arquitetura em Camadas
- **Fluxo Principal**: Nome de usuário → Busca na API → Processamento → Classificação → Geração do SVG → Entrega
- **Tecnologias Externas**: GitHub API (REST e GraphQL), Axios para requisições HTTP, Express para o servidor web

## As Camadas do Sistema

Dividi o sistema em 4 camadas principais. Cada uma cuida de uma parte específica:

| Camada | Arquivos | O que faz |
|--------|----------|-----------|
| **Interface** | `index.ts`, `server.ts`, `action.ts` | Portas de entrada do sistema (CLI, servidor web, GitHub Action) |
| **Negócio** | `AnalisadorPersona`, `GeradorCard` | Onde fica a lógica principal de análise e criação dos cards |
| **Serviços** | `ServicoGitHub` | Conversa com a API do GitHub e busca os dados |
| **Dados** | `types/`, `config/` | Define as estruturas de dados e configurações fixas |

## Organização dos Arquivos

```
src/
├── index.ts              # Linha de comando (CLI)
├── server.ts             # Servidor web
├── action.ts             # GitHub Action
├── analyzer/
│   └── persona.analyzer.ts    # Analisa e classifica o usuário
├── generator/
│   └── card.generator.ts      # Cria os cards SVG
├── services/
│   └── github.service.ts      # Busca dados no GitHub
├── types/
│   └── index.ts              # Tipos e interfaces TypeScript
└── config/
    └── personas.ts           # Configuração das personas
```

## Por que essa organização?

### Separação Clara

Cada arquivo tem um propósito bem definido. Se preciso mexer na forma como busco dados do GitHub, sei que vou no `github.service.ts`. Se quero mudar como classifico as personas, vou no `persona.analyzer.ts`.

### Facilita Mudanças

Digamos que eu queira trocar o GitHub por outra plataforma (GitLab, por exemplo). Teoricamente, só precisaria mexer na camada de Serviços, mantendo todo o resto igual.

### Testabilidade

Com as responsabilidades bem separadas, fica mais fácil testar cada parte individualmente. Posso testar a lógica de classificação sem precisar fazer requisições reais para o GitHub.

## Fluxo Básico

Quando alguém usa o GitPersona, o caminho que a informação percorre é:

```
1. Usuário fornece um nome de usuário do GitHub
   ↓
2. ServicoGitHub busca os dados na API
   ↓
3. AnalisadorPersona processa e classifica
   ↓
4. GeradorCard cria o SVG visual
   ↓
5. Resultado é entregue (arquivo, HTTP response, etc)
```

Simples e direto. Cada etapa depende da anterior, mas não precisa saber os detalhes internos de como ela funciona.

## Pontos de Entrada

O sistema pode ser usado de 3 formas diferentes:

### 1. Linha de Comando (CLI)

```bash
npm run analyze -- torvalds
```

Usa o `index.ts` como entrada. Ideal para rodar localmente ou em scripts.

### 2. Servidor Web

```bash
npm run server
```

Sobe um servidor Express que responde em `http://localhost:3000/:username`. Bom para usar em produção ou embedar em sites.

### 3. GitHub Action

Configurado via workflow YAML. Roda automaticamente quando triggered e salva o resultado no repositório.

---

Essa arquitetura funcionou bem para o tamanho atual do projeto. É simples o suficiente para não complicar, mas organizada o suficiente para crescer se necessário.

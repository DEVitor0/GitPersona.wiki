# Módulo Services (Serviços)

Este módulo faz a ponte entre o nosso código e o mundo externo. Toda comunicação com a API do GitHub passa por aqui.

## Arquivo Principal

`src/services/github.service.ts`

## Classe Principal: ServicoGitHub

### Responsabilidades

- Fazer requisições para a API REST do GitHub
- Fazer queries GraphQL quando necessário
- Gerenciar autenticação (token opcional)
- Implementar fallbacks quando algo falha
- Otimizar chamadas com paralelização

### Configuração Inicial

No construtor, configuro a URL base e os headers de autenticação:

```typescript
constructor() {
  this.urlBase = 'https://api.github.com';
  const token = process.env.GITHUB_TOKEN;
  this.headers = token ? { Authorization: `token ${token}` } : {};
}
```

**Importante**: O token é opcional mas **muito recomendado**. Sem ele, você fica limitado a 60 requisições por hora. Com token, sobe para 5000 requisições por hora.

## Métodos da API REST

### Dados do Usuário

| Método | Endpoint | Retorna | Descrição |
|--------|----------|---------|-----------|
| `obterDadosUsuario()` | `/users/:username` | `DadosGitHub` | Busca perfil, repos e eventos de uma vez |
| | `/users/:username/repos` | | Lista de repositórios (máximo 100) |
| | `/users/:username/events/public` | | Eventos públicos recentes (máximo 100) |

Este método faz 3 requisições em paralelo e junta tudo em um único objeto.

### Contadores

| Método | Endpoint | Retorna | Descrição |
|--------|----------|---------|-----------|
| `contarIssuesCriadas()` | `/search/issues` | número | Total de issues que o usuário criou |
| `obterTotalCommits()` | `/search/commits` | número | Total de commits do usuário |

**Nota**: A Search API tem rate limit mais restritivo (10/min sem token, 30/min com token).

### Verificações DevOps

Estes métodos checam a presença de arquivos específicos:

| Método | O que verifica | Retorna |
|--------|----------------|---------|
| `temGitHubActions()` | Diretório `.github/workflows/` | boolean |
| `temDockerfile()` | Arquivo `Dockerfile` na raiz | boolean |
| `temTerraform()` | Arquivo `main.tf` | boolean |
| `temAnsible()` | Arquivo `playbook.yml` | boolean |
| `temScriptsAutomacao()` | Diretório `scripts/` com arquivos `.sh`, `.py`, `.js` | boolean |

**Otimização**: Todos retornam `false` em caso de erro (404, etc) sem lançar exceção. Assim não quebra se um repositório não tiver o arquivo.

## Métodos da API GraphQL

### Contribuições Detalhadas

Este é o método mais complexo. Uso GraphQL porque a REST API limita eventos a apenas os últimos 100, o que não é suficiente para calcular streaks precisos.

```typescript
async obterContribuicoesDetalhadas(nomeUsuario: string): Promise<{
  dias: string[];
  sequenciaAtual: number;
  maiorSequencia: number;
}>
```

**Como funciona**:

1. Busco quando a conta foi criada
2. Itero ano por ano desde a criação até hoje
3. Para cada ano, faço uma query GraphQL pegando o calendário de contribuições
4. Junto todos os dias em um array
5. Calculo as streaks percorrendo as datas

**Trade-off**: Uma conta de 10 anos = 10 requisições GraphQL. É mais lento, mas necessário para dados completos.

### Cálculo de Streaks

Depois de ter todas as datas, calculo duas coisas:

**Maior Sequência**: A maior sequência de dias consecutivos de toda a história

**Sequência Atual**: A sequência que está ativa hoje (ou ontem)

```typescript
// Simplificando a lógica
for (let i = 1; i < datas.length; i++) {
  const diferenca = calcularDiferencaDias(datas[i-1], datas[i]);
  
  if (diferenca === 1) {
    sequenciaAtual++;
  } else {
    // Quebrou a sequência
    if (sequenciaAtual > maiorSequencia) {
      maiorSequencia = sequenciaAtual;
    }
    sequenciaAtual = 1;
  }
}

// Verifica se a sequência ainda está ativa
if (ultimaData === hoje || ultimaData === ontem) {
  // Streak continua
} else {
  sequenciaAtual = 0; // Quebrou
}
```

## Otimizações Implementadas

### 1. Verificações Paralelas

Quando preciso verificar ferramentas DevOps em vários repos:

**Antes** (sequencial):
```
Repo 1: Actions → Docker → Scripts (600ms)
Repo 2: Actions → Docker → Scripts (600ms)
...
Repo 10: Actions → Docker → Scripts (600ms)
Total: 6 segundos
```

**Depois** (paralelo):
```typescript
const verificacoes = repos.map(async (repo) => {
  const [hasActions, hasDocker, hasScripts] = await Promise.all([
    this.temGitHubActions(usuario, repo.name),
    this.temDockerfile(usuario, repo.name),
    this.temScriptsAutomacao(usuario, repo.name)
  ]);
  return { hasActions, hasDocker, hasScripts };
});

const resultados = await Promise.all(verificacoes);
```

**Resultado**: Aproximadamente 2 segundos (redução de 67%)

### 2. Limitação de Repositórios

A API retorna até 100 repos, mas verificar DevOps em todos seria lento. Só verifico os 10 mais recentes:

```typescript
const reposParaVerificar = dados.repositorios.slice(0, 10);
```

**Motivo**: Repos mais antigos raramente têm ferramentas modernas como GitHub Actions. Os recentes são mais relevantes.

### 3. Fallbacks Silenciosos

Quando uma requisição falha, retorno valores padrão ao invés de quebrar:

```typescript
async contarIssuesCriadas(nomeUsuario: string): Promise<number> {
  try {
    const resposta = await axios.get(/* ... */);
    return resposta.data.total_count;
  } catch {
    return 0; // Fallback
  }
}
```

Isso faz o sistema ser mais resiliente. Se a Search API estiver fora do ar, a análise continua, só não vai ter esse dado específico.

### 4. GraphQL com Fallback para REST

Se o GraphQL falhar (falta de token, erro na query, etc), tento buscar contribuições pela REST API:

```typescript
async obterContribuicoesDetalhadas(nomeUsuario: string) {
  try {
    // Tenta GraphQL (dados completos)
    return await this.buscarViaGraphQL(nomeUsuario);
  } catch (erro) {
    // Fallback para REST (limitado mas funciona)
    console.error('GraphQL falhou, usando REST');
    return await this.buscarViaREST(nomeUsuario);
  }
}
```

## Tratamento de Erros

Organizo os erros por tipo:

### 404 - Não Encontrado

```typescript
if (erro.response?.status === 404) {
  throw new Error(`Usuário '${nomeUsuario}' não encontrado no GitHub`);
}
```

Jogo para cima porque é erro irrecuperável. O usuário não existe mesmo.

### 403 - Rate Limit

```typescript
if (erro.response?.status === 403) {
  throw new Error('Rate limit excedido. Configure um token no .env');
}
```

Também jogo para cima. Sem rate limit, não tem como continuar.

### Outros Erros

```typescript
catch (erro: any) {
  console.error('Erro inesperado:', erro.message);
  return valorPadrao; // Tenta continuar
}
```

Erros de rede, timeout, etc, eu logo e retorno valor padrão. A análise pode continuar com dados parciais.

---

Este módulo é crítico para o funcionamento do sistema. Se a API do GitHub mudar alguma coisa, é aqui que vou precisar mexer primeiro.

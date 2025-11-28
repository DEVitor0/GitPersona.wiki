# Padrões de Design Utilizados

Durante o desenvolvimento, acabei usando alguns padrões de design conhecidos. Não foi nada planejado desde o início, mas conforme o código foi crescendo, naturalmente fui organizando de formas que depois percebi que eram padrões clássicos.

## 1. Service Pattern

**Onde está**: `ServicoGitHub`

**O que é**: Basicamente, criei uma classe única que cuida de toda a comunicação com o GitHub. Em vez de espalhar chamadas de API por todo o código, centralizei tudo em um só lugar.

**Por que fiz assim**:
- Fica mais fácil de manter. Se a API do GitHub mudar, só preciso atualizar um arquivo.
- Posso facilmente mockar o serviço inteiro para testes, sem fazer requisições reais.
- Esconde os detalhes chatos de autenticação, headers e tratamento de erro.

**Exemplo do código**:
```typescript
class ServicoGitHub {
  async obterDadosUsuario(nomeUsuario: string): Promise<DadosGitHub>
  async contarIssuesCriadas(nomeUsuario: string): Promise<number>
  async temGitHubActions(nomeUsuario: string, nomeRepo: string): Promise<boolean>
}
```

## 2. Strategy Pattern

**Onde está**: `GeradorCard.obterCaracteristicas()`

**O que é**: Dependendo do tipo de persona, mostro métricas diferentes no card. Um Explorador mostra linguagens e diversidade, um DevOps mostra ferramentas de automação.

**Por que fiz assim**:
- Cada persona tem suas características únicas de forma isolada.
- Se eu criar uma nova persona, só preciso adicionar mais um caso.
- O código fica organizado por tipo, não vira um monte de if-else espalhado.

**Exemplo do código**:
```typescript
private obterCaracteristicas(tipoPersona: TipoPersona, stats: EstatisticasAnalisadas) {
  switch (tipoPersona) {
    case TipoPersona.EXPLORADOR:
      return [/* características específicas do explorador */];
    case TipoPersona.PROGRAMADOR_VIGOROSO:
      return [/* características do programador vigoroso */];
    // ... outros casos
  }
}
```

## 3. Factory Pattern

**Onde está**: `GeradorCard.gerarSVG()`

**O que é**: Gero SVGs dinamicamente baseado nos dados que recebo. É como uma fábrica que cria objetos personalizados sob demanda.

**Por que fiz assim**:
- Cada card é único, com dados diferentes.
- Não preciso ter templates pré-prontos, crio tudo programaticamente.
- Flexível para adicionar novos elementos visuais no futuro.

**Como funciona**:
```typescript
async gerarSVG(resultado: ResultadoPersona): Promise<string> {
  // Pega os dados do resultado e monta o SVG dinamicamente
  // Retorna uma string pronta para ser usada
}
```

## 4. Singleton Pattern

**Onde está**: Cache do servidor (`server.ts`)

**O que é**: Uso um Map compartilhado entre todas as requisições para guardar cards já gerados.

**Por que fiz assim**:
- Evita ficar fazendo a mesma análise várias vezes seguidas.
- Um único cache serve todas as requisições do servidor.
- Simples de implementar e efetivo para o caso de uso.

**Exemplo do código**:
```typescript
const cache = new Map<string, { svg: string; timestamp: number }>();
const DURACAO_CACHE = 3600000; // 1 hora
```

**Limitação conhecida**: Se o servidor reiniciar, perde o cache. Para produção seria melhor usar Redis, mas para o escopo atual está ok.

## 5. Dependency Injection

**Onde está**: `AnalisadorPersona`

**O que é**: Ao invés de criar o `ServicoGitHub` diretamente dentro do analisador, injeto ele no construtor.

**Por que fiz assim**:
- Facilita testes (posso injetar um mock).
- Deixa as dependências explícitas e visíveis.
- Se eu quiser trocar a implementação do serviço, é só passar outra classe.

**Exemplo do código**:
```typescript
class AnalisadorPersona {
  private servicoGitHub: ServicoGitHub;
  
  constructor() {
    this.servicoGitHub = new ServicoGitHub();
  }
}
```

**Nota**: Tecnicamente não é injeção pura porque instancio dentro do construtor, mas a ideia está lá. Se evoluir para testes mais complexos, posso facilmente aceitar o serviço como parâmetro.

---

## Padrões que NÃO usei (e por quê)

### Observer Pattern

Pensei em usar para notificar sobre progresso da análise, mas achei over-engineering para o caso. A análise é rápida (4-12 segundos) e não precisa de updates incrementais.

### Repository Pattern

Não tem persistência de dados além do cache temporário. Se tivesse banco de dados, faria sentido. Como só consulto APIs externas, o Service Pattern resolve.

### Command Pattern

Seria útil se tivesse histórico de operações ou undo/redo. Mas cada análise é independente e não precisa disso.

---

Esses padrões surgiram naturalmente conforme resolvia os problemas reais do projeto. Não forcei nada só para "usar padrões", mas quando percebi que estava seguindo um padrão conhecido, documentei para deixar claro.

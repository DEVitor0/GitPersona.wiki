# Decisões de Implementação

Aqui vou explicar as escolhas técnicas mais importantes que fiz durante o desenvolvimento. Para cada uma, mostro qual era o problema, as alternativas que considerei e por que escolhi determinada solução.

## 1. Estrutura de Cache

### Problema

Analisar um perfil demora entre 4-12 segundos por causa das requisições para o GitHub. Se várias pessoas acessarem o mesmo perfil seguidas vezes, ficaria fazendo análise repetida desnecessariamente.

### Solução Escolhida

```typescript
const cache = new Map<string, { svg: string; timestamp: number }>();
const DURACAO_CACHE = 3600000; // 1 hora
```

Um Map simples do JavaScript armazenando o SVG e quando foi gerado.

### Alternativas Consideradas

**Objeto JavaScript Simples**
- Mais leve em memória
- Mas sem métodos úteis como `.has()`, `.delete()`
- Descartei porque Map é mais conveniente

**Redis**
- Performance excelente
- Cache persistente entre reinicializações
- Mas adiciona uma dependência externa pesada
- Para o escopo atual, é over-engineering

**LRU Cache (biblioteca)**
- Gerencia memória automaticamente removendo itens antigos
- Mas adiciona complexidade desnecessária
- TTL simples resolve o meu caso

### Trade-offs Aceitos

✅ **Vantagens**:
- Simplicidade total, sem dependências
- Performance O(1) para get e set
- Já vem com o Node.js

⚠️ **Desvantagens**:
- Cache perdido quando servidor reinicia
- Não tem limite automático de tamanho (pode crescer infinito)
- Não funciona com múltiplas instâncias do servidor

### Decisão Final

Map é suficiente para MVP. Se o projeto crescer e precisar de cache distribuído, aí sim vou para Redis. Por enquanto, simples é melhor.

## 2. Sistema de Pontuação

### Problema

Como classificar objetivamente um desenvolvedor em uma das 5 personas? Não posso usar "achismo", precisa ser algo consistente e ajustável.

### Solução Escolhida

Sistema de pontuação acumulativa onde cada métrica adiciona pontos específicos:

```typescript
const pontuacoes: Record<TipoPersona, number> = {
  EXPLORADOR: 0,
  PROGRAMADOR_VIGOROSO: 0,
  BUG_HUNTER: 0,
  DEVOPS: 0,
  ESTUDANTE: 0
};

// Aplicar regras
if (stats.totalCommits > 1000) {
  pontuacoes.PROGRAMADOR_VIGOROSO += 40;
}
// ... mais regras

// Pegar o maior
return Object.keys(pontuacoes).reduce((a, b) => 
  pontuacoes[a] > pontuacoes[b] ? a : b
);
```

### Alternativas Consideradas

**Machine Learning**
- Treinar um modelo com dados rotulados
- Precisão potencialmente melhor
- Mas:
  - Precisa de dataset de treinamento (não tenho)
  - Over-engineering para 5 categorias simples
  - Difícil de ajustar e explicar

**Árvore de Decisão Hard-coded**
- If-else encadeados tipo "se tem mais de X commits E menos de Y linguagens, então..."
- Simples de entender
- Mas:
  - Vira um código imenso e confuso
  - Difícil de manter quando quiser ajustar critérios
  - Não permite combinações graduais

**Sistema de Pesos**
- Multiplicar cada métrica por um peso e somar
- Exemplo: `score = commits * 0.3 + repos * 0.2 + ...`
- Funciona bem
- Mas:
  - Menos transparente (por que 0.3 e não 0.4?)
  - Difícil ver impacto individual de cada critério

### Por que Pontuação Funciona Melhor

- **Transparente**: Cada regra está explícita no código
- **Ajustável**: Mudei os valores várias vezes até ficar bom
- **Extensível**: Adicionar nova persona é só criar novas regras
- **Compreensível**: Qualquer pessoa pode ler e entender

### Trade-offs Aceitos

✅ Fácil de ajustar empiricamente
✅ Regras claras e auditáveis
✅ Permite múltiplos critérios por persona

⚠️ Valores "mágicos" hardcoded no código
⚠️ Requer calibração manual

**Possível melhoria futura**: Mover os valores para um arquivo JSON de configuração.

## 3. Paralelização de Verificações

### Problema Original

Verificar ferramentas DevOps em 10 repositórios:
- GitHub Actions: 10 requisições
- Dockerfile: 10 requisições  
- Scripts: 10 requisições
- **Total**: 30 requisições sequenciais = aproximadamente 6 segundos

### Solução Otimizada

```typescript
const reposParaVerificar = dados.repositorios.slice(0, 10);

const verificacoes = reposParaVerificar.map(async (repo) => {
  // 3 requisições em paralelo para cada repo
  const [hasActions, hasDocker, hasScripts] = await Promise.all([
    this.temGitHubActions(usuario, repo.name),
    this.temDockerfile(usuario, repo.name),
    this.temScriptsAutomacao(usuario, repo.name)
  ]);
  return { hasActions, hasDocker, hasScripts };
});

// Esperar todos os repos terminarem
const resultados = await Promise.all(verificacoes);
```

### Ganho Medido

- **Antes**: aproximadamente 6 segundos
- **Depois**: aproximadamente 2 segundos
- **Redução**: 67%

### Por que Funciona

Ao invés de:
```
Repo1-Actions → Repo1-Docker → Repo1-Scripts → Repo2-Actions → ...
```

Faço:
```
┌─ Repo1-Actions ─┐
├─ Repo1-Docker  ─┤  (paralelo)
└─ Repo1-Scripts ─┘
┌─ Repo2-Actions ─┐
├─ Repo2-Docker  ─┤  (paralelo)
└─ Repo2-Scripts ─┘
...
```

### Limitações

- Ainda limitado pelo rate limit total da API
- Mais requisições simultâneas = mais chance de erro de rede
- Mas na prática funciona bem

## 4. GraphQL para Contribuições

### Problema

REST API `/users/:user/events` retorna apenas os últimos 100 eventos, o que representa cerca de 2-3 meses de atividade.

Para calcular streaks precisos, preciso do histórico completo.

### Solução Escolhida

Usar GraphQL `contributionCalendar` que retorna todas as contribuições:

```typescript
for (let ano = anoInicio; ano <= anoAtual; ano++) {
  const query = `
    query ($login: String!, $start: DateTime!, $end: DateTime!) {
      user(login: $login) {
        contributionsCollection(from: $start, to: $end) {
          contributionCalendar {
            weeks {
              contributionDays {
                date
                contributionCount
              }
            }
          }
        }
      }
    }
  `;
  // Buscar dados do ano
}
```

### Benefícios

✅ Histórico completo desde a criação da conta
✅ Cálculo preciso de streaks (dias consecutivos)
✅ Dados já vêm agregados por dia

### Trade-offs

⚠️ Requer token obrigatório (GraphQL não funciona sem auth)
⚠️ Uma requisição por ano de conta (conta de 10 anos = 10 requests)
⚠️ Mais lento que REST para contas antigas

### Fallback Implementado

Se GraphQL falhar (sem token, erro na API), uso REST:

```typescript
try {
  return await buscarViaGraphQL(usuario);
} catch {
  console.warn('GraphQL falhou, usando REST (dados limitados)');
  return await buscarViaREST(usuario);
}
```

REST não dá dados completos, mas é melhor que nada.

## 5. Template Strings para SVG

### Problema

Como gerar SVGs dinâmicos de forma simples e sem adicionar dependências pesadas?

### Solução Escolhida

Template strings nativas do JavaScript:

```typescript
async gerarSVG(resultado: ResultadoPersona): Promise<string> {
  return `
<svg width="750" height="220" xmlns="http://www.w3.org/2000/svg">
  <rect width="750" height="220" fill="#0d1117" rx="12"/>
  <image href="data:image/png;base64,${imagemBase64}"/>
  <text x="220" y="45">${this.escaparXml(nomeUsuario)}</text>
</svg>`.trim();
}
```

### Alternativas Consideradas

**D3.js**
- Biblioteca poderosa para visualizações
- Mas pesa 250KB+ minificado
- Over-kill para um card simples

**Canvas API → SVG**
- Desenhar em canvas e converter
- Mais complexo
- Precisa de conversão adicional

**Handlebars/EJS (templates)**
- Sistema de templates
- Adiciona dependência
- Overhead desnecessário para uso específico

### Por que Template Strings Venceu

✅ Zero dependências extras
✅ Performance excelente (só concatenação)
✅ Código legível (SVG é visível no source)
✅ Fácil debugar (posso copiar o SVG e testar direto)

⚠️ Precisa escapar XML manualmente (mas é só uma função)

## 6. Agrupamento por Stack

### Problema

30 linguagens diferentes não significa diversidade real. Por exemplo:
- HTML + CSS + JavaScript = 3 linguagens mas é só frontend
- Isso inflava a pontuação de "Explorador" incorretamente

### Solução Implementada

Mapear linguagens para categorias de stack:

```typescript
private agruparPorStack(linguagens: string[]): Set<string> {
  const stacks = new Set<string>();
  const stackMap: Record<string, string> = {
    'HTML': 'frontend',
    'CSS': 'frontend',
    'JavaScript': 'frontend',
    'TypeScript': 'frontend',
    'Python': 'backend',
    'Java': 'backend',
    'Swift': 'mobile',
    'C++': 'systems',
    'Shell': 'devops',
    // ... mais mapeamentos
  };
  
  linguagens.forEach(lang => {
    const stack = stackMap[lang] || 'outros';
    stacks.add(stack);
  });
  
  return stacks;
}
```

### Resultado

Antes:
```
Linguagens: [HTML, CSS, JavaScript, TypeScript, SCSS]
Contagem: 5 linguagens → "alta diversidade"
```

Depois:
```
Linguagens: [HTML, CSS, JavaScript, TypeScript, SCSS]
Stacks: {frontend}
Contagem: 1 stack → "baixa diversidade"
```

Muito mais justo!

### Benefícios

✅ Diversidade real (frontend + backend + mobile = 3 stacks verdadeiros)
✅ Evita falsos positivos de "Explorador"
✅ Fácil adicionar novas linguagens ao mapa

---

Essas foram as decisões mais impactantes. Tem outras menores, mas essas definiram como o sistema funciona hoje.

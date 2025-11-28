# Análise de Complexidade e Performance

Fiz uma análise da complexidade algorítmica e performance de cada parte que eu considero importante do sistema. Também identifiquei gargalos e otimizações que foram apliccadas aplicadas

## Tabela de Complexidade

Esta tabela mostra a complexidade de tempo e espaço das principais funções:

| Função | Tempo | Espaço | Justificativa |
|--------|-------|--------|---------------|
| `analisar()` | O(n + r×m) | O(n + r) | n = eventos, r = repos, m = verificações DevOps |
| `calcularEstatisticas()` | O(n + r) | O(l) | n = eventos, r = repos, l = linguagens únicas |
| `determinarPersona()` | O(1) | O(1) | 5 personas fixas, número constante de comparações |
| `calcularConfianca()` | O(n) | O(k) | n = commits para filtrar, k = critérios atendidos |
| `gerarSVG()` | O(1) | O(1) | Template fixo, só interpolação |
| `obterDadosUsuario()` | O(r) | O(r) | r = repos (máximo 100 pela API) |
| `obterContribuicoesDetalhadas()` | O(y×d) | O(d) | y = anos de conta, d = dias com contribuições |
| `agruparPorStack()` | O(l) | O(s) | l = linguagens, s = stacks únicas (sempre menor ou igual a l) |
| `imagemParaBase64()` | O(i) | O(i) | i = tamanho da imagem em bytes |

## Análise Detalhada por Componente

### AnalisadorPersona - calcularEstatisticas()

**Entrada típica**:
```
DadosGitHub {
  repositorios: 100 repos
  eventos: 100 eventos
  commits: 50 commits
}
```

**Processamento**:
```
1. Extrair linguagens dos repos: O(100)
   Resultado: [TypeScript, JavaScript, Python]

2. Criar Set de linguagens únicas: O(3)
   Resultado: {TypeScript, JavaScript, Python}

3. Agrupar por stack: O(3)
   Resultado: {frontend, backend}

4. Somar stars e forks: O(100)

5. Verificar DevOps (paralelo): O(10 × 3) requisições HTTP
   10 repos × 3 verificações cada

6. Buscar contribuições (GraphQL): O(anos × 365)
   Dependente da idade da conta
```

**Complexidade total**: O(n + r + y×d)
- n = número de eventos
- r = número de repositórios
- y = anos de conta no GitHub
- d = dias com contribuições

**Gargalo principal**: Requisições HTTP (rede), não CPU.

### GeradorCard - gerarSVG()

**Entrada típica**:
```
ResultadoPersona {
  tamanho: aproximadamente 5KB
}
```

**Processamento**:
```
1. Download de imagem: O(i)
   i = tamanho da imagem (aproximadamente 50KB)
   Tempo: 200-500ms (dependente de rede)

2. Conversão para base64: O(i)
   Tempo: <10ms (CPU)

3. Interpolação em template: O(1)
   Tempo: <1ms

4. Concatenação final: O(1)
   Tempo: <1ms
```

**Complexidade**: O(i) - dominada por I/O de rede

**Gargalo identificado**: Latência de rede no download da imagem

**Possíveis otimizações futuras**:
- Cache local das imagens base64
- CDN para hospedar imagens
- Pre-carregar imagens na inicialização

### ServicoGitHub - obterContribuicoesDetalhadas()

**Exemplo real**:
```
Usuário: torvalds
Conta criada: 2011
Anos até hoje: 2025 - 2011 = 14 anos
```

**Processamento**:
```
1. Query inicial (createdAt): 1 requisição GraphQL
   Tempo: aproximadamente 200ms

2. Calcular anos: O(1)
   14 anos de diferença

3. Loop por ano (14 iterações):
   Para cada ano:
     - Query contributionCalendar: 1 requisição
     - Parse weeks → days: O(365)
   Total: 14 requisições GraphQL
   Tempo: aproximadamente 14 × 200ms = 2.8s

4. Agregar dias únicos: O(d)
   d = total de dias com contribuição
   
5. Ordenar datas: O(d log d)

6. Calcular streaks: O(d)
   Percorre array uma vez
```

**Complexidade**: O(y × 365 + d log d)
- y = anos de conta
- d = dias com contribuições

**Trade-off**: Precisão completa vs tempo de execução. Escolhi precisão.

## Complexidade Ciclomática

Esta métrica mede quantos caminhos independentes existem em uma função. Quanto maior, mais complexa e difícil de manter.

| Módulo | Função | Valor | Interpretação |
|--------|--------|-------|---------------|
| `persona.analyzer.ts` | `determinarPersona()` | 28 | Alta - Uma condição para cada critério de pontuação |
| `persona.analyzer.ts` | `calcularConfianca()` | 15 | Média - Switch com 5 casos + condições internas |
| `persona.analyzer.ts` | `calcularEstatisticas()` | 12 | Média - Loops e condicionais de agregação |
| `card.generator.ts` | `obterCaracteristicas()` | 6 | Baixa - Switch simples com 5 casos |
| `github.service.ts` | `obterContribuicoesDetalhadas()` | 18 | Média-Alta - Loops, try-catch, condicionais |

### Escala de Interpretação

- **Menor que 10**: Baixa complexidade, fácil de manter
- **10 a 20**: Média complexidade, atenção em refatorações
- **Maior que 20**: Alta complexidade, candidato a refatoração

### Ação Recomendada

A função `determinarPersona()` com complexidade 28 é candidata a refatoração. Possível solução: extrair regras para arquivo de configuração JSON/YAML ao invés de hardcoded.

## Tempo de Execução Real

Medições baseadas em testes reais:

| Etapa | Tempo Médio | Dependências |
|-------|-------------|--------------|
| Coleta de dados (REST) | 2-4 segundos | Rate limit, número de repos |
| Contribuições (GraphQL) | 1-3 segundos | Anos de conta |
| Verificação DevOps | 1-5 segundos | Número de repos verificados |
| Cálculo de estatísticas | <100 milissegundos | CPU |
| Classificação de persona | <10 milissegundos | CPU |
| Geração do SVG | 200-500 milissegundos | Download de imagem |
| **TOTAL** | **4-12 segundos** | Principalmente rede |

### Fatores que Afetam o Tempo

**Mais rápido** (aproximadamente 4s):
- Conta nova (poucos anos)
- Poucos repositórios
- Sem ferramentas DevOps para verificar
- Rede rápida

**Mais lento** (aproximadamente 12s):
- Conta antiga (10+ anos)
- Muitos repositórios (100)
- Várias ferramentas DevOps
- Rede lenta ou instável

## Gargalos Identificados

### 1. Rate Limits da API do GitHub

**Problema**:
- Sem token: 60 requisições por hora (muito pouco)
- Com token: 5000 requisições por hora (suficiente)

**Solução implementada**: Cache de 1 hora no servidor web

**Impacto**: Reduz chamadas repetidas drasticamente

### 2. Verificações DevOps

**Problema original**: Múltiplas chamadas sequenciais por repositório

**Solução implementada**: 
- Paralelização com `Promise.all()`
- Limitação aos 10 repos mais recentes

**Impacto**: Redução de 67% no tempo (6s → 2s)

### 3. Download de Imagens

**Problema**: Latência de rede para buscar imagem da persona

**Solução atual**: Imagens hospedadas no GitHub (fast CDN)

**Possível melhoria futura**:
- Cache local de imagens base64
- Pre-carregar todas as 5 imagens na inicialização
- Lazy loading apenas quando necessário

## Consumo de Memória

### Estimativa por Análise

```
DadosGitHub raw: aproximadamente 50-100KB
  - 100 repos × 500 bytes cada
  - 100 eventos × 300 bytes cada
  - Metadados do usuário

EstatisticasAnalisadas: aproximadamente 2KB
  - Números agregados
  - Arrays de strings (linguagens)
  - Booleans (flags DevOps)

ResultadoPersona: aproximadamente 5KB
  - Inclui estatísticas + persona + critérios

SVG final: aproximadamente 80-150KB
  - Texto SVG: aproximadamente 5KB
  - Imagem base64: aproximadamente 70KB
  - Metadados: aproximadamente 5KB
```

**Total por análise**: Aproximadamente 250KB na memória

**Cache do servidor**: 
- 100 usuários cacheados = aproximadamente 25MB
- Aceitável para aplicações modernas

## Otimizações Aplicadas

### 1. Limitação de Dados

```typescript
// Só pega top 100 repos (limitação da API)
repos?per_page=100

// Só verifica DevOps nos 10 mais recentes
repos.slice(0, 10)
```

### 2. Paralelização

```typescript
// Ao invés de sequencial
const results = await Promise.all(operacoes);
```

### 3. Fallbacks Rápidos

```typescript
// Retorna 0 ao invés de esperar timeout
catch { return 0; }
```

### 4. Cache com TTL

```typescript
// Evita re-análise dentro de 1 hora
if (cache.has(user) && !expirou) {
  return cache.get(user);
}
```

---

Performance está boa para o caso de uso atual. O maior limitador é a API do GitHub, não o código em si.

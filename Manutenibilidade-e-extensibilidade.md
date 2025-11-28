# Manutenibilidade e Extensibilidade

Aqui analiso o quão fácil ou difícil é manter e estender o código. Identifico pontos fortes, fracos e áreas que merecem atenção.

## Pontos de Extensão

Esta tabela mostra o quão fácil é fazer mudanças comuns:

| O que fazer | Facilidade | Como fazer |
|-------------|-----------|------------|
| **Adicionar Nova Persona** | ⭐⭐⭐⭐⭐ Muito fácil | 1. Adicionar ao enum `TipoPersona`<br>2. Configurar em `PERSONAS`<br>3. Adicionar regras em `determinarPersona()`<br>4. Definir métricas em `obterCaracteristicas()` |
| **Adicionar Nova Métrica** | ⭐⭐⭐⭐ Fácil | 1. Adicionar campo em `EstatisticasAnalisadas`<br>2. Calcular em `calcularEstatisticas()`<br>3. Usar nas regras de pontuação |
| **Mudar Pontuação** | ⭐⭐⭐⭐ Fácil | Valores estão diretos no código de `determinarPersona()` |
| **Adicionar Modo de Uso** | ⭐⭐⭐⭐ Fácil | Criar arquivo que importa `AnalisadorPersona` e `GeradorCard` |
| **Customizar Cores** | ⭐⭐⭐ Médio | Cores estão hardcoded em `gerarSVG()`, refatorar para config |
| **Trocar GitHub por GitLab** | ⭐⭐ Difícil | `ServicoGitHub` está acoplado à API do GitHub |

## Exemplo: Adicionar Nova Persona

Digamos que eu queira adicionar "O Arquiteto" para pessoas que focam em design de sistemas.

### Passo 1: Definir o Tipo

Em `src/types/index.ts`:

```typescript
export enum TipoPersona {
  EXPLORADOR = 'explorador',
  PROGRAMADOR_VIGOROSO = 'codificador',
  BUG_HUNTER = 'cacador',
  DEVOPS = 'devops',
  ESTUDANTE = 'estudante',
  ARQUITETO = 'arquiteto'  // ← NOVO
}
```

### Passo 2: Configurar Persona

Em `src/config/personas.ts`:

```typescript
[TipoPersona.ARQUITETO]: {
  tipo: TipoPersona.ARQUITETO,
  titulo: 'O Arquiteto',
  perfil: 'Visionário, planejador e estratégico',
  caminhoImagem: 'https://raw.githubusercontent.com/.../arquiteto.png'
}
```

### Passo 3: Adicionar Regras de Pontuação

Em `src/analyzer/persona.analyzer.ts` no método `determinarPersona()`:

```typescript
// Arquiteto: foco em documentação e design
const reposComDocs = dados.repositorios.filter(r => 
  r.name.includes('design') || r.name.includes('architecture')
).length;

if (reposComDocs > 5) pontuacoes[TipoPersona.ARQUITETO] += 40;
if (stats.totalStars > 1000) pontuacoes[TipoPersona.ARQUITETO] += 30;
// ... mais critérios
```

### Passo 4: Definir Características Visuais

Em `src/generator/card.generator.ts` no método `obterCaracteristicas()`:

```typescript
case TipoPersona.ARQUITETO:
  return [
    { icone: ICONES.REPO, valor: reposComDocs.toString(), label: 'Projetos Design' },
    { icone: ICONES.STAR, valor: stats.totalStars.toString(), label: 'Total Stars' },
    { icone: ICONES.CODE, valor: stats.linguagensUsadas.length.toString(), label: 'Linguagens' }
  ];
```

**Pronto!** Nova persona funcionando.

## Acoplamentos Críticos

### Alto Acoplamento (Atenção)

#### 1. AnalisadorPersona ↔ ServicoGitHub

**Tipo**: Dependência forte e direta

**Risco**: Mudanças na API do GitHub ou no serviço impactam o analisador

**Estado atual**: Razoável, tem camada de serviço isolando detalhes

**Melhoria possível**: Criar interface `IServicoGit` e permitir múltiplas implementações (GitHub, GitLab, Bitbucket)

```typescript
interface IServicoGit {
  obterDadosUsuario(nome: string): Promise<DadosGitHub>;
  // ... outros métodos
}

class AnalisadorPersona {
  constructor(private servicoGit: IServicoGit) {}
}
```

#### 2. GeradorCard ↔ TipoPersona

**Tipo**: Switch statement vinculado a enum

**Risco**: Adicionar persona obriga modificar o switch

**Estado atual**: Aceitável, padrão Strategy ameniza

**Melhoria possível**: Configuração externa (JSON) com mapeamento persona → métricas

```json
{
  "explorador": {
    "metricas": ["totalRepositorios", "totalStars", "linguagens"]
  }
}
```

#### 3. Todos ↔ types/

**Tipo**: Acoplamento estrutural

**Risco**: Baixo, interfaces são contratos estáveis

**Status**: ✅ Acoplamento desejável e necessário

### Baixo Acoplamento (Pontos Positivos)

#### 1. Camada Interface ↔ Camada Negócio

Dependência unidirecional clara. CLI, servidor e action não se conhecem entre si.

#### 2. config/personas ↔ Sistema

Apenas leitura de dados estáticos. Zero side effects.

## Dívida Técnica

Lista de coisas que precisam melhorar:

| Item | Prioridade | Impacto | Esforço | Descrição |
|------|-----------|---------|---------|-----------|
| **Valores Mágicos em Pontuação** | 🟡 Média | Dificulta ajustes | 2 horas | Mover para arquivo JSON de configuração |
| **Cache em Memória** | 🟡 Média | Perde dados ao reiniciar | 4 horas | Integrar Redis ou similar |
| **Cores Hardcoded** | 🟢 Baixa | Pouca flexibilidade | 1 hora | Criar config de temas |
| **Sem Limite no Cache** | 🔴 Alta | Potencial memory leak | 2 horas | Implementar LRU ou max size |
| **Logs Genéricos** | 🟡 Média | Dificulta debug | 3 horas | Logging estruturado com níveis |
| **Sem Testes** | 🔴 Alta | Risco de regressão | 16 horas | Suite completa de testes |

### Detalhando a Dívida Mais Crítica

#### Sem Testes Automatizados

**Problema**: Mudanças podem quebrar coisas sem perceber

**Impacto**: Alto risco em refatorações, dificulta contribuições

**Solução proposta**:
```
tests/
├── unit/
│   ├── analyzer.test.ts
│   ├── generator.test.ts
│   └── service.test.ts
├── integration/
│   └── full-analysis.test.ts
└── fixtures/
    └── mock-github-data.json
```

**Prioridade**: Alta, deveria ser o próximo passo

#### Cache sem Limite

**Problema**: Map cresce indefinidamente

**Exemplo de problema**:
```
1000 usuários diferentes = aproximadamente 150MB
10000 usuários = aproximadamente 1.5GB (problema!)
```

**Solução**: Implementar LRU (Least Recently Used)

```typescript
import LRU from 'lru-cache';

const cache = new LRU({
  max: 500, // máximo 500 usuários
  ttl: 3600000, // 1 hora
  updateAgeOnGet: true
});
```

## Métricas de Qualidade

| Métrica | Valor | Interpretação |
|---------|-------|---------------|
| **Cobertura TypeScript** | 100% | ✅ Excelente - Strict mode ativo |
| **Duplicação de Código** | <3% | ✅ Excelente - Boa abstração |
| **Tamanho Médio de Função** | 25 linhas | ✅ Bom - Funções focadas |
| **Profundidade de Aninhamento** | Máximo 4 níveis | ⚠️ Aceitável - Alguns blocos complexos |
| **Coesão de Módulos** | Alta | ✅ Cada módulo tem responsabilidade única |
| **Documentação** | Média | ⚠️ JSDoc parcial, melhorar |

### O que significa "Coesão Alta"?

Cada módulo faz uma coisa e faz bem:
- `analyzer/` → apenas análise
- `generator/` → apenas geração de SVG
- `services/` → apenas comunicação externa

Não tem módulo fazendo várias coisas diferentes.

## Áreas de Risco

### 1. Mudanças na API do GitHub

**Probabilidade**: Média (GitHub muda APIs periodicamente)

**Impacto**: Alto (quebra todo o sistema)

**Mitigação atual**: Camada de serviço isola detalhes

**Melhoria**: Testes de integração detectariam quebras

### 2. Rate Limits Inesperados

**Probabilidade**: Baixa com token, Alta sem token

**Impacto**: Médio (usuários não conseguem usar)

**Mitigação atual**: Cache de 1 hora

**Melhoria**: Retry logic com backoff exponencial

### 3. Memory Leaks no Cache

**Probabilidade**: Média em produção com tráfego alto

**Impacto**: Alto (servidor pode cair)

**Mitigação atual**: Nenhuma

**Melhoria**: LRU cache com limite (já mencionado)

## Facilidade de Onboarding

Se um desenvolvedor novo chegar no projeto:

**Pontos Fortes**:
- ✅ Estrutura de pastas clara
- ✅ TypeScript fornece tipos que auto-documentam
- ✅ Separação de responsabilidades bem definida
- ✅ Código em português facilita para brasileiros

**Pontos Fracos**:
- ⚠️ Falta de comentários explicativos em alguns lugares
- ⚠️ Sem guia de contribuição formal
- ⚠️ Documentação técnica estava dispersa (até criar esta wiki)

**Tempo estimado para entender**: 2-4 horas para desenvolvedor experiente

## Checklist para Mudanças Futuras

Antes de fazer uma mudança grande, verificar:

- [ ] A mudança mantém a separação de camadas?
- [ ] Interfaces TypeScript continuam fazendo sentido?
- [ ] Precisa de novos testes? (quando tiver testes)
- [ ] Documentação precisa ser atualizada?
- [ ] Tem impacto em performance?
- [ ] Quebra compatibilidade com versões antigas?

---

O código está em bom estado geral. As principais melhorias são: adicionar testes, melhorar cache e extrair configurações hardcoded. Nada que impeça o uso ou evolução do projeto.

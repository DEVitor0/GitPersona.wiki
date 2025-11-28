# Casos de Uso Práticos

Aqui mostro exemplos reais de como o sistema funciona em diferentes cenários. Para cada caso, explico a entrada, o que acontece internamente e a saída esperada.

## Caso 1: Desenvolvedor Explorador

### Cenário

Usuário com muitos projetos em linguagens variadas, popular na comunidade.

### Entrada

```typescript
const username = "sindresorhus";
// Desenvolvedor conhecido, mantém 1000+ pacotes npm
```

### O que Acontece

**1. Coleta de dados**:
```
Repositórios públicos: 100+ (API limita a 100)
Linguagens encontradas: JavaScript, TypeScript, Swift, Python, Go, Rust, C, Shell
Total de stars: 50.000+
Total de forks: 5.000+
```

**2. Cálculo de estatísticas**:
```
Total de repositórios: 1000+
Linguagens usadas: [JavaScript, TypeScript, Swift, Python, Go, Rust, C, Shell]
Agrupamento por stack: {frontend, backend, mobile, systems, devops}
Stacks únicas: 5
Total de stars: 50.000+
```

**3. Pontuação**:
```
EXPLORADOR:
  + 40 pontos (4 stacks)
  + 30 pontos (5 stacks)
  + 20 pontos (50+ repos e 100+ stars)
  = 90 pontos ← VENCEDOR

PROGRAMADOR_VIGOROSO: 40 pontos (commits)
BUG_HUNTER: 10 pontos
DEVOPS: 20 pontos
ESTUDANTE: 10 pontos
```

**4. Confiança**:
```
Critérios atendidos:
  - "1000+ repositórios criados"
  - "8 linguagens diferentes"
  - "alta diversidade de projetos"

Pontuação final: 95%
```

### Saída

Card SVG mostrando:
- **Título**: "sindresorhus / O Explorador"
- **Perfil**: "Curioso, versátil e adaptável"
- **Métricas**: Total Repositórios (1000+) | Total Stars (50k+) | Linguagens (8)

---

## Caso 2: Programador Vigoroso

### Cenário

Desenvolvedor com commits diários, sequência alta, foca em uma linguagem principal.

### Entrada

```typescript
const username = "tj";
// TJ Holowaychuk, criador do Express.js
```

### O que Acontece

**1. GraphQL busca contribuições**:
```
Dias com contribuições: ["2024-01-01", "2024-01-02", ..., "2025-11-28"]
Cálculo de streaks:
  - Sequência atual: 365 dias (1 ano sem parar)
  - Maior sequência: 500 dias
```

**2. Estatísticas**:
```
Total de commits: 15.000+
Commits recentes (últimos 100 eventos): 87
Linguagem principal: JavaScript
Consistência: 85%
Push events: 95
```

**3. Pontuação**:
```
EXPLORADOR: 50 pontos

PROGRAMADOR_VIGOROSO:
  + 40 pontos (1000+ commits)
  + 20 pontos (commits recentes)
  + 30 pontos (consistência alta)
  + 20 pontos (push events)
  = 110 pontos → limitado a 100 ← VENCEDOR

BUG_HUNTER: 20 pontos
DEVOPS: 30 pontos
ESTUDANTE: 10 pontos
```

### Saída

Card SVG mostrando:
- **Título**: "tj / O Programador Rigoroso"
- **Perfil**: "Disciplinado, consistente e resiliente"
- **Métricas**: Total Commits (15k) | Sequência Atual (365 dias) | Linguagem (JavaScript)

---

## Caso 3: DevOps Completo

### Cenário

Usuário com forte uso de ferramentas de automação e infraestrutura.

### Entrada

```typescript
const username = "kelseyhightower";
// Defensor do Kubernetes, foco em DevOps
```

### O que Acontece

**1. Verificações DevOps (paralelo em 10 repos)**:
```
GitHub Actions encontrado: SIM
  - .github/workflows/ci.yml
  - .github/workflows/deploy.yml

Dockerfile encontrado: SIM
  - Dockerfile na raiz

Terraform encontrado: SIM
  - main.tf
  - variables.tf

Scripts de automação: SIM
  - scripts/setup.sh
  - scripts/deploy.sh
```

**2. Pontuação**:
```
EXPLORADOR: 40 pontos
PROGRAMADOR_VIGOROSO: 60 pontos
BUG_HUNTER: 20 pontos

DEVOPS:
  + 15 pontos (1 repo com Actions)
  + 25 pontos (3+ repos com Actions)
  + 25 pontos (Docker)
  + 10 pontos (scripts)
  + 30 pontos (BÔNUS: Actions + Docker)
  + 40 pontos (BÔNUS: Terraform)
  = 145 pontos → limitado a 100 ← VENCEDOR

ESTUDANTE: 10 pontos
```

### Saída

Card SVG mostrando:
- **Título**: "kelseyhightower / O Automatizador"
- **Perfil**: "Organizado, engenhoso e eficaz"
- **Métricas**: Projetos com CI/CD (5) | Containerização (Docker) | Scripts (Sim)

---

## Caso 4: Estudante Iniciante

### Cenário

Conta nova, poucos repositórios, aprendendo.

### Entrada

```typescript
const username = "newdev2025";
```

### O que Acontece

**1. Dados coletados**:
```
Repositórios públicos: 5
Linguagens: [JavaScript, HTML, CSS]
Total de stars: 2
Total de commits: 30
Issues criadas: 0
```

**2. Estatísticas**:
```
Stacks: {frontend} (apenas 1)
Commits totais: 30
Sem ferramentas DevOps
```

**3. Pontuação (todas baixas)**:
```
EXPLORADOR: 0 pontos (precisa 4+ stacks)
PROGRAMADOR_VIGOROSO: 0 pontos (precisa 500+ commits)
BUG_HUNTER: 0 pontos (precisa 10+ issues)
DEVOPS: 0 pontos (sem ferramentas)
ESTUDANTE: 10 pontos ← FALLBACK VENCEDOR
```

**4. Confiança**:
```
Critérios atendidos:
  - "linguagem principal: JavaScript"
  - "5 repositórios"
  - "30 commits"

Pontuação: 100%
(Estudante sempre tem 100% porque é o fallback)
```

### Saída

Card SVG mostrando:
- **Título**: "newdev2025 / O Estudante"
- **Perfil**: "Mente curiosa buscando seu rumo"
- **Métricas**: Linguagem Principal (JavaScript) | Total Repositórios (5) | Total Commits (30)

---

## Caso 5: Erro - Usuário Não Encontrado

### Cenário

Usuário tenta analisar um nome que não existe no GitHub.

### Entrada

```bash
npm run analyze -- usuario_que_nao_existe_xyz_123
```

### Fluxo de Erro

```
1. index.ts chama AnalisadorPersona.analisar()
   ↓
2. AnalisadorPersona chama ServicoGitHub.obterDadosUsuario()
   ↓
3. ServicoGitHub faz GET para API
   GET https://api.github.com/users/usuario_que_nao_existe_xyz_123
   ↓
4. GitHub retorna HTTP 404 Not Found
   ↓
5. Axios lança erro com status 404
   ↓
6. ServicoGitHub captura e transforma:
   catch (erro) {
     if (erro.response?.status === 404) {
       throw new Error("Usuário 'usuario_que_nao_existe_xyz_123' não encontrado");
     }
   }
   ↓
7. Erro sobe até index.ts
   ↓
8. index.ts captura e mostra:
   catch (erro: any) {
     console.error(`erro: ${erro.message}`);
     process.exit(1);
   }
```

### Saída Console

```
analisando usuario_que_nao_existe_xyz_123
erro: Usuário 'usuario_que_nao_existe_xyz_123' não encontrado no GitHub

Process finished with exit code 1
```

---

## Caso 6: Rate Limit (Sem Token)

### Cenário

Usuário rodando sem configurar token, já fez muitas requisições.

### O que Acontece

Após 60 requisições em 1 hora, a API retorna:

```json
{
  "message": "API rate limit exceeded",
  "documentation_url": "https://docs.github.com/rest/overview/resources-in-the-rest-api#rate-limiting"
}
```

HTTP Status: 403 Forbidden

### Fluxo

```
ServicoGitHub detecta erro 403
   ↓
Lança erro específico:
  throw new Error("Rate limit excedido. Configure GITHUB_TOKEN no .env");
   ↓
Erro sobe e é capturado por index.ts
   ↓
Console mostra:
  "erro: Rate limit excedido. Configure GITHUB_TOKEN no .env"
```

### Como Resolver

Criar arquivo `.env` na raiz:
```
GITHUB_TOKEN=seu_token_aqui
```

Reiniciar e tentar de novo.

---

## Caso 7: Servidor Web com Cache Hit

### Cenário

Duas requisições seguidas para o mesmo usuário.

### Primeira Requisição

```
GET http://localhost:3000/torvalds
   ↓
Cache não tem "torvalds"
   ↓
Executa análise completa (10 segundos)
   ↓
Salva no cache com timestamp
   ↓
Retorna SVG

Response time: 10 segundos
```

### Segunda Requisição (5 minutos depois)

```
GET http://localhost:3000/torvalds
   ↓
Cache tem "torvalds"
   ↓
Verifica timestamp: 5 minutos < 1 hora (válido)
   ↓
Retorna SVG do cache diretamente

Response time: <10 milissegundos
```

**Ganho**: 1000x mais rápido!

---

Esses casos cobrem os cenários mais comuns. Se você entendeu estes, está pronto para usar e mexer no projeto!

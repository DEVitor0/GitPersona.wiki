# Módulo Analyzer (Analisador)

Este é o coração do sistema. É aqui que acontece toda a mágica de analisar um perfil do GitHub e decidir qual persona melhor representa aquele desenvolvedor.

## Arquivo Principal

`src/analyzer/persona.analyzer.ts`

## Classe Principal: AnalisadorPersona

### O que ela faz

Coordena todo o processo de análise de um usuário. Desde buscar os dados até classificar e retornar o resultado final.

### Métodos Públicos

| Método | Recebe | Retorna | Descrição |
|--------|--------|---------|-----------|
| `analisar()` | Nome do usuário (string) | `Promise<ResultadoPersona>` | Método principal que orquestra tudo |

Este é o único método que você precisa chamar de fora. Ele cuida de todo o resto internamente.

### Métodos Internos

Estes são os métodos privados que fazem o trabalho pesado:

| Método | Responsabilidade |
|--------|------------------|
| `calcularEstatisticas()` | Pega os dados brutos e transforma em métricas úteis |
| `determinarPersona()` | Aplica o sistema de pontuação e escolhe a persona |
| `calcularConfianca()` | Calcula o percentual de confiança na classificação |
| `agruparPorStack()` | Agrupa linguagens por categoria (frontend, backend, etc) |

## Como Funciona o Algoritmo

Vou explicar passo a passo o que acontece quando você chama `analisar()`:

### Passo 1: Buscar Dados

```
ENTRADA: Nome de usuário do GitHub

O ServicoGitHub busca:
  → Perfil do usuário
  → Lista de repositórios
  → Eventos recentes
  → Issues criadas
  → Commits totais
  → Contribuições ao longo do tempo

RESULTADO: Objeto DadosGitHub com tudo isso junto
```

### Passo 2: Calcular Estatísticas

Aqui eu pego os dados brutos e transformo em informações úteis:

- **Linguagens usadas**: Extraio de cada repositório e conto
- **Stack principal**: Agrupo linguagens similares (HTML+CSS+JS = frontend)
- **Total de stars e forks**: Somo tudo dos repositórios
- **Frequência de commits**: Conto commits nos últimos 100 eventos
- **Dias ativos**: Uso GraphQL para pegar histórico completo
- **Ferramentas DevOps**: Verifico em paralelo se usa GitHub Actions, Docker, etc

### Passo 3: Sistema de Pontuação

Para cada persona, vou acumulando pontos baseado nas métricas. Quem tiver mais pontos no final, ganha.

#### Explorador

Foco em diversidade de tecnologias e projetos:

- 4+ stacks únicas: **+40 pontos**
- 5+ stacks únicas: **+30 pontos**
- 20+ repos e 50+ stars: **+20 pontos**
- 50+ repos e 100+ stars: **+20 pontos**

#### Programador Vigoroso

Foco em volume e consistência de código:

- 1000+ commits: **+40 pontos**
- 500+ commits: **+20 pontos**
- 40+ commits recentes: **+20 pontos**
- Consistência acima de 60%: **+30 pontos**
- 30+ push events: **+20 pontos**

#### Caçador de Bugs

Foco em issues e correções:

- 50+ issues criadas: **+30 pontos**
- Ratio issues/commits > 0.05 e 10+ issues: **+35 pontos**
- Ratio issues/commits > 0.05 e 30+ issues: **+30 pontos**
- 100+ issues (mesmo com ratio baixo): **+20 pontos**
- 5+ commits de correção: **+30 pontos**
- 15+ commits de correção: **+25 pontos**

**Nota sobre commits de correção**: Busco palavras-chave nas mensagens de commit como "fix", "bug", "error", "issue", "patch", "resolve".

#### DevOps

Foco em automação e ferramentas:

- 1+ repo com Actions: **+15 pontos**
- 3+ repos com Actions: **+25 pontos**
- 5+ repos com Actions: **+20 pontos**
- Usa Docker: **+25 pontos**
- Scripts de automação: **+10 pontos**
- Stack DevOps (Shell, etc): **+10 pontos**
- **BÔNUS**: Actions E Docker juntos: **+30 pontos**
- **BÔNUS**: Terraform OU Ansible: **+40 pontos**

#### Estudante

Esta é a persona padrão (fallback):

- Pontuação base: **10 pontos**

Sempre ganha se nenhuma outra persona pontuar bem.

### Passo 4: Selecionar Vencedor

Simplesmente pego a persona com maior pontuação:

```typescript
return Object.keys(pontuacoes).reduce((a, b) => 
  pontuacoes[a] > pontuacoes[b] ? a : b
);
```

### Passo 5: Calcular Confiança

Depois de escolher a persona, verifico quais critérios ela atendeu e calculo uma porcentagem de confiança (0-100%).

```
SAÍDA FINAL: ResultadoPersona {
  nomeUsuario: "fulano",
  persona: { titulo: "O Explorador", perfil: "..." },
  estatisticas: { totalRepositorios: 50, ... },
  pontuacao: 87.5,
  criteriosAtendidos: ["50 repositórios criados", "8 linguagens diferentes"]
}
```

## Agrupamento por Stack

Uma decisão importante foi agrupar linguagens. Por exemplo:

```
Linguagens brutas: [HTML, CSS, JavaScript, TypeScript]
Após agrupamento: {frontend}

Linguagens brutas: [Python, Java, Go, Ruby]
Após agrupamento: {backend}

Linguagens brutas: [JavaScript, Python, Swift, C++, Shell]
Após agrupamento: {frontend, backend, mobile, systems, devops}
```

Isso evita que alguém com vários repos de exemplo HTML seja classificado como "Explorador" só por ter muitas "linguagens" quando na verdade é tudo da mesma stack.

## Otimizações Implementadas

### Verificações Paralelas

Quando verifico ferramentas DevOps, faço 3 verificações por repositório (Actions, Docker, Scripts). Se fizesse sequencialmente em 10 repos = 30 requisições em série.

Solução: `Promise.all()` para paralelizar. Verifico os 3 tipos ao mesmo tempo para cada repo.

**Resultado**: Redução de aproximadamente 67% no tempo (de 6s para 2s).

### Limitação de Repositórios

A API retorna até 100 repos, mas verificar DevOps em todos seria muito lento. Limito para os 10 mais recentes, que são os mais relevantes.

### Cache de GraphQL

Como busco contribuições ano a ano, usuários com contas antigas geram muitas requisições. O cache do servidor ajuda a não repetir isso toda hora.

---

Este módulo é o mais complexo do sistema, mas tentei manter a lógica clara e organizada. Se você entendeu o fluxo básico, está pronto para mexer nele!

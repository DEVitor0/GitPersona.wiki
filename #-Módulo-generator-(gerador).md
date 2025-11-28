# Módulo Generator (Gerador)

Este módulo é responsável por transformar os dados da análise em algo visual e bonito: o card SVG que representa a persona do desenvolvedor.

## Arquivo Principal

`src/generator/card.generator.ts`

## Classe Principal: GeradorCard

### O que ela faz

Pega o resultado da análise (persona, estatísticas, etc) e cria um SVG personalizado de 750x220 pixels pronto para ser usado.

### Métodos Públicos

| Método | Recebe | Retorna | Descrição |
|--------|---------|---------|-----------|
| `gerarSVG()` | `ResultadoPersona` | `Promise<string>` | Gera o SVG completo como string |
| `salvarSVG()` | svg (string), nome do usuário | caminho do arquivo | Salva em disco e retorna onde foi salvo |

### Métodos Internos

| Método | O que faz |
|--------|-----------|
| `obterCaracteristicas()` | Escolhe quais 3 métricas mostrar baseado na persona |
| `gerarStatsHorizontal()` | Cria o layout dos ícones e valores |
| `imagemParaBase64()` | Baixa a imagem da persona e converte para base64 |
| `escaparXml()` | Limpa texto para uso seguro em SVG |

## Especificações Visuais

### Dimensões e Formato

- **Tamanho**: 750x220 pixels (proporção paisagem)
- **Formato**: SVG com imagem embedada em base64
- **Tema**: Dark, inspirado no GitHub
- **Ícones**: GitHub Octicons (SVG paths)
- **Fontes**: Segoe UI, Ubuntu, Helvetica Neue (fallbacks)

### Paleta de Cores

Usei as cores oficiais do tema dark do GitHub:

| Elemento | Cor | Onde usa |
|----------|-----|----------|
| Fundo principal | `#0d1117` | Background do card |
| Fundo secundário | `#161b22` | Container da imagem |
| Borda | `#30363d` | Bordas e linhas |
| Texto principal | `#e6edf3` | Valores das métricas |
| Título | `#ffffff` | Nome do usuário |
| Subtítulo | `#8d96a0` | Descrição da persona |
| Acento | `#7ee787` | Ícones (verde) |

## Características por Persona

Cada persona mostra 3 métricas diferentes. Escolhi as mais relevantes para cada tipo:

### Explorador

- **Métrica 1**: Total de Repositórios
- **Métrica 2**: Total de Stars
- **Métrica 3**: Número de Linguagens

**Motivo**: Explorador é sobre diversidade e alcance. Mostrar linguagens e stars faz sentido.

### Programador Vigoroso

- **Métrica 1**: Total de Commits
- **Métrica 2**: Sequência (streak) atual ou maior
- **Métrica 3**: Linguagem de Foco

**Motivo**: Esse perfil é sobre consistência. Commits e streaks são o que importa.

### Caçador de Bugs

- **Métrica 1**: Issues Criadas
- **Métrica 2**: Total de Commits
- **Métrica 3**: Total de Repositórios

**Motivo**: Issues criadas é o destaque. Commits mostram que também programa, não só reporta bugs.

### DevOps

- **Métrica 1**: Projetos com CI/CD
- **Métrica 2**: Containerização (Docker sim/não)
- **Métrica 3**: Scripts de Automação (sim/não)

**Motivo**: Ferramentas de automação são o diferencial deste perfil.

### Estudante

- **Métrica 1**: Linguagem Principal
- **Métrica 2**: Total de Repositórios
- **Métrica 3**: Total de Commits

**Motivo**: Métricas básicas para quem está começando. Mostra em que está focando.

## Como o SVG é Gerado

Usei template strings nativas do JavaScript. Nada de bibliotecas complexas. É simples e funciona perfeitamente:

```typescript
async gerarSVG(resultado: ResultadoPersona): Promise<string> {
  const { persona, estatisticas, nomeUsuario } = resultado;
  const imagemBase64 = await this.imagemParaBase64(persona.caminhoImagem);
  
  return `
<svg width="750" height="220" xmlns="http://www.w3.org/2000/svg">
  <!-- Fundo com gradiente -->
  <rect width="750" height="220" fill="#0d1117" rx="12"/>
  
  <!-- Imagem da persona -->
  <image x="28" y="28" width="164" height="164" 
         href="data:image/png;base64,${imagemBase64}"/>
  
  <!-- Nome do usuário e título da persona -->
  <text x="220" y="45" fill="#ffffff">
    ${this.escaparXml(nomeUsuario)} / ${persona.titulo}
  </text>
  
  <!-- Perfil da persona -->
  <text x="220" y="75" fill="#8d96a0">
    ${this.escaparXml(persona.perfil)}
  </text>
  
  <!-- Métricas (ícones + valores) -->
  ${this.gerarStatsHorizontal(caracteristicas)}
</svg>`.trim();
}
```

## Por que Template Strings?

Considerei usar bibliotecas como D3.js, mas decidi contra porque:

**Vantagens da abordagem atual**:
- Zero dependências extras (D3.js tem 250KB+)
- Performance excelente (só concatenação de strings)
- Fácil de debugar (SVG é texto legível)
- Flexível para mudanças rápidas

**Única desvantagem**:
- Preciso escapar XML manualmente (mas é só uma função simples)

## Download de Imagens

As imagens das personas ficam hospedadas no próprio GitHub (raw.githubusercontent.com). Quando gero um card:

1. Faço uma requisição HTTP para buscar a imagem
2. Converto o buffer para base64
3. Embedo direto no SVG

**Motivo de embedar**: SVG fica standalone, não depende de recursos externos. Pode ser usado em qualquer lugar.

**Gargalo conhecido**: Download adiciona 200-500ms ao tempo total. Possível otimização futura: cache local das imagens.

## Segurança: Escape de XML

Sempre escapo qualquer texto que vier de fora antes de colocar no SVG:

```typescript
private escaparXml(texto: string): string {
  return texto
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&apos;');
}
```

Isso previne problemas se o nome do usuário tiver caracteres especiais ou alguém tentar injetar código malicioso.

## Salvando em Arquivo

O método `salvarSVG()` é bem direto:

```typescript
salvarSVG(svg: string, nomeUsuario: string): string {
  const diretorioSaida = join(process.cwd(), 'output');
  
  // Cria o diretório se não existir
  if (!existsSync(diretorioSaida)) {
    mkdirSync(diretorioSaida, { recursive: true });
  }
  
  const caminhoCompleto = join(diretorioSaida, `${nomeUsuario}.svg`);
  writeFileSync(caminhoCompleto, svg);
  
  return caminhoCompleto;
}
```

---

Este módulo é provavelmente o mais visual e satisfatório de mexer. Ver o SVG sendo gerado é legal! Se quiser customizar cores ou layout, aqui é o lugar.
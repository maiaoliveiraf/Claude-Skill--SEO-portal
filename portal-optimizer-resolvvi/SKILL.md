---
name: portal-optimizer-resolvvi
description: Sistema end-to-end de otimização e criação de artigos para o Portal Resolvvi. Diagnostica artigos existentes, identifica a keyword foco, pesquisa as SERPs, analisa o que o top 1 faz, e produz artigos ou otimizações com voz Resolvvi, sem emojis, sem travessões, sem listas soltas e sem nada que remeta ao uso de IA. Use quando o usuário pedir para criar, otimizar, revisar ou diagnosticar qualquer artigo do portal.resolvvi.com.
---

# Portal Optimizer — Resolvvi

Sistema completo para criar e otimizar artigos do Portal Resolvvi. Combina diagnóstico SEO, pesquisa de SERP, otimização para motores de IA generativa (GEO/AEO) e escrita com a voz Resolvvi.

## Regras Absolutas (Sem Exceção)

Antes de qualquer outra instrução, grave estas regras. Violá-las invalida o artigo:

1. **ZERO emojis** — proibição total, inclusive no lead e nos CTAs
2. **ZERO travessões (—)** — use vírgulas, parênteses ou ponto-e-vírgula
3. **ZERO listas soltas** — toda lista precisa de frase introdutória completa antes dos itens
4. **ZERO marcadores de IA** — proibido qualquer frase da lista em `references/anti-ai-rules.md`
5. **ZERO conclusões genéricas** — proibido "Em suma", "Para concluir", "Diante do exposto"
6. **ZERO parágrafos com mais de 5 linhas** — sempre quebrar

Os CTAs do portal não usam mais emoji 👉. Use formato textual:

> Avalie seu caso grátis com a Resolvvi — sem custo inicial, sem burocracia, sem risco. [Começar agora]

---

## Workflow em 6 Fases

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  1. RECEBER  │ → │  2. KEYWORD  │ → │  3. SERP +   │ → │  4. DIAGNÓS- │ → │  5. ESCREVER │ → │  6. REVISAR  │
│   INSUMO     │   │   FOCO       │   │   GEO SCAN   │   │    TICO      │   │   ARTIGO     │   │  CHECKLIST   │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

---

### Fase 1: Receber o Insumo

**O usuário pode trazer:**

- URL de artigo existente para otimizar
- Keyword ou tema para criar artigo novo
- Ambos (keyword + artigo existente)

**Se for artigo existente, colete:**
- O texto completo ou URL
- A keyword foco (pergunte se não for óbvia pelo texto)

**Se for criação nova:**
- Palavra-chave principal (obrigatório)
- Categoria do portal (inferir se não informado)
- Serviço Resolvvi relacionado (inferir pela keyword)

**Categorias do Portal:**

| Categoria | URL Base | Serviço Resolvvi | Taxa |
|-----------|----------|------------------|------|
| Problemas com voo | /problemas-com-voo/ | Indenização voo | 35% |
| Nome negativado | /nome-negativado/ | Indenização negativação | 40% |
| Direito previdenciário | /direito-previdenciario/ | Restituição INSS | 30% |
| Planejamento financeiro | /planejamento-financeiro/ | Lead gen | — |
| Dicas de viagem | /dicas-de-viagem/ | Lead gen/topo | — |
| Direito do consumidor | /direito-do-consumidor/ | Educativo | — |
| Corte de serviço essencial | /corte-de-servico/ | Antigo serviço da Resolvvi, não atendemos mais | — |

---

### Fase 2: Identificar a Keyword Foco

**Se o usuário não forneceu a keyword:**

1. Analise o H1 e o lead do artigo existente
2. Identifique o termo mais específico que o leitor pesquisaria para chegar neste artigo
3. Regras para escolha da keyword foco:
   - Deve ser o que alguém digita no Google antes de clicar no artigo
   - Prefira long-tail específico a termos genéricos demais
   - O H1 atual do artigo geralmente contém a keyword ou dela se aproxima

**Critérios de confirmação da keyword foco:**
- Aparece ou deveria aparecer no H1?
- Um leitor que chegou via busca orgânica provavelmente pesquisou exatamente isso?
- Há volume de busca razoável para o termo?

**Declare a keyword foco explicitamente antes de prosseguir:**
> "Keyword foco identificada: [keyword]. Confirmação necessária antes de continuar?"

---

### Fase 3: Pesquisa SERP + Scan GEO

Execute sequencialmente usando `web_search`:

**Bloco 1 — Entender a SERP:**
```
1. "[keyword foco]"                              → Analisar os 5 primeiros resultados
2. "[keyword foco] indenização" ou "[keyword foco] direitos"  → Contexto transacional
3. "[keyword foco] site:portal.resolvvi.com"     → Canibalização interna
4. "[keyword foco] site:gov.br OR site:anac.gov.br OR site:planalto.gov.br"  → Fontes oficiais
```

**Bloco 2 — Análise do Top 1 Orgânico:**

Para o resultado número 1, identifique e registre:

| Elemento | O que o top 1 faz | O que a Resolvvi pode fazer diferente |
|----------|-------------------|---------------------------------------|
| H1 | [título deles] | [nossa versão mais específica] |
| Lead | [como abrem] | [nossa resposta mais direta] |
| Subtópicos H2 | [lista dos H2s] | [H2s que eles não cobrem] |
| Comprimento | [estimativa de palavras] | [nossa meta] |
| Schema | [FAQ/HowTo/Article] | [o que implementar] |
| Dados/números | [quais usam] | [quais temos que eles não têm] |
| Ângulo único | [o que os diferencia] | [o que só a Resolvvi pode oferecer] |

**Bloco 3 — Scan GEO (Motores de IA Generativa):**

Verifique se o artigo deve ser otimizado para ser citado por IA (ChatGPT, Perplexity, Google AI Overviews). Aplique os critérios de `references/geo-aeo-guide.md`:

- A resposta para a keyword foco aparece nos primeiros 60 palavras?
- Há pelo menos um dado numérico específico com fonte nos primeiros dois parágrafos?
- O artigo cobre múltiplas facetas da query (sinônimos, variações)?
- Existe FAQ com perguntas em linguagem natural (como alguém perguntaria a uma IA)?

**Output da Fase 3:**
```
## Resumo SERP: [keyword foco]

### Top 1: [domínio]
- Tipo de conteúdo: [guia/lista/FAQ]
- Pontos fortes: [lista]
- Pontos fracos ou ausentes: [lista]

### O que só a Resolvvi pode adicionar:
- [dado, caso ou informação exclusiva 1]
- [dado, caso ou informação exclusiva 2]
- [dado, caso ou informação exclusiva 3]

### Gaps de GEO:
- [o que falta para ser citado por IA]
```

---

### Fase 4: Diagnóstico do Artigo (se otimização)

Se estiver otimizando um artigo existente, execute o diagnóstico completo usando `references/article-diagnostic.md`.

**Output obrigatório — Relatório de Diagnóstico:**

```
## Diagnóstico: [título do artigo]

### Pontuação geral: [X/10]

### Problemas críticos (resolver antes de publicar):
- [ ] [problema 1]
- [ ] [problema 2]

### Problemas médios (resolver na otimização):
- [ ] [problema 3]

### Oportunidades (melhorias que aumentam ranking):
- [ ] [oportunidade 1]

### Keyword foco atual: [keyword identificada]
### Keyword foco recomendada: [keyword se diferente]
```

---

### Fase 5: Escrita ou Reescrita do Artigo

**Antes de escrever:**
1. Leia `references/voice-tone.md` — tom e registro Resolvvi
2. Identifique o framework correto pelo tipo de artigo:

| Tipo | Framework | Arquivo |
|------|-----------|---------|
| "O que é X?" | Educacional Progressivo | `references/educacional-progressivo.md` |
| "Como fazer X?" | Guia Prático | `references/guia-pratico.md` |
| "Tenho direito a X?" / indenização | Qualificação de Direito | `references/qualificacao-direito.md` |
| "Qual o melhor X?" | Comparativo | `references/comparativo.md` |
| Dicas / listas | Listicle Educativo | `references/listicle-educativo.md` |

3. Consulte `references/sitemap-completo.md` para internal linking
4. Aplique o padrão de CTA de `references/cta-portal-guide.md`

**Estrutura obrigatória do artigo:**

```markdown
# [H1 com keyword foco + promessa de valor]

[Lead: 2-3 parágrafos]
Parágrafo 1: Resposta direta ao título em 1-2 frases
Parágrafo 2: Contexto do problema validando a situação do leitor
Parágrafo 3: CTA sem emoji — texto de ação + benefício + risco zero

## [H2 — definição ou contexto]

[2-4 parágrafos curtos]

## [H2 — causas ou contexto legal]

[Conteúdo com referência legal acessível]

## [H2 — seus direitos ou como funciona]

[Tabela de cenários se múltiplos casos]

CTA intermediário (texto, sem emoji)

## [H2 — quanto você pode receber ou valores e prazos]

[Tabela com valores em R$ e prazos]

[Caso real de cliente com nome, situação, agravante e valor]

---

Leia também no Portal da Resolvvi:
- [Título do artigo relacionado 1](URL do sitemap)
- [Título do artigo relacionado 2](URL do sitemap)
- [Título do artigo relacionado 3](URL do sitemap)

---

## Como a Resolvvi pode ajudar

[Explicação do processo + diferenciais em prosa]

## [H2 — Tabela comparativa — opcional mas recomendada]

| Critério | Modo Convencional | Com a Resolvvi |
|----------|-------------------|----------------|
| Custo inicial | Pode haver cobrança | Zero |
| Taxa | Variável | 35% ou 40% fixo |
| Processo | Presencial/burocrático | 100% digital |
| Prazo | Incerto | Acompanhamento transparente |
| Risco | Você arca sozinho | Só paga se ganhar |

## Exija seus direitos

[CTA final em prosa — 2-3 diferenciais + ação]

## Perguntas frequentes sobre [tema]

### [Pergunta 1 em linguagem natural]?

[Resposta em 2-4 linhas]

[5-7 perguntas total]
```

**O que só a Resolvvi pode escrever — aplique sempre:**

Leia `references/resolvvi-differentiation.md` para os dados, casos e perspectivas exclusivos da Resolvvi que nenhum concorrente pode replicar. Cada artigo deve ter pelo menos um elemento que só a Resolvvi poderia escrever:

- Dado interno de casos reais (volume, taxas, valores típicos)
- Perspectiva da equipe jurídica Resolvvi sobre o tema
- Exemplo de situação que a Resolvvi resolveu para um cliente real
- Informação processual específica do modelo Resolvvi

---

### Fase 6: Revisão Final

Execute `references/anti-ai-rules.md` e `references/article-diagnostic.md` como checklist.

**Checklist de saída:**

```
REGRAS ABSOLUTAS
□ Zero emojis
□ Zero travessões (—)
□ Zero listas soltas (toda lista tem frase introdutória)
□ Zero frases de AI slop (ver references/anti-ai-rules.md)
□ Zero parágrafos com mais de 5 linhas

ESTRUTURA
□ H1 contém keyword foco
□ Lead responde ao título nas primeiras 2 frases
□ CTA antes da metade do artigo
□ H2s são descritivos e específicos (não genéricos)
□ FAQ com 5-7 perguntas em linguagem natural

CONTEÚDO
□ Valores em R$ específicos (não "um bom valor")
□ Prazos específicos (não "em alguns dias")
□ Referência legal quando aplicável
□ Pelo menos 1 tabela (cenários ou comparativo)
□ Caso real de cliente com nome, situação e valor
□ Pelo menos 3 internal links do sitemap

TOM RESOLVVI
□ Usa "você" direto
□ Valida o problema antes de resolver
□ Resolvvi aparece naturalmente (não como anúncio)
□ Sem jargão jurídico isolado (sempre acompanha explicação)

SEO + GEO
□ Keyword foco no H1, lead e pelo menos 2 H2s
□ Keyword foco no primeiro parágrafo do lead
□ Resposta direta nos primeiros 60 palavras (GEO)
□ FAQ com perguntas em linguagem de busca por voz
□ Meta description sugerida (≤155 caracteres)
□ Schema markup sugerido (Article, FAQPage, HowTo)
□ Entre 1.500-2.500 palavras

INTERNAL LINKING
□ 3 a 7 links internos distribuídos ao longo do artigo
□ Bloco "Leia também" no meio do artigo
□ Anchor texts variados (não repetir sempre o mesmo)
□ Links para serviços www.resolvvi.com quando aplicável
```

---

## Outputs do Workflow Completo

**OUTPUT 1 — Resumo SERP (Fase 3)**
**OUTPUT 2 — Diagnóstico do Artigo (Fase 4, se otimização)**
**OUTPUT 3 — Artigo Completo (Fase 5)**
**OUTPUT 4 — Metadados SEO**
```
Title tag: [Keyword]: [complemento] | Resolvvi
Meta description: [≤155 caracteres respondendo diretamente ao H1]
Slug: /[keyword-slug]/
Schema recomendado: [Article + FAQPage / HowTo]
Internal links incluídos: [lista de URLs usadas]
```

---

## Modos de Execução

**Modo A: Criação completa**
```
User: "Crie um artigo sobre [keyword]"
→ Fases 1-6
→ Entregar: Resumo SERP + Artigo completo + Metadados
```

**Modo B: Otimização de artigo existente**
```
User: "Otimize este artigo: [URL ou texto]"
→ Fases 1-6 (com Diagnóstico na Fase 4)
→ Entregar: Diagnóstico + Artigo revisado + Metadados
```

**Modo C: Só diagnóstico**
```
User: "Diagnostique este artigo: [URL ou texto]"
→ Fases 1-4
→ Entregar: Relatório de diagnóstico + Resumo SERP
```

**Modo D: Só pesquisa SERP**
```
User: "Pesquise a SERP para [keyword]"
→ Fases 1-3
→ Entregar: Resumo SERP com gaps e oportunidades
```

---

## Dados da Resolvvi (Usar Sempre que Relevante)

**Diferenciais:**
- Processo 100% digital, sem sair de casa
- Sem custo inicial, só paga se ganhar
- Taxa fixa e transparente: 35% (voo/INSS) ou 40% (negativação)
- Taxa de sucesso: mais de 90% dos casos
- Mais de R$ 100 milhões recuperados para clientes
- Mais de 20.000 casos resolvidos

**Reputação:**
- Nota 4.9 no Google
- Nota 9.2 no Reclame AQUI

**Valores típicos de indenização:**
- Problemas com voo: R$ 2.000 a R$ 10.000 (casos especiais até R$ 80.000)
- Nome negativado: R$ 4.000 a R$ 10.000
- INSS acima do teto: varia conforme contribuições e tempo

**CTAs padrão (sem emoji):**
- "Avalie seu caso grátis com a Resolvvi — só pague se ganhar."
- "Verifique sua elegibilidade agora: é gratuito e sem compromisso."
- "Descubra quanto você pode recuperar — 100% digital, sem burocracia."

---

## Referências

### Sempre carregar:
- `references/voice-tone.md` — Voz e tom Resolvvi
- `references/anti-ai-rules.md` — Regras anti-slop, anti-travessão, anti-lista solta
- `references/sitemap-completo.md` — Todos os URLs do portal e do site para internal linking
- `references/cta-portal-guide.md` — Como fazer CTAs no portal sem emoji

### Carregar na Fase 3 (SERP + GEO):
- `references/geo-aeo-guide.md` — Guia de otimização para motores de IA generativa

### Carregar na Fase 4 (Diagnóstico):
- `references/article-diagnostic.md` — Mapa completo do que pode estar errado

### Carregar na Fase 5 (Escrita):
- `references/resolvvi-differentiation.md` — O que só a Resolvvi pode escrever
- `references/post-template.md` — Template de estrutura
- Framework narrativo aplicável:
  - `references/educacional-progressivo.md`
  - `references/guia-pratico.md`
  - `references/qualificacao-direito.md`
  - `references/comparativo.md`
  - `references/listicle-educativo.md`

# Site Optimizer Resolvvi — Skill de Otimização do www.resolvvi.com

Skill para otimização e diagnóstico de páginas de serviço do www.resolvvi.com. Diferente do portal (informacional), o site é transacional: cada página deve converter visitante em avaliação de caso.

---

## Como Acionar

```
/site-optimizer-resolvvi otimizar: https://www.resolvvi.com/problema-com-voo/voo-cancelado/
/site-optimizer-resolvvi diagnosticar: https://www.resolvvi.com/nome-negativado-indevidamente/
/site-optimizer-resolvvi serp: "voo cancelado indenização"
/site-optimizer-resolvvi consistencia: full
/site-optimizer-resolvvi concorrentes: "voo cancelado"
```

---

## Modos de Operação

| Modo | Comando | O que faz |
|------|---------|-----------|
| A | `otimizar: [URL]` | Workflow completo: diagnóstico + SERP + reescrita + revisão |
| B | `diagnosticar: [URL]` | Só diagnóstico (8 blocos), sem reescrita |
| C | `serp: "[keyword]"` | Só pesquisa SERP top 15 + análise de concorrentes |
| D | `consistencia: full` | Auditoria de consistência de marca em todo o site |
| E | `concorrentes: "[nicho]"` | Análise de lacunas vs. voetranquilo, liberfly e outros |

---

## WORKFLOW COMPLETO (Modo A — Otimização)

### FASE 1: Receber e Classificar o Insumo

Se receber URL: buscar a página.
Se receber keyword: identificar a URL mais relevante do sitemap em `references/sitemap-site.md`.
Se receber texto direto: classificar qual tipo de página é (hub de categoria, sub-página de situação, página por companhia/banco, glossário).

**Classificação obrigatória:**
- Hub de categoria: `/problema-com-voo/`, `/nome-negativado-indevidamente/`, `/restituicao-inss/`, `/bloqueio-de-redes-sociais/`
- Sub-página de situação: `/voo-cancelado/`, `/extravio-de-bagagem/`, `/danos-morais-por-negativacao-indevida/`
- Sub-página por empresa: `/voo-cancelado-da-latam/`, `/bradesco/`, `/caixa-economica-federal/`
- Glossário: `/glossario/[letra]/[termo]/`
- Institucional: `/como-funciona/`, `/quanto-a-resolvvi-cobra/`

---

### FASE 2: Keyword Foco + Análise de Intent

**2.1 Identificar keyword foco:**
- Extrair do H1 atual
- Verificar se corresponde à URL slug
- Confirmar se é a keyword de maior volume para aquela página (via análise SERP)

**2.2 Classificar intent:**
- Transacional puro: "processar companhia aérea", "contratar advogado voo cancelado"
- Transacional-informacional: "voo cancelado indenização", "nome negativado banco indevido"
- Informacional com CTA: "o que fazer voo cancelado", "como saber se tenho direito restituição INSS"
- Navegacional: "Resolvvi voo cancelado", "Resolvvi nome negativado"

**2.3 Verificar canibalização com portal:**
Antes de otimizar, verificar se portal.resolvvi.com tem artigo cobrindo a mesma keyword. Se sim, definir:
- Qual URL é a canônica para a keyword (geralmente o site para intent transacional)
- Se o artigo do portal deve ser redirected ou diferenciado

---

### FASE 3: SERP Top 15 + Análise de Concorrentes

Buscar a keyword foco no Google e analisar as 15 primeiras posições orgânicas.

**Para cada resultado nos top 5, identificar:**

1. **H1 e estrutura de título** — como a concorrência está formulando o gancho
2. **Número de H2s** — quantas seções cobrem
3. **FAQ presente** — sim ou não, quantas perguntas
4. **Valores de indenização mencionados** — se sim, quais
5. **Tipos de schema** — verificar via ferramenta de rich results ou source
6. **Data de atualização visível** — quando foi atualizado pela última vez
7. **Palavra estimada** — conteúdo curto (<1.500), médio (1.500-3.000) ou longo (3.000+)

**Análise específica para o top 1:**

Responder:
- O que o top 1 faz que a página atual da Resolvvi NÃO faz?
- Quais sub-queries o top 1 cobre que a Resolvvi não cobre?
- O top 1 menciona valores numéricos que a Resolvvi não menciona?
- O top 1 tem conteúdo sobre casos específicos (por companhia, por aeroporto, por perfil de passageiro)?

**Verificar no arquivo `references/competitor-analysis.md`:**
Consultar as lacunas já mapeadas de VoeTranquilo e Liberfly. Identificar se alguma delas se aplica à keyword em questão.

---

### FASE 4: Diagnóstico Completo (8 Blocos)

Aplicar o mapa completo de `references/site-diagnostic.md`.

**Saída obrigatória do diagnóstico:**

```
DIAGNÓSTICO — [URL]
Keyword foco: [keyword]
Intent: [transacional / transacional-informacional / informacional]
Data de última atualização visível: [data ou "não exibida"]

PONTUAÇÃO POR BLOCO:
Bloco 1 (Keyword/Intent): [X]/10
Bloco 2 (Estrutura/Lead): [X]/10
Bloco 3 (Conteúdo/Profundidade): [X]/14
Bloco 4 (Tom/Voz): [X]/10
Bloco 5 (Regras Absolutas): [OK/FALHOU — detalhar o que falhou]
Bloco 6 (Consistência de Marca): [X]/10
Bloco 7 (SEO Técnico): [X]/14
Bloco 8 (GEO): [X]/12

TOTAL: [X]/80

CLASSIFICAÇÃO: [Excelente / Bom / Regular / Fraco / Bloqueado]

PROBLEMAS CRÍTICOS (resolver antes de publicar):
1. [problema]
2. [problema]

OPORTUNIDADES DE MELHORIA:
1. [oportunidade]
2. [oportunidade]

DIAGNÓSTICO DE QUEDA (se aplicável):
Vetor mais provável: [número e nome do vetor de ranking-drop-framework.md]
Evidência: [o que sustenta esse diagnóstico]
```

---

### FASE 5: Auditoria de Consistência de Marca

**Antes de reescrever qualquer página, verificar:**

Consultar `references/brand-consistency.md` e executar o checklist completo:

1. A taxa do serviço principal está correta?
   - Problema com Voo: 35%
   - Nome Negativado: 40%
   - Restituição INSS: 30%
   - Bloqueio de Redes Sociais: 30%

2. A página menciona os 4 produtos ou ao menos referencia outros serviços da Resolvvi em prosa?

3. Os dados de credibilidade estão atualizados?
   - Correto: 35.000+ casos, R$ 150 milhões, 90%+ sucesso
   - Desatualizado: 20.000 casos, R$ 100 milhões (não usar)

4. Há referência a "zero cobrança antecipada" / "só paga se ganhar"?

5. A URL usada é a canônica? (singular, não plural)

**Se encontrar inconsistência:** documentar antes de reescrever e corrigir na reescrita.

---

### FASE 6: Reescrita ou Otimização

Com base no diagnóstico e na análise SERP, produzir a versão otimizada da página.

**Estrutura padrão para páginas de serviço (sub-páginas):**

```
[H1]: [Keyword em forma de problema/pergunta] + [benefício ou solução implícita]

[Lead: 2 parágrafos]
- Parágrafo 1: Resposta direta à intent em 60 palavras (dado + quem tem direito + valor aproximado + prazo)
- Parágrafo 2: Ângulo exclusivo Resolvvi (dado interno ou perspectiva da equipe jurídica)

[CTA Tipo 1 — posição: após lead]

[H2: O que é considerado [problema] segundo a lei]
- Definição clara, lei ou resolução citada
- Diferença de casos que geram vs. não geram indenização

[H2: Quais são seus direitos quando [problema] acontece]
- Direitos imediatos (assistência material: alimentação, comunicação, hospedagem)
- Direito à indenização (danos morais)
- Citar CDC, ANAC Resolução 400 ou lei específica

[H2: Como a Justiça define o valor da indenização]
- Tabela ou lista de valores típicos por tipo de agravante
- Casos específicos com valores (caso representativo da Resolvvi)
- Diferença entre proposta administrativa da empresa vs. valor do juizado

[H2: O que fazer imediatamente — passo a passo]
- Passo 1: [ação concreta]
- Passo 2: [ação concreta]
- Passo 3: [ação concreta]
- (máx. 5 passos, cada passo com frase introdutória antes da lista)

[CTA Tipo 2 — posição: após passo a passo]

[H2: [Sub-caso específico 1] — ex: "Cancelamento com aviso antecipado"]
[H2: [Sub-caso específico 2] — ex: "Cancelamento por mau tempo"]
[H2: [Sub-caso específico 3] — ex: "Cancelamento com agravantes"]

[Bloco "Leia também no Site da Resolvvi"] ← linkagem interna, 3-5 links

[H2: Como a Resolvvi atua nesse tipo de caso]
- Processo em prosa (não lista solta): da avaliação ao recebimento
- Dado de prazo médio de resolução
- Transparência de taxa (taxa correta do serviço)

[## Avalie seu caso] ← seção obrigatória, não renomear
- Parágrafo empático
- Diferenciais em prosa
- CTA Tipo 1

[## Perguntas frequentes] ← FAQ com schema
- Mínimo 8 perguntas
- Linguagem conversacional
- Cobrir todas as sub-queries identificadas na SERP
```

**Regras de escrita obrigatórias:**
- Zero travessões (—) — verificar `references/anti-ai-rules.md`
- Zero emojis
- Zero listas sem frase introdutória
- Zero frases de AI slop
- Parágrafos máx. 5 linhas
- Taxa correta para o serviço da página
- Data de atualização visível no início: "Atualizado em [mês] de [ano]"

---

### FASE 7: Revisão Final

Execute o checklist completo antes de entregar:

**Checklist de 30 critérios:**

*Keyword e Intent:*
- [ ] Keyword foco está no H1 de forma natural
- [ ] Intent satisfeita nos primeiros 2 parágrafos
- [ ] URL slug contém a keyword

*Estrutura:*
- [ ] H1 único
- [ ] Hierarquia H1 > H2 > H3 sem pulos
- [ ] Table of contents presente (se 1.500+ palavras)
- [ ] Mínimo 5 sub-queries cobertas

*Conteúdo:*
- [ ] Resposta direta de 60 palavras no início
- [ ] Dado proprietário Resolvvi citado
- [ ] Jurisprudência ou regulamentação citada (STJ, ANAC, CDC)
- [ ] Valor de indenização com faixa numérica específica
- [ ] Caso representativo com nome, profissão, valor, prazo
- [ ] Data de atualização visível

*Regras absolutas:*
- [ ] Zero travessões (—) — busca executada no texto
- [ ] Zero emojis — busca executada no texto
- [ ] Zero listas sem frase introdutória com ":"
- [ ] Zero frases de AI slop — lista verificada
- [ ] Zero conclusão genérica

*Consistência de marca:*
- [ ] Taxa do serviço está correta
- [ ] Dados de credibilidade atualizados (35.000+, R$150M, 90%+)
- [ ] "Só paga se ganhar" presente
- [ ] Pelo menos 2 produtos Resolvvi mencionados

*SEO técnico:*
- [ ] Meta title 50-60 caracteres com keyword + Resolvvi
- [ ] Meta description com keyword + benefício + ação
- [ ] Schema LegalService implementado (ou indicado para dev)
- [ ] Schema FAQPage implementado (ou indicado para dev)
- [ ] 3-7 links internos para sitemap em `references/sitemap-site.md`
- [ ] 1-2 links externos para fonte autoritativa (ANAC, STJ, CDC)

*CTAs:*
- [ ] CTA após lead (primeiros 3 parágrafos)
- [ ] CTA após seção de valores
- [ ] Seção "Avalie seu caso" antes do FAQ
- [ ] Nenhum CTA usa emoji ou travessão

---

## Modo D — Auditoria de Consistência do Site Inteiro

Quando acionado com `consistencia: full`, executar:

1. Listar todas as páginas do sitemap em `references/sitemap-site.md`
2. Para cada página de serviço (não institucional), verificar:
   - Taxa mencionada está correta?
   - Quantos produtos são mencionados (1, 2, 3 ou 4)?
   - Dados de credibilidade estão atualizados?
3. Produzir relatório com:
   - Tabela de páginas por status: OK / Corrigir taxa / Adicionar produtos / Dados desatualizados
   - Lista prioritária de correções (começar pelas páginas de maior tráfego)
   - Páginas com URL canônica errada (plural)

**Correções prioritárias identificadas:**
- `/quanto-a-resolvvi-cobra/` — corrigir INSS de 35% para 30% e Redes Sociais de 35-40% para 30%
- Páginas que mencionam apenas voo e nome negativado — adicionar INSS e redes sociais em prosa
- Página com URL `/bloqueios-de-redes-sociais/` — redirecionar para `/bloqueio-de-redes-sociais/`
- Página com URL `/restituicoes-inss/` — redirecionar para `/restituicao-inss/`

---

## Modo E — Análise de Concorrentes

Quando acionado com `concorrentes: "[nicho]"`, consultar `references/competitor-analysis.md` e:

1. Listar o que VoeTranquilo e Liberfly têm para aquele nicho que a Resolvvi não tem
2. Identificar keywords que eles ranqueiam e a Resolvvi não cobre
3. Sugerir 3 páginas novas para criar e 3 páginas existentes para expandir
4. Identificar o diferencial da Resolvvi que pode ser usado como argumento de autoridade

---

## Referências

| Arquivo | Uso |
|---------|-----|
| `references/sitemap-site.md` | Linkagem interna — consultar em toda reescrita |
| `references/brand-consistency.md` | Taxas corretas, 4 produtos, dados atualizados |
| `references/site-diagnostic.md` | Mapa de diagnóstico em 8 blocos |
| `references/anti-ai-rules.md` | Regras: sem travessão, sem emoji, sem listas soltas, sem slop |
| `references/cta-site-guide.md` | CTAs de conversão para páginas de serviço |
| `references/competitor-analysis.md` | O que VoeTranquilo e Liberfly fazem — lacunas e diferenciais |
| `references/ranking-drop-framework.md` | 7 vetores de queda + protocolo de diagnóstico rápido |
| `references/geo-aeo-site.md` | Otimização para IA Generativa (GEO/AEO) |

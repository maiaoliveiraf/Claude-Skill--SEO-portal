# Mapa de Diagnóstico de Artigos — Portal Resolvvi

Use este arquivo na Fase 4 do workflow para diagnosticar artigos existentes antes da otimização.

---

## Como Usar

Para cada artigo, execute os 7 blocos de diagnóstico abaixo. Pontue cada item e gere o relatório de diagnóstico.

**Escala de pontuação:**
- 2 pontos: OK, sem necessidade de mudança
- 1 ponto: Precisa de ajuste
- 0 pontos: Problema crítico, precisa de reescrita

---

## Bloco 1: Keyword e Intenção de Busca (peso alto)

| Critério | Verificação | Pontos |
|----------|-------------|--------|
| H1 contém a keyword foco | Está explicitamente no H1? | 0-2 |
| Keyword aparece no lead (primeiros 100 words) | Não pode faltar | 0-2 |
| H1 responde à search intent | O título é exatamente o que alguém pesquisaria? | 0-2 |
| Ausência de canibalização interna | Existe outro artigo do portal para a mesma keyword? | 0-2 |
| Slug contém a keyword | A URL tem a keyword foco? | 0-2 |

**Problemas comuns:**
- H1 vago ("Tudo sobre bagagem extraviada" em vez de "Bagagem Extraviada: O Que Fazer e Seus Direitos")
- Keyword foco diferente do que o leitor pesquisaria (ex: artigo sobre "extravio de bagagem" com H1 focando em "mala perdida")
- Dois artigos do portal competindo pelo mesmo termo

---

## Bloco 2: Estrutura e Lead (peso alto)

| Critério | Verificação | Pontos |
|----------|-------------|--------|
| Lead responde ao H1 nas primeiras 2 frases | Sem enrolação | 0-2 |
| Lead não começa com frase genérica de IA | Ver `references/anti-ai-rules.md` | 0-2 |
| CTA aparece antes da metade do artigo | Não pode ser só no final | 0-2 |
| H2s são descritivos e específicos | Não são genéricos como "Considerações" | 0-2 |
| Sequência lógica de H2s (problema → contexto → direito → valor → solução) | | 0-2 |

**Problemas comuns:**
- Lead começa com "Você já se perguntou..." ou "Nos dias de hoje..."
- Primeiro CTA só aparece no penúltimo parágrafo
- H2s sem keyword secundária: "O que fazer?" em vez de "O que fazer quando seu voo é cancelado?"
- Artigo sem seção de "Como a Resolvvi pode ajudar"

---

## Bloco 3: Conteúdo e Profundidade (peso alto)

| Critério | Verificação | Pontos |
|----------|-------------|--------|
| Valores em R$ específicos | Não usa "um bom valor" | 0-2 |
| Prazos específicos | Não usa "em alguns dias" | 0-2 |
| Referência legal presente quando aplicável | CDC, ANAC, Lei nomeada | 0-2 |
| Pelo menos 1 tabela (cenários ou comparativo) | | 0-2 |
| Caso real de cliente com nome, situação e valor | | 0-2 |
| Comprimento adequado: 1.500-2.500 palavras | | 0-2 |
| FAQ com 5-7 perguntas ao final | | 0-2 |

**Problemas comuns:**
- Valores vagos: "pode receber uma indenização significativa"
- Prazos vagos: "em alguns meses"
- Sem tabela comparativa (Resolvvi vs. convencional)
- Sem caso real de cliente
- Artigo com menos de 1.000 palavras
- FAQ com menos de 5 perguntas ou perguntas que ninguém faria

---

## Bloco 4: Tom e Voz Resolvvi (peso médio)

| Critério | Verificação | Pontos |
|----------|-------------|--------|
| Usa "você" direto, não terceira pessoa | | 0-2 |
| Valida o problema antes de apresentar solução | | 0-2 |
| Linguagem acessível (explica jargão jurídico) | | 0-2 |
| Zero frases de AI slop | Ver lista em `references/anti-ai-rules.md` | 0-2 |
| Parágrafos com no máximo 5 linhas | | 0-2 |

**Problemas comuns:**
- Falar em terceira pessoa: "O consumidor deve..." em vez de "Você deve..."
- Jargão jurídico sem explicação: "ação declaratória" sem definir o que é
- Frases de 8+ linhas sem quebra
- Tom formal demais (parece petição judicial)

---

## Bloco 5: Regras Absolutas (peso crítico — qualquer falha = 0)

| Critério | Verificação | Status |
|----------|-------------|--------|
| Zero travessões (—) | Buscar o caractere "—" no texto | OK / FALHA |
| Zero emojis | Incluindo 👉 | OK / FALHA |
| Zero listas sem frase introdutória | Toda lista tem ":"antes dos itens? | OK / FALHA |
| Zero conclusões genéricas | "Em suma", "Para concluir"... | OK / FALHA |

Se qualquer item estiver em FALHA, o artigo não pode ser publicado até correção.

---

## Bloco 6: SEO Técnico (peso médio)

| Critério | Verificação | Pontos |
|----------|-------------|--------|
| Keyword foco no H1 | | 0-2 |
| Keyword foco no primeiro parágrafo | | 0-2 |
| Keyword foco em pelo menos 2 H2s | | 0-2 |
| Pelo menos 3 internal links para outros artigos do portal | | 0-2 |
| Pelo menos 1 link para serviço no www.resolvvi.com | | 0-2 |
| Bloco "Leia também" com 3 links no meio do artigo | | 0-2 |
| Imagem com alt text contendo keyword | | 0-2 |

**Problemas comuns:**
- Menos de 3 links internos
- Todos os links concentrados no final
- Nenhum link para www.resolvvi.com (página de serviço)
- Bloco "Leia também" ausente

---

## Bloco 7: GEO — Otimização para IA Generativa (peso médio)

| Critério | Verificação | Pontos |
|----------|-------------|--------|
| Resposta direta à keyword nos primeiros 60 palavras | | 0-2 |
| Pelo menos 1 dado numérico com fonte nos primeiros 2 parágrafos | | 0-2 |
| FAQ com perguntas em linguagem natural (como se fala com IA) | | 0-2 |
| Schema FAQ implementado (ou recomendado) | | 0-2 |
| Artigo cobre o tópico de múltiplos ângulos (query fan-out) | | 0-2 |
| Entidade "Resolvvi" claramente definida no texto | | 0-2 |

**Problemas comuns:**
- Lead começa contextualizando em vez de respondendo diretamente
- FAQ com perguntas formais em vez de perguntas como um usuário faria a um chatbot
- Falta declarar explicitamente quem é a Resolvvi e o que faz (contexto para IA)
- Artigo cobre só um ângulo do tema (ex: apenas o aspecto legal, sem o prático)

---

## Template de Relatório de Diagnóstico

```markdown
## Diagnóstico: [Título do Artigo]
**URL:** [URL se existente]
**Keyword foco identificada:** [keyword]
**Data do diagnóstico:** [data]

---

### Pontuação por Bloco

| Bloco | Pontos | Máximo |
|-------|--------|--------|
| 1. Keyword e Intent | X | 10 |
| 2. Estrutura e Lead | X | 10 |
| 3. Conteúdo e Profundidade | X | 14 |
| 4. Tom e Voz | X | 10 |
| 5. Regras Absolutas | OK/FALHA | — |
| 6. SEO Técnico | X | 14 |
| 7. GEO | X | 12 |
| **TOTAL** | **X** | **70** |

---

### Problemas Críticos (resolver antes de publicar)
- [ ] [problema]

### Problemas Médios (resolver na otimização)
- [ ] [problema]

### Oportunidades de Melhoria
- [ ] [oportunidade]

### Keyword Foco Recomendada
[Manter atual / Mudar para: X — justificativa]

### Próximo Passo
[Reescrita completa / Otimização parcial / Apenas ajustes técnicos]
```

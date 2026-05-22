# Portal Optimizer — Resolvvi (Claude Code Skill)

Skill de otimização e criação de artigos para o Portal Resolvvi, integrada ao Claude Code.

## O que esta skill faz

Sistema end-to-end em 6 fases:

1. **Receber o insumo** — artigo existente (URL/texto) ou keyword para artigo novo
2. **Identificar a keyword foco** — análise automática do H1 e intent
3. **Pesquisa SERP + Scan GEO** — analisa os top 5 orgânicos e o que o top 1 está fazendo; verifica lacunas de otimização para IA generativa (ChatGPT, Perplexity, Google AI Overviews)
4. **Diagnóstico do artigo** — mapa completo de 7 blocos identificando o que está ruim (keyword, estrutura, conteúdo, tom, regras absolutas, SEO técnico, GEO)
5. **Escrita ou reescrita** — artigo completo com voz Resolvvi, internal linking pelo sitemap e CTA sem emoji
6. **Revisão final** — checklist de 25 critérios antes de publicar

## Regras absolutas aplicadas

- Zero emojis (inclusive nos CTAs)
- Zero travessões (—)
- Zero listas sem frase introdutória
- Zero frases de AI slop
- Zero conclusões genéricas

## Arquivos incluídos

### `portal-optimizer-resolvvi.skill`
Arquivo `.skill` pronto para uso direto no Claude Code. Coloque em `~/.claude/skills/` e chame com `/portal-optimizer-resolvvi`.

### `portal-optimizer-resolvvi/` (código-fonte)
A skill desempacotada para leitura e edição:

| Arquivo | Descrição |
|---------|-----------|
| `SKILL.md` | Skill principal com o workflow completo |
| `references/voice-tone.md` | Tom e voz da Resolvvi |
| `references/anti-ai-rules.md` | Regras: sem travessão, sem emoji, sem listas soltas, sem AI slop |
| `references/article-diagnostic.md` | Mapa de diagnóstico em 7 blocos com pontuação |
| `references/geo-aeo-guide.md` | Guia de otimização para IA generativa (GEO/AEO) |
| `references/cta-portal-guide.md` | Como fazer CTAs no portal sem emoji |
| `references/resolvvi-differentiation.md` | O que só a Resolvvi pode escrever |
| `references/sitemap-completo.md` | Todos os URLs do portal e site para internal linking |
| `references/post-template.md` | Template de estrutura do artigo |
| `references/qualificacao-direito.md` | Framework para artigos de indenização |
| `references/educacional-progressivo.md` | Framework para artigos "O que é X?" |
| `references/guia-pratico.md` | Framework para artigos "Como fazer X?" |
| `references/comparativo.md` | Framework para artigos comparativos |
| `references/listicle-educativo.md` | Framework para dicas e listas |

## Como instalar

```bash
# Copiar o arquivo .skill para a pasta de skills do Claude Code
cp portal-optimizer-resolvvi.skill ~/.claude/skills/
```

Depois use `/portal-optimizer-resolvvi` no Claude Code.

## Exemplos de uso

```
# Criar artigo novo
/portal-optimizer-resolvvi keyword: "bagagem extraviada LATAM indenização"

# Otimizar artigo existente
/portal-optimizer-resolvvi otimizar: https://portal.resolvvi.com/bagagem-extraviada/

# Só diagnóstico
/portal-optimizer-resolvvi diagnosticar: https://portal.resolvvi.com/nome-sujo-caduca-em-5-anos/

# Só pesquisa SERP
/portal-optimizer-resolvvi serp: "overbooking direitos passageiro"
```

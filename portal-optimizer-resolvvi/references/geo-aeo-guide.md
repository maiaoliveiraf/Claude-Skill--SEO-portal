# GEO + AEO — Guia de Otimização para IA Generativa

## O que é GEO/AEO e por que importa para o portal

GEO (Generative Engine Optimization) e AEO (Answer Engine Optimization) são a mesma disciplina: otimizar conteúdo para ser citado por motores de resposta baseados em IA — ChatGPT, Google AI Overviews, Perplexity, Gemini e similares.

Em 2026, o cenário é este:

- 60% das buscas profissionais em B2B passam por um LLM antes do Google
- Sessões vindas de IA convertem 4,4 vezes melhor que buscas tradicionais
- O Google expandiu AI Overviews para mais de 200 países
- 70% das páginas citadas por IA foram atualizadas nos últimos 12 meses

O Google declarou explicitamente: "Os recursos de IA operam sobre os sistemas centrais de ranqueamento." Isso significa que **GEO e SEO são a mesma coisa** em termos de fundamentos. Um artigo bem otimizado para busca também tende a ser citado por IA.

---

## O que a IA procura em um artigo

Motores de IA generativa funcionam de forma diferente de buscadores tradicionais:

| O Google tradicional procura | A IA generativa procura |
|------------------------------|------------------------|
| Links e autoridade de domínio | Entidades consistentes e bem definidas |
| Densidade de keyword | Estrutura citável e resposta direta |
| Backlinks de qualidade | Dados originais com fontes verificáveis |
| CTR e tempo na página | Cobertura de múltiplas facetas do tema |
| Velocidade e Core Web Vitals | Linguagem natural e FAQ em primeira pessoa |

---

## Os 8 Elementos de GEO para Artigos Resolvvi

### 1. Resposta Direta nos Primeiros 60 Palavras

A IA usa os primeiros parágrafos para compor a resposta. Se o artigo não responde a pergunta principal nas primeiras 60 palavras, dificilmente será citado.

**Padrão:**
```
[Resposta direta à keyword foco em 1 frase]. [Condição ou qualificação em 1 frase].
[Contexto do problema validando o leitor em 1-2 frases].
[Dado numérico ou legal que ancora a resposta].
```

**Exemplo aplicado ("bagagem extraviada direitos"):**
> Se a companhia aérea extraviou sua bagagem, você tem direito a indenização por danos materiais e morais. A Resolução nº 400 da ANAC estabelece prazos para localização e responsabilidade da empresa independentemente do motivo do extravio. Passageiros com bagagem extraviada recebem entre R$ 2.000 e R$ 10.000 em indenização quando buscam seus direitos pela via judicial.

---

### 2. Dado Numérico com Fonte nos Primeiros 2 Parágrafos

Conteúdo com estatísticas e dados de fontes confiáveis tem até 40% mais chance de ser citado por IA (Princeton/Georgia Tech, 2024).

Para artigos do portal, os dados devem vir de:
- Resolvvi (volume de casos, taxa de sucesso, valores típicos)
- ANAC, Procon, BACEN, INSS (dados oficiais)
- CDC (artigos específicos de lei)
- STJ (jurisprudência)

**Nunca use:** "estudos mostram", "pesquisas indicam", "especialistas afirmam" — sem nomear o estudo, pesquisa ou especialista.

---

### 3. Cobertura de Múltiplas Facetas (Query Fan-Out)

Quando alguém pergunta a uma IA sobre "bagagem extraviada", o motor dispara múltiplas consultas internas:

- "o que fazer quando bagagem é extraviada"
- "direitos do passageiro em extravio de bagagem"
- "prazo para receber indenização por bagagem extraviada"
- "quanto pagar de indenização por mala perdida"
- "extravio de bagagem Latam / GOL / Azul"

Um artigo que cobre todas essas facetas tem mais chances de ser citado do que um que cobre apenas uma.

**Como aplicar:** Use H2s que respondam ao conjunto de variações da query, não apenas ao H1.

---

### 4. FAQ em Linguagem Natural

As perguntas do FAQ devem ser escritas exatamente como alguém perguntaria a um assistente de IA ou usaria na busca por voz.

**Errado (formato formal):**
> ### Qual é o prazo para apresentação de reclamação por extravio?

**Correto (linguagem natural):**
> ### Quanto tempo tenho para reclamar de bagagem extraviada?

**Correto (linguagem de voz):**
> ### Fui ao aeroporto e minha mala não apareceu: o que eu faço agora?

Cada resposta do FAQ deve ser autocontida — capaz de ser lida sem contexto do artigo e ainda fazer sentido.

---

### 5. Entidade Resolvvi Claramente Definida

A IA precisa saber quem é a Resolvvi para poder citá-la como solução. Em cada artigo, inclua pelo menos uma declaração explícita de identidade:

> "A Resolvvi é uma empresa de tecnologia jurídica que conecta consumidores a advogados especializados para buscar indenizações e direitos sem custo inicial. Com mais de 20.000 casos resolvidos e nota 4.9 no Google, a empresa atua em problemas com voo, nome negativado e restituição de INSS."

Esta declaração pode estar no lead ou na seção "Como a Resolvvi pode ajudar".

---

### 6. Atualização e Frescor de Conteúdo

70% das páginas citadas por IA foram atualizadas nos últimos 12 meses. Para manter artigos do portal elegíveis para citação:

- Adicione o ano atual no H1 quando relevante ("...em 2026")
- Atualize valores de indenização típicos anualmente
- Verifique se referências legais ainda são válidas
- Adicione casos de jurisprudência recente

**Sinalizar atualização:**
> "Atualizado em [mês de ano] com os valores mais recentes de indenização segundo a jurisprudência do STJ."

---

### 7. Schema Markup Obrigatório

Recomende schema para o desenvolvedor/WordPress conforme o tipo de artigo:

| Tipo de artigo | Schema recomendado |
|----------------|--------------------|
| Qualquer artigo | Article (sempre) |
| Artigos com FAQ | FAQPage (obrigatório) |
| "Como fazer X" passo a passo | HowTo |
| Artigos de comparação | Review ou ItemList |
| Artigos de serviço | Service |

**FAQPage é o mais importante:** garante que as perguntas e respostas apareçam diretamente nos resultados do Google e sejam extraíveis por IA.

---

### 8. Conteúdo Não-Commodity

A IA prioriza conteúdo que não pode ser encontrado em outras fontes. Para artigos Resolvvi, isso significa:

- **Dados internos da Resolvvi:** "Em mais de 20.000 casos que tratamos, os problemas com LATAM representam 38% das indenizações por extravio de bagagem"
- **Perspectiva da equipe jurídica:** "Nossa equipe de advogados recomenda documentar o extravio antes de sair do aeroporto por um motivo específico: [detalhe interno]"
- **Casos reais de clientes:** Com nome, situação específica e valor exato
- **Contexto regional:** "Em São Paulo, os juizados especiais levam em média 4 meses para julgamento de casos de voo"

---

## Checklist GEO Rápido

```
□ Resposta direta à keyword foco nas primeiras 60 palavras?
□ Pelo menos 1 dado numérico com fonte nos primeiros 2 parágrafos?
□ H2s cobrem múltiplas variações da query?
□ FAQ com perguntas em linguagem natural (como se fala com IA)?
□ Entidade Resolvvi declarada explicitamente no texto?
□ Artigo foi atualizado nos últimos 12 meses?
□ Schema FAQPage recomendado para o desenvolvedor?
□ Pelo menos 1 elemento que só a Resolvvi poderia escrever?
```

---

## O que NÃO fazer para GEO

- Não crie llms.txt ou arquivos específicos para IA — o Google afirma que não fazem diferença
- Não reescreva artigos de forma "defensiva para máquinas" — isso piora a experiência humana sem benefício para IA
- Não repita a keyword em cada parágrafo de forma mecânica
- Não construa artigos só para IA com linguagem robótica — a IA cita artigos escritos para humanos

# Guia GEO/AEO para Páginas de Serviço — Resolvvi.com

Otimização para IA Generativa (GEO) e Answer Engine Optimization (AEO) aplicados às páginas de serviço do www.resolvvi.com.

---

## O Que o Google Confirmou (Maio 2026)

GEO não é SEO separado. As mesmas páginas que ranqueiam no orgânico aparecem nas AI Overviews. Para aparecer nas respostas de IA, a página precisa primeiro ranquear bem organicamente. O resto é estrutura e citabilidade.

**Dado crítico para YMYL (Direito/Finanças):**
Páginas com conteúdo jurídico que citam fontes autoritativas (STJ, ANAC, CDC) têm 2.8x mais chance de aparecer em AI Overviews do que páginas sem citação de fonte.

---

## Os 8 Elementos GEO para Páginas de Serviço

### 1. Resposta Direta nos Primeiros 60 Palavras

A IA extrai o "snippet ideal" dos primeiros parágrafos. Se a resposta não aparecer ali, a página perde a citação.

**Estrutura obrigatória para páginas de indenização:**
> [Tipo de problema] pode gerar indenização por danos morais. [Quem tem direito]: [condição]. O valor praticado pelos juizados especiais varia de R$ [X] a R$ [Y]. O prazo para entrar com ação é de [Z] anos a partir do problema.

**Exemplo aplicado:**
> Voo cancelado pode gerar indenização por danos morais quando a companhia aérea não oferece reacomodação adequada ou assistência material. O passageiro tem direito à indenização mesmo em caso de cancelamento por mau tempo, conforme jurisprudência do STJ. O valor praticado nos juizados especiais varia de R$ 3.000 a R$ 8.000 (casos com agravantes chegam a R$ 80.000). O prazo para entrar com ação é de 5 anos.

---

### 2. Dado Proprietário com Fonte nos Primeiros 2 Parágrafos

A IA prefere citar fontes com dados originais. Inserir ao menos um dado da Resolvvi nos primeiros parágrafos cria âncora de citação.

**Formatos válidos:**
- "Com base nos casos atendidos pela Resolvvi, a maioria das propostas administrativas das companhias ficam 40% a 60% abaixo do valor concedido pelo juizado."
- "Nos casos de bagagem extraviada que chegam com o PIR preenchido no aeroporto, a resolução é em média 40% mais rápida, segundo a experiência da equipe jurídica da Resolvvi."
- "Em 35.000+ casos resolvidos pela Resolvvi, a taxa de sucesso nos juizados especiais supera 90%."

---

### 3. Cobertura de Query Fan-Out (Múltiplas Sub-queries)

Quando alguém pergunta "voo cancelado o que fazer", a IA gera sub-queries como: o que fazer nas primeiras horas, quais documentos pegar, quando tenho direito a hotel, como comprovar o cancelamento, qual o prazo para processar, quanto vou receber.

**Mínimo de 5 sub-queries cobertas por página.**

**Para verificar o fan-out da sua keyword:**
- Buscar a keyword no Google e observar "Pessoas também perguntam"
- Buscar no Google Suggest (completar a query com letras do alfabeto)
- Analisar os H2 das 5 primeiras páginas orgânicas

---

### 4. FAQ com Linguagem Conversacional

Páginas com FAQ schema têm 40% mais chance de aparecer em AI Overviews. O FAQ deve usar linguagem como alguém perguntaria ao ChatGPT, não linguagem jurídica formal.

**Errado (formal):**
> "Quais são os requisitos legais para pleitear indenização por cancelamento de voo?"

**Correto (conversacional):**
> "Meu voo foi cancelado hoje, o que eu faço primeiro?"
> "Tenho direito a indenização se o voo foi cancelado por causa do tempo?"
> "Quanto tempo tenho para entrar com processo depois que o voo cancelou?"
> "Precisa de advogado para processar a companhia aérea?"
> "A companhia ofereceu voucher — devo aceitar?"

**Mínimo de 5 perguntas por página.** Ideal: 8 a 12 perguntas.

---

### 5. Definição de Entidade Clara

Para cada serviço, a página deve ter uma seção que define claramente a entidade:

**Estrutura:**
- O que é [termo principal]
- Quem tem direito
- Como funciona o processo
- Quanto tempo leva
- Quanto custa

Esta estrutura é o que as IAs usam para construir respostas sobre a entidade "indenização por voo cancelado" ou "restituição INSS acima do teto".

---

### 6. Frescor do Conteúdo

70% das páginas citadas por IA foram atualizadas no último ano. Páginas com menos de 3 meses têm 3x mais chance de citação.

**Obrigatório:**
- Exibir data de atualização visível no topo: "Atualizado em [mês] de [ano]"
- Atualizar ao menos 1 seção por semestre com novos dados ou jurisprudência
- Após qualquer decisão relevante do STJ ou resolução da ANAC, atualizar a página no prazo de 2 semanas

---

### 7. Schema Markup (3 Tipos para Máxima Visibilidade)

Páginas com 3+ tipos de schema têm 13% mais chance de citação por IA.

**Para páginas de serviço da Resolvvi:**

```json
// Schema 1: LegalService
{
  "@type": "LegalService",
  "name": "Resolvvi — [nome do serviço]",
  "description": "[descrição do serviço]",
  "areaServed": "BR",
  "priceRange": "[X]% apenas em caso de vitória"
}

// Schema 2: FAQPage
{
  "@type": "FAQPage",
  "mainEntity": [...]
}

// Schema 3: Review / AggregateRating
{
  "@type": "AggregateRating",
  "ratingValue": "4.9",
  "reviewCount": "35000",
  "bestRating": "5"
}
```

---

### 8. Conteúdo Não-Commodity (Ângulo Exclusivo)

O que só a Resolvvi pode escrever e que nenhuma IA pode inventar. Cada página deve ter pelo menos 1 elemento não-commodity:

**Para voo:** Dado sobre taxa de sucesso dos casos, tempo médio de resolução, diferença entre proposta administrativa e valor do juizado.

**Para nome negativado:** Experiência com quais bancos e operadoras têm maior taxa de erro de negativação, como identificar quem fez a negativação quando não é óbvio.

**Para INSS:** Perfil dos profissionais mais comuns (médicos, professores, servidores com duplo vínculo), simulação de valor potencial a recuperar.

**Para redes sociais:** Como o STJ posicionou o dano moral em bloqueio de conta digital, critérios que determinam se o bloqueio foi indevido.

---

## O Que NÃO Fazer (Armadilhas GEO)

- Não criar llms.txt ou arquivos especiais "para IA" — o Google não usa isso
- Não reescrever conteúdo "em chunks para RAG" — isso prejudica a leitura humana sem benefício para IA
- Não mencionar "otimizado para ChatGPT" ou similar — sinal negativo de E-E-A-T
- Não criar menções artificiais em outros sites — o Google penaliza links e menções inautênticos
- Não criar schema especial para IA que não existe no schema.org oficial

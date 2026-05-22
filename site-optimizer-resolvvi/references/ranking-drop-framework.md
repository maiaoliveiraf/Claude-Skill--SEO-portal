# Framework de Diagnóstico: Por Que Perdemos o Top 1?

Quando a Resolvvi conquista o top 1 mas cai depois, a causa raramente é aleatória. Este framework identifica as causas-raiz e as correções específicas para cada uma.

---

## Os 7 Vetores de Queda de Ranking

### Vetor 1: Frescor de Conteúdo (Freshness Decay)

**O problema:**
Google atribui "freshness score" a páginas em nichos YMYL (saúde, direito, finanças). Conteúdo sem atualização perde relevância progressivamente — especialmente em temas com mudanças legais frequentes (ANAC, STJ, LGPD).

**Sinais de que este é o vetor:**
- A página estava no top 1 há mais de 6 meses sem atualização
- Concorrentes que subiram têm data de atualização recente visível no snippet
- A keyword envolve legislação, regulamentação ou jurisprudência

**Correção:**
- Adicionar data de última atualização visível no topo da página ("Atualizado em [mês/ano]")
- Atualizar valores de indenização com base em decisões recentes dos juizados
- Incluir pelo menos 1 referência a jurisprudência do STJ ou resolução ANAC do último ano
- Revisitar e expandir o FAQ com perguntas surgidas em buscas recentes

---

### Vetor 2: Canibalização Interna (Portal vs. Site)

**O problema:**
portal.resolvvi.com e www.resolvvi.com competem pela mesma keyword. O Google não sabe qual URL priorizar. A autoridade é dividida entre os dois domínios.

**Sinais de que este é o vetor:**
- A keyword ranqueada tem artigos similares em portal.resolvvi.com
- O Google ora mostra o portal, ora mostra o site no top 1
- Queda coincide com publicação de novo artigo no portal sobre o mesmo tema

**Correção:**
- Identificar qual URL tem maior autoridade (backlinks, age, engajamento)
- Definir URL canônica e fazer redirect 301 da versão mais fraca
- Artigos do portal devem ser informativos (TOFU/MOFU); páginas do site devem ser transacionais (BOFU)
- Não criar artigos no portal para keywords que o site já ranqueia no BOFU

---

### Vetor 3: Intenção de Busca Não Satisfeita (Intent Mismatch)

**O problema:**
A página rankeia para a keyword certa mas não satisfaz a intenção do buscador. O Google detecta alto bounce rate ou baixo dwell time e rebaixa a posição.

**Sinais de que este é o vetor:**
- Alta taxa de clique (CTR) mas baixo tempo na página
- Usuário busca "voo cancelado o que fazer" mas a página foca em "como processar" — intent de ação imediata vs. intent jurídico
- Queda em mobile especificamente (página não responde bem em mobile)

**Correção:**
- Reescrever os primeiros 2 parágrafos para satisfazer a intent imediatamente ("Se seu voo foi cancelado, você tem direito a [X]. Aqui está o que fazer agora:")
- Verificar se o H1 corresponde ao snippet de busca esperado
- Adicionar resposta direta em 60 palavras no início para buscas informacionais
- Testar em mobile antes de publicar

---

### Vetor 4: Cobertura de Facetas Insuficiente (Query Fan-Out Gap)

**O problema:**
O Google e as IAs generativas quebram uma query em múltiplas sub-queries (fan-out). Se a página não cobre as principais facetas, concorrentes que cobrem mais ganham posição.

**Sinais de que este é o vetor:**
- Concorrentes que subiram têm seções que a Resolvvi não tem (ex: "voo cancelado por mau tempo", "cancelamento com aviso antecipado")
- Queda após Google atualizar featured snippets para outra URL

**Verificação — Facetas obrigatórias para "voo cancelado":**
- O que é considerado cancelamento vs. atraso longo
- Direitos com aviso com antecedência vs. sem aviso
- Cancelamento por mau tempo (força maior) — STF decidiu que gera indenização mesmo assim
- Diferença entre reembolso, reacomodação e indenização
- Prazos para entrar com ação (5 anos)
- Como comprovar (PIR, printscreen, declaração da companhia)
- Quanto vale a indenização (com valores reais)
- Casos com agravantes (gestante, PCD, velório, consulta médica)

**Correção:**
- Criar seção para cada faceta não coberta
- Verificar se o FAQ responde às perguntas mais frequentes do Google Suggest e "Pessoas também perguntam"

---

### Vetor 5: Inconsistência de Marca (Trust Erosion)

**O problema:**
O Google avalia E-E-A-T (Experience, Expertise, Authority, Trust) especialmente para conteúdo YMYL. Páginas com informações contraditórias sobre taxas, produtos ou processos prejudicam o Trust Score do domínio inteiro.

**Sinais de que este é o vetor:**
- Diferentes páginas mostram taxas diferentes para o mesmo produto
- Algumas páginas mencionam 2 produtos, outras 4
- Dados de credibilidade desatualizados (20.000 casos vs. 35.000 reais)

**Correção:**
- Executar o checklist de consistência de marca em TODA página antes de publicar
- Corrigir a página `/quanto-a-resolvvi-cobra/` com as taxas corretas (INSS 30%, Redes Sociais 30%)
- Padronizar dados de credibilidade em todas as páginas (35.000 casos, R$150M, 90%+ sucesso)
- Adicionar schema markup de Organization com dados consistentes

---

### Vetor 6: Ausência de Sinais de Autoridade (Authority Signals)

**O problema:**
85% das menções a marcas em resultados de IA vêm de fontes de terceiros, não da própria marca. Sem backlinks editoriais, menções em outros sites e schema markup adequado, a autoridade percebida é baixa.

**Sinais de que este é o vetor:**
- Poucos backlinks para a página específica (não apenas para o domínio)
- Nenhum schema markup de LegalService, FAQPage, ou Review
- Nenhuma menção da Resolvvi em sites de notícias, blogs jurídicos ou portais de viagem

**Correção:**
- Implementar schema markup: `LegalService` (para páginas de serviço), `FAQPage` (para seções de dúvidas), `Review` (para depoimentos), `Organization` (geral)
- Criar conteúdo citável: estudos internos, dados exclusivos, casos com números — o tipo de conteúdo que outros sites querem referenciar
- Buscar menções orgânicas: parceiros, imprensa, Reclame AQUI bem gerenciado

---

### Vetor 7: Velocidade e Core Web Vitals

**O problema:**
Após o Page Experience Update, páginas com má experiência técnica são rebaixadas, mesmo com bom conteúdo. LCP, INP e CLS afetam diretamente rankings em mobile.

**Sinais de que este é o vetor:**
- Queda simultânea em mobile e não em desktop
- Google Search Console mostra páginas com "Experiência de página ruim"
- Imagens sem lazy loading ou sem tamanho definido

**Correção:**
- Verificar Core Web Vitals no Google Search Console mensalmente
- Imagens: formato WebP, lazy loading, tamanho definido no HTML
- Remover scripts de terceiros desnecessários (chat widgets, pixels de rastreamento excessivos)

---

## Protocolo de Diagnóstico Rápido (Queda Detectada)

Quando uma keyword sair do top 3, executar nesta ordem:

1. **Verificar data da queda** — coincide com atualização do Google? Publicação de artigo novo?
2. **Identificar qual concorrente subiu** — analisar o que mudou na página deles
3. **Testar a busca como usuário** — a intent do featured snippet mudou?
4. **Verificar canibalização** — portal.resolvvi.com está competindo pela mesma keyword?
5. **Checar frescor** — última atualização da página foi há quanto tempo?
6. **Auditar consistência** — a página tem as taxas e dados corretos?
7. **Verificar cobertura de facetas** — o concorrente cobre alguma sub-query que a Resolvvi não cobre?

---

## Sinal de Alerta: Queda Gradual vs. Queda Abrupta

**Queda gradual (semanas/meses):** geralmente Vetores 1, 3, 4 ou 5 — conteúdo envelhecendo, concorrente melhorando, intent desalinhando.

**Queda abrupta (dias):** geralmente Vetor 2 (canibalização nova), Vetor 7 (problema técnico), ou atualização de core do Google.

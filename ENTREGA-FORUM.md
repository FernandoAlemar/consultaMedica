# Entrega — Fórum da Atividade

Texto pronto para copiar e colar na postagem do fórum.

---

## Postagem

Olá, colegas!

Compartilho os resultados da atividade prática sobre **Inteligência Artificial Generativa na gestão de riscos e comunicação em projetos de software** (Unidade III — M9 GPSAIAG).

### 1. Link do repositório GitHub

https://github.com/FernandoAlemar/consultaMedica

O histórico de commits reflete a evolução por etapa do exercício 3.7.

### 2. Cenário utilizado

Utilizei o **cenário proposto pelo curso** (seção 3.7): aplicativo móvel para agendamento de consultas médicas, em fase intermediária, com instabilidade na integração com prontuário externo, mudanças de requisitos no agendamento e sobrecarga da equipe (4 devs + 1 tester).

Detalhes: [README.md](README.md#cenário)

### 3. Resumo dos principais riscos identificados

Foram identificados **10 riscos**. Os mais críticos:

| ID | Risco | Prob. | Impacto |
|----|-------|-------|---------|
| R01 | Instabilidade na integração com prontuário externo | Alta | Alto |
| R05 | Atraso no cumprimento de prazos | Alta | Alto |
| R02 | Documentação insuficiente da API externa | Alta | Médio |
| R04 | Alterações de requisitos no fluxo de agendamento | Alta | Médio |
| R08 | Falha na entrega por dependência crítica da integração | Média | Alto |

Documentação: [riscos/identificacao.md](riscos/identificacao.md) | [riscos/analise.md](riscos/analise.md)

### 4. Estratégia de resposta considerada mais importante

**Mitigação da instabilidade na integração (R01)** — camada de abstração, ambiente de simulação (mock), SLA com fornecedor e retry com circuit breaker.

Escolhi esta estratégia porque a integração é **crítica para a entrega** e a instabilidade já está materializada no cenário, alimentando atrasos (R05), riscos de qualidade (R07) e falha na entrega (R08).

Detalhes: [riscos/respostas.md](riscos/respostas.md)

### 5. Como a IA Generativa apoiou a atividade

Usei o **Cursor** em todas as etapas:

- **Identificação:** brainstorming de riscos ancorados no cenário 3.7
- **Análise:** matriz qualitativa probabilidade × impacto
- **Estratégias:** exploração de mitigar/transferir/aceitar com ações concretas
- **Comunicação:** rascunho de status report para stakeholders em linguagem acessível
- **Documentação:** organização dos artefatos e commits incrementais

### 6. Limitações, dificuldades e cuidados no uso da IA

**Limitações:**

- Primeiras sugestões **genéricas demais** — precisei filtrar com o contexto exato do exercício
- Probabilidades **sem base empírica** — classificações exigiram julgamento humano
- IA **não substitui** validação com stakeholders reais
- Riscos **interdependentes** (R01 alimenta R05, R08) exigiram análise manual
- Necessidade de **revisão cruzada** entre etapas para manter consistência

**Cuidados:**

- Usar apenas cenário fictício do curso (sem dados sensíveis)
- Tratar output como rascunho exploratório
- Seguir formatos do material de estudo (seções 3.2.1–3.2.3)
- Commits por etapa para rastreabilidade do processo

---

Fico aberto a feedbacks!

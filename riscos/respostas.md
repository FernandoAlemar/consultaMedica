# Etapa 3 — Definição de Estratégias de Resposta

> Estratégias definidas com apoio de IA Generativa, conforme seção 3.2.3 do material de estudo.
> Base: [Etapa 1](identificacao.md) e [Etapa 2](analise.md).

## Estratégias por risco prioritário

### R01 — Instabilidade na integração com o prontuário externo

- **Estratégia escolhida:** Mitigar + Transferir (parcial)
- **Justificativa:** Evitar a integração inviabiliza o MVP (dependência crítica). Aceitar puro expõe o projeto a falha na entrega. Mitigar reduz impacto; transferir parte da responsabilidade ao fornecedor via SLA contratual.
- **Ações associadas:**
  1. Implementar camada de abstração (anti-corruption layer) entre app e API externa
  2. Criar mock/sandbox local para desenvolvimento independente do ambiente instável
  3. Estabelecer SLA formal com fornecedor do prontuário (tempo de resposta, janela de manutenção)
  4. Implementar retry com backoff e circuit breaker para falhas intermitentes
  5. Designar ponto focal técnico junto ao fornecedor externo

### R05 — Atraso no cumprimento de prazos

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Atraso já é percebido pela equipe. Evitar exigiria reduzir escopo drasticamente. Mitigar com replanejamento e priorização é a abordagem mais viável.
- **Ações associadas:**
  1. Revisar cronograma com base na velocity real das últimas sprints
  2. Priorizar backlog com MoSCoW — foco em Must Have para MVP
  3. Negociar com stakeholders postergação de novas validações (R04) para fase 2
  4. Inserir buffer de 1 sprint para imprevistos de integração
  5. Comunicar novo cronograma realista aos stakeholders (ver [Etapa 4](../comunicacao/status-stakeholders.md))

---

## Estratégias por demais riscos relevantes

### R02 — Documentação insuficiente da API externa

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Documentação depende do fornecedor, mas a equipe pode reduzir impacto com descoberta estruturada.
- **Ações:** Reverse engineering documentado; contrato de API interno (OpenAPI) mantido pela equipe; sessões semanais com fornecedor para esclarecer endpoints.

### R03 — Mudanças não controladas no sistema externo

- **Estratégia escolhida:** Mitigar + Transferir
- **Justificativa:** Não há controle sobre o sistema externo; mitigar com testes de contrato e transferir via cláusula de aviso prévio no contrato.
- **Ações:** Testes de contrato automatizados; webhook/notificação de breaking changes exigida contratualmente; ambiente de staging espelhado.

### R04 — Alterações de requisitos no fluxo de agendamento

- **Estratégia escolhida:** Mitigar (controle de mudanças)
- **Justificativa:** Evitar significaria ignorar stakeholders; aceitar sem controle amplia escopo indefinidamente.
- **Ações:** Processo formal de change request; análise de impacto (prazo/custo) antes de aprovar; comitê quinzenal de priorização com PO e sponsor.

### R06 — Sobrecarga e queda de produtividade da equipe

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Equipe enxuta não permite absorver mais carga; reduzir escopo (evitar) ou aceitar burnout são inaceitáveis.
- **Ações:** Limitar WIP (work in progress); pausar novas demandas até estabilizar integração; reconhecer horas extras e compensar; daily focada em impedimentos.

### R07 — Comprometimento da qualidade

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Qualidade não negociável em app de saúde; aceitar risco de bugs seria irresponsável.
- **Ações:** Automatizar testes de regressão nos fluxos críticos; definition of done inclui testes; não reduzir escopo de QA em favor de novas features.

### R08 — Falha na entrega por dependência crítica

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Evitar integração elimina valor do produto; mitigar com plano B (modo degradado sem prontuário para demo/piloto).
- **Ações:** Definir MVP mínimo com agendamento standalone; integração como incremento; critérios de go/no-go documentados.

### R09 — Comunicação insuficiente

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Custo baixo, impacto positivo direto na redução de retrabalho.
- **Ações:** Atas de reunião em 24h; canal dedicado para decisões; status report quinzenal para stakeholders.

### R10 — Acúmulo de débito técnico

- **Estratégia escolhida:** Mitigar
- **Justificativa:** Aceitar débito perpetua fragilidade; reservar capacidade para refatoração.
- **Ações:** Reservar 20% da capacidade de cada sprint para refatoração da camada de integração; code review obrigatório em workarounds.

---

## Estratégia-chave destacada

### Mitigação da instabilidade na integração (R01)

Esta é a estratégia **mais crítica** porque:

1. A integração é **dependência crítica** para entrega do projeto (premissa do cenário)
2. Instabilidade já está **materializada** — não é risco hipotético
3. R01 alimenta R05 (atraso), R07 (qualidade), R08 (falha na entrega) e R10 (débito técnico)
4. Sem estabilizar a integração, demais estratégias perdem eficácia

A combinação **camada de abstração + mock local + SLA com fornecedor** permite desacoplar o desenvolvimento interno da instabilidade externa, recuperando previsibilidade.

---

## Considerações gerais

- Estratégias exploradas com apoio de IA e **validadas** considerando equipe de 4 devs + 1 tester e restrições do cenário.
- Escolhas dependem de aprovação do sponsor para replanejamento (R05) e negociação contratual (R01, R03).
- Pontos que exigem validação com stakeholders: novo cronograma, escopo fase 2, SLA com fornecedor.

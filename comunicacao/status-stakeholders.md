# Etapa 4 — Comunicação para Stakeholders

> Comunicação elaborada com apoio de IA Generativa, conforme seções 3.3 e 3.4 do material de estudo.

---

## Comunicação formal — Status do Projeto ConsultaMedica

**Para:** Diretoria e stakeholders do projeto  
**De:** Gerência de Projetos  
**Assunto:** Atualização de status — desafios, riscos e plano de ação  
**Data:** Julho/2026

---

Prezados,

Compartilho uma atualização sobre o andamento do **aplicativo de agendamento de consultas médicas**, atualmente em fase intermediária de desenvolvimento.

### Contexto

Nas últimas semanas, o projeto avançou em funcionalidades centrais — cadastro de usuários, gestão de agenda e agendamento de consultas. Entretanto, identificamos **três pontos de atenção** que requerem alinhamento e, em alguns casos, decisão da diretoria:

1. **Integração com o prontuário eletrônico:** A conexão com o sistema externo apresentou instabilidade. O fornecedor alterou partes da interface de integração recentemente e a documentação disponível não reflete todas as mudanças. Isso impactou o ritmo de entrega de funcionalidades que dependem do prontuário.

2. **Novas solicitações no fluxo de agendamento:** Recebemos pedidos de validações e regras adicionais no agendamento. Compreendemos a importância dessas melhorias, mas elas ampliam o escopo original e competem com a estabilização da integração.

3. **Capacidade da equipe:** Nossa equipe (4 desenvolvedores e 1 profissional de testes) está com carga elevada. O esforço simultâneo em integração, novos requisitos e correções dificultou o cumprimento de alguns prazos internos.

### Principais riscos identificados

| Risco | Situação | Impacto potencial |
|-------|----------|-------------------|
| Instabilidade da integração | **Ativo** — falhas intermitentes na conexão com prontuário | Atraso na entrega de funcionalidades dependentes |
| Atraso no cronograma | **Em monitoramento** — prazos internos não cumpridos nas últimas sprints | Postergação do MVP |
| Novas demandas de escopo | **Ativo** — solicitações de regras adicionais no agendamento | Sobrecarga e replanejamento necessário |

### Ações em andamento

Para endereçar esses pontos, a equipe já iniciou:

- **Desacoplamento técnico:** Criamos um ambiente de simulação que permite continuar o desenvolvimento mesmo enquanto a integração externa é estabilizada.
- **Contato com fornecedor:** Estabelecemos canal direto com a equipe técnica do prontuário para esclarecer a documentação e acordar prazos de correção.
- **Priorização do backlog:** Reorganizamos as entregas priorizando o que é essencial para o MVP, postergando melhorias para uma segunda fase.
- **Controle de mudanças:** Novas solicitações passam por análise de impacto em prazo e esforço antes de aprovação.

### Decisões necessárias

Solicitamos o apoio da diretoria em dois pontos:

1. **Aprovação do replanejamento:** Propomos ajustar o cronograma em **2 semanas** para acomodar a estabilização da integração, mantendo a entrega do MVP com escopo essencial.

2. **Priorização de requisitos:** Confirmar se as novas validações no agendamento podem ser incluídas na **fase 2**, após a entrega do MVP, liberando a equipe para focar na integração.

### Próximos passos

| Prazo | Ação |
|-------|------|
| Esta semana | Reunião de alinhamento para aprovar replanejamento |
| Próximas 2 semanas | Estabilizar integração com prontuário (meta: 90% dos fluxos funcionais) |
| Quinzenal | Status report com indicadores de progresso e riscos |
| MVP revisado | Entrega do escopo essencial conforme novo cronograma |

Permaneço à disposição para detalhar qualquer ponto ou agendar reunião de alinhamento.

Atenciosamente,  
**Gerência de Projetos — ConsultaMedica**

---

## Notas sobre a elaboração

- Texto produzido com apoio de IA Generativa e **revisado** para linguagem acessível a público não técnico.
- Estrutura segue narrativa recomendada: contexto → riscos → ações → decisões → próximos passos.
- Termos técnicos (API, mock, backlog) foram substituídos ou explicados em linguagem de negócio quando possível.

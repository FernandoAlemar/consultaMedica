# Etapa 1 — Identificação de Riscos

> Apoio de IA Generativa (Cursor) na identificação, conforme seção 3.2.1 do material de estudo.
> Cenário: [README.md](../README.md#cenário)

## Lista de riscos identificados

### R01 — Instabilidade na integração com o prontuário externo

- **Descrição:** A comunicação entre o aplicativo e o sistema externo de prontuário apresenta falhas intermitentes, timeouts e comportamentos inconsistentes, impedindo o fluxo completo de agendamento vinculado ao prontuário.
- **Contexto de ocorrência:** Durante testes de integração e homologação, especialmente quando o sistema externo sofre alterações ou quando endpoints não documentados são utilizados.

### R02 — Documentação insuficiente da API externa

- **Descrição:** A API do sistema de prontuário não possui documentação clara, completa ou atualizada, dificultando o entendimento de contratos, parâmetros e respostas esperadas.
- **Contexto de ocorrência:** Na fase de desenvolvimento e manutenção da integração, quando desenvolvedores precisam implementar ou corrigir chamadas à API sem referência confiável.

### R03 — Mudanças não controladas no sistema externo

- **Descrição:** Alterações recentes no sistema de prontuário (campos, endpoints, regras) quebram integrações já implementadas sem aviso prévio adequado.
- **Contexto de ocorrência:** A qualquer momento durante o ciclo de desenvolvimento, quando o fornecedor do prontuário publica atualizações sem versionamento ou comunicação formal.

### R04 — Alterações de requisitos no fluxo de agendamento

- **Descrição:** Stakeholders solicitaram novas validações e regras de negócio no fluxo de agendamento, ampliando o escopo originalmente previsto.
- **Contexto de ocorrência:** Em reuniões de alinhamento e validação com área de negócio, quando novas demandas são incorporadas sem replanejamento formal.

### R05 — Atraso no cumprimento de prazos

- **Descrição:** A combinação de retrabalho na integração, novos requisitos e sobrecarga da equipe pode impedir o cumprimento das datas estimadas para entregas intermediárias e finais.
- **Contexto de ocorrência:** Ao final de sprints ou marcos do cronograma, quando entregas planejadas não são concluídas no prazo.

### R06 — Sobrecarga e queda de produtividade da equipe

- **Descrição:** Os 4 desenvolvedores e 1 tester enfrentam aumento da carga de trabalho, com risco de burnout, erros por pressa e redução da velocidade de entrega.
- **Contexto de ocorrência:** Nas últimas semanas do cenário descrito, quando múltiplos frentes (integração, requisitos novos, correções) competem pelos mesmos recursos.

### R07 — Comprometimento da qualidade por pressão de entrega

- **Descrição:** Com equipe reduzida (apenas 1 tester) e prazos apertados, há risco de redução de cobertura de testes, bugs em produção e regressões não detectadas.
- **Contexto de ocorrência:** Antes de releases ou entregas parciais, quando testes são comprimidos ou pulados para cumprir deadline.

### R08 — Falha na entrega por dependência crítica da integração

- **Descrição:** Como a integração com o prontuário é crítica para a entrega do projeto, sua indisponibilidade ou incompletude bloqueia o MVP e inviabiliza funcionalidades centrais.
- **Contexto de ocorrência:** No go-live ou em demonstrações para stakeholders, quando funcionalidades dependem obrigatoriamente da integração externa.

### R09 — Comunicação insuficiente entre stakeholders e equipe técnica

- **Descrição:** Mudanças de requisitos e expectativas podem não ser comunicadas de forma clara, gerando retrabalho e interpretações divergentes sobre prioridades.
- **Contexto de ocorrência:** Após reuniões com stakeholders, quando decisões não são formalizadas ou repassadas integralmente à equipe de desenvolvimento.

### R10 — Acúmulo de débito técnico na integração

- **Descrição:** Soluções paliativas para contornar instabilidade da API (workarounds) podem gerar código frágil, difícil de manter e suscetível a novas quebras.
- **Contexto de ocorrência:** Quando prazos pressionam a equipe a implementar correções rápidas sem refatoração adequada da camada de integração.

## Observações

- Riscos identificados com apoio de IA Generativa e **validados** com base exclusivamente no contexto fornecido pelo exercício (seção 3.7).
- R01, R02 e R03 possuem relação direta com o desafio de integração descrito no cenário.
- R04, R05 e R06 refletem os desafios de requisitos e carga de trabalho mencionados explicitamente.
- Classificação de probabilidade e impacto será realizada na [Etapa 2](analise.md).

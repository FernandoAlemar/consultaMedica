# Etapa 2 — Análise dos Riscos

> Análise qualitativa com apoio de IA Generativa, conforme seção 3.2.2 do material de estudo.
> Riscos identificados na [Etapa 1](identificacao.md).

## 1. Análise estruturada dos riscos

### R01 — Instabilidade na integração com o prontuário externo

- **Descrição:** Falhas intermitentes na comunicação com o sistema de prontuário.
- **Possíveis impactos no projeto:** Atraso em entregas dependentes da integração; bloqueio de testes end-to-end; necessidade de retrabalho; perda de confiança dos stakeholders.
- **Fatores que influenciam a ocorrência:** Qualidade da API externa; mudanças no sistema parceiro; ausência de ambiente de homologação estável; dependência de endpoints não documentados.
- **Probabilidade:** Alta
- **Impacto:** Alto
- **Justificativa:** O cenário já reporta instabilidade ativa; a integração é crítica para entrega.

### R02 — Documentação insuficiente da API externa

- **Descrição:** Falta de documentação clara e atualizada da API do prontuário.
- **Possíveis impactos no projeto:** Aumento de esforço de investigação; estimativas imprecisas; bugs por interpretação incorreta de contratos.
- **Fatores que influenciam a ocorrência:** Maturidade do fornecedor externo; ausência de contrato com SLA de documentação; turnover na equipe interna sem registro de conhecimento.
- **Probabilidade:** Alta
- **Impacto:** Médio
- **Justificativa:** Explicitamente citado no cenário como causa da instabilidade; impacto contido se mitigado com descoberta estruturada.

### R03 — Mudanças não controladas no sistema externo

- **Descrição:** Alterações recentes no prontuário externo que quebram integrações existentes.
- **Possíveis impactos no projeto:** Regressões súbitas; interrupção de sprints; necessidade de correções emergenciais.
- **Fatores que influenciam a ocorrência:** Ausência de versionamento da API; falta de canal de comunicação com fornecedor; dependência de sistema legado.
- **Probabilidade:** Média
- **Impacto:** Alto
- **Justificativa:** Já ocorreu no cenário; pode repetir se não houver governança da integração.

### R04 — Alterações de requisitos no fluxo de agendamento

- **Descrição:** Novas validações e regras de negócio solicitadas por stakeholders.
- **Possíveis impactos no projeto:** Aumento de escopo; replanejamento de sprints; retrabalho em telas e lógica já implementadas.
- **Fatores que influenciam a ocorrência:** Requisitos iniciais incompletos; validação tardia com usuários; ausência de processo formal de change request.
- **Probabilidade:** Alta
- **Impacto:** Médio
- **Justificativa:** Demandado ativamente pelos stakeholders no cenário; impacto moderado se houver gestão de mudanças.

### R05 — Atraso no cumprimento de prazos

- **Descrição:** Dificuldade da equipe em cumprir prazos inicialmente estimados.
- **Possíveis impactos no projeto:** Postergação de marcos; redução de escopo; penalidades contratuais; desgaste com stakeholders.
- **Fatores que influenciam a ocorrência:** Sobrecarga da equipe; retrabalho por integração e requisitos; subestimação inicial.
- **Probabilidade:** Alta
- **Impacto:** Alto
- **Justificativa:** Equipe já reporta dificuldade; múltiplos riscos convergem para atraso.

### R06 — Sobrecarga e queda de produtividade da equipe

- **Descrição:** Aumento da carga de trabalho com equipe enxuta (4 devs + 1 tester).
- **Possíveis impactos no projeto:** Queda de velocidade; erros por fadiga; risco de turnover; clima organizacional deteriorado.
- **Fatores que influenciam a ocorrência:** Acúmulo de demandas paralelas; falta de priorização clara; pressão por prazos.
- **Probabilidade:** Alta
- **Impacto:** Médio
- **Justificativa:** Explicitamente reportado; equipe pequena amplifica o efeito.

### R07 — Comprometimento da qualidade por pressão de entrega

- **Descrição:** Risco de testes insuficientes com apenas 1 tester e prazos apertados.
- **Possíveis impactos no projeto:** Bugs em produção; reclamações de usuários; custo elevado de correção pós-release.
- **Fatores que influenciam a ocorrência:** Proporção desfavorável dev/tester; pressão por entregas; automação de testes limitada.
- **Probabilidade:** Média
- **Impacto:** Alto
- **Justificativa:** Configuração da equipe torna qualidade vulnerável sob pressão.

### R08 — Falha na entrega por dependência crítica da integração

- **Descrição:** Entrega inviabilizada se integração com prontuário não estiver funcional.
- **Possíveis impactos no projeto:** MVP incompleto; projeto considerado fracasso; necessidade de replanejamento estratégico.
- **Fatores que influenciam a ocorrência:** Integração definida como crítica no cenário; instabilidade atual da API.
- **Probabilidade:** Média
- **Impacto:** Alto
- **Justificativa:** Dependência crítica eleva impacto mesmo com probabilidade moderada.

### R09 — Comunicação insuficiente entre stakeholders e equipe

- **Descrição:** Mudanças e expectativas não formalizadas ou repassadas adequadamente.
- **Possíveis impactos no projeto:** Retrabalho; frustração; entregas divergentes das expectativas; conflitos de prioridade.
- **Fatores que influenciam a ocorrência:** Volume de mudanças recentes; ausência de registro formal de decisões; linguagem distinta entre áreas.
- **Probabilidade:** Média
- **Impacto:** Médio
- **Justificativa:** Inferido a partir das mudanças de requisitos sem menção a processo formal.

### R10 — Acúmulo de débito técnico na integração

- **Descrição:** Workarounds paliativos para contornar instabilidade da API.
- **Possíveis impactos no projeto:** Manutenção custosa; novas quebras a cada mudança externa; dificuldade de evolução do produto.
- **Fatores que influenciam a ocorrência:** Pressão de prazo; falta de refatoração planejada; instabilidade prolongada da API.
- **Probabilidade:** Média
- **Impacto:** Médio
- **Justificativa:** Consequência provável quando integração instável persiste sem solução estrutural.

---

## 2. Matriz qualitativa de riscos

| Probabilidade \ Impacto | Baixo | Médio | Alto |
|-------------------------|-------|-------|------|
| **Alta** | | R02, R04, R06 | R01, R05 |
| **Média** | | R09, R10 | R03, R07, R08 |
| **Baixa** | | | |

### Riscos prioritários (Alta probabilidade + Alto impacto)

| ID | Risco | Prioridade |
|----|-------|------------|
| R01 | Instabilidade na integração com prontuário | **Crítica** |
| R05 | Atraso no cumprimento de prazos | **Crítica** |

### Riscos de atenção elevada (Alta prob. + Médio impacto OU Média prob. + Alto impacto)

R02, R03, R04, R06, R07, R08

---

## 3. Observações

- Classificações qualitativas (Baixa / Média / Alta) conforme orientação do material — sem valores numéricos.
- Probabilidades baseadas no contexto do exercício; **requerem validação** com dados reais de velocity e histórico de integração.
- R01 e R05 concentram maior exposição e serão tratados prioritariamente na [Etapa 3](respostas.md).

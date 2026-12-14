# Estudo de caso: estratégia de qualidade baseada em risco

🇧🇷 Português · [🇺🇸 English](risk-based-quality-strategy.en.md)

> **Cenário sintético.** Empresa, sistema, números e nomes foram criados para demonstração. Não representam nenhum cliente, empregador ou projeto real, conforme a [política de propriedade intelectual](../docs/intellectual-property.md).

## Resumo

| | |
| --- | --- |
| **Contexto** | *Agendou*, plataforma fictícia de agendamento online para clínicas, com web, app mobile e API pública. |
| **Problema** | Releases lentas, regressões chegando à produção e uma suíte de UI grande, lenta e instável. |
| **Meu papel** | QA Lead responsável pela estratégia de qualidade de três times de produto. |
| **Abordagem** | Mapa de riscos, redistribuição da automação entre camadas, quality gates no pipeline e monitoramento em produção. |
| **Resultado (sintético)** | Feedback de pipeline de 70 para 15 minutos e incidentes críticos por trimestre de 6 para 1. |

## 1. Contexto

A *Agendou* cresceu rápido. Três times entregavam na mesma base de código, e a regressão manual antes de cada release levava dois dias. A suíte automatizada existente era quase toda de UI: 600 testes ponta a ponta, 70 minutos de execução e cerca de 12% de falhas intermitentes. Os times tinham parado de confiar nela.

## 2. Diagnóstico

Antes de propor qualquer ferramenta, levantei onde o risco realmente estava:

- **Incidentes dos últimos 6 meses:** a maioria vinha de integrações (pagamento, notificações por SMS e e-mail) e não da interface.
- **Fluxos críticos para o negócio:** agendar, remarcar, cancelar e pagar.
- **Pontos cegos:** nenhuma verificação de contrato entre o app mobile e a API, e nenhum alerta sobre a taxa de agendamentos com erro em produção.

## 3. Mapa de riscos

| Área | Probabilidade | Impacto | Prioridade |
| --- | --- | --- | --- |
| Pagamento do agendamento | Média | Alto | 🔴 Alta |
| Contrato API ↔ app mobile | Alta | Alto | 🔴 Alta |
| Notificações (SMS/e-mail) | Alta | Médio | 🟠 Média |
| Busca de horários sob carga | Média | Médio | 🟠 Média |
| Telas administrativas | Baixa | Baixo | 🟢 Baixa |

## 4. Estratégia

1. **Testar cada risco na camada mais barata que o detecta.** Regras de negócio foram para testes de API; a UI ficou só com as jornadas críticas.
2. **Contrato antes de integração.** Testes de contrato entre app mobile e API rodando em todo pull request.
3. **Performance como requisito.** Cenários de carga para a busca de horários, com limite de tempo de resposta acordado com produto.
4. **Quality gates claros.** O pipeline bloqueia o merge por falha em teste de API, contrato ou smoke; testes intermitentes vão para quarentena com dono e prazo.
5. **Qualidade não termina no deploy.** Dashboards e alertas para taxa de erro de agendamento e latência, revisados pelos times.

A arquitetura dessas camadas está em [Arquitetura de qualidade no pipeline](../architecture/README.md).

## 5. Execução

| Fase | O que foi feito |
| --- | --- |
| Semanas 1–2 | Mapa de riscos com produto e engenharia; definição dos fluxos críticos. |
| Semanas 3–6 | Migração de regras de negócio da UI para testes de API; corte da suíte de UI para 40 jornadas críticas. |
| Semanas 7–8 | Testes de contrato no pipeline e quarentena de testes intermitentes. |
| Semanas 9–10 | Cenários de carga e alertas de produção; acordo de quality gates com os times. |
| Contínuo | Revisão mensal dos riscos e dos incidentes, com ajuste da estratégia. |

## 6. Resultados (sintéticos)

| Indicador | Antes | Depois |
| --- | --- | --- |
| Tempo de feedback do pipeline | 70 min | 15 min |
| Falhas intermitentes na suíte | ~12% | < 2% |
| Regressão manual antes da release | 2 dias | 2 horas |
| Incidentes críticos por trimestre | 6 | 1 |

## 7. O que eu levaria para o próximo time

- Uma suíte enxuta e focada nos riscos certos gera mais confiança do que centenas de testes sem critério.
- Um mapa de riscos simples alinha produto, engenharia e QA melhor do que uma métrica de cobertura.
- Teste intermitente sem dono vira ruído; quarentena com prazo mantém a suíte confiável.
- Medir em produção mostra se a estratégia de testes está protegendo o que importa.

## Exemplos públicos relacionados

As camadas citadas aparecem em projetos públicos de estudo: testes de API em [Testes_API_NodeJS](https://github.com/AnaCarolinaSantos-qa/Testes_API_NodeJS), jornadas ponta a ponta em [testes-e2e-com-cypress](https://github.com/AnaCarolinaSantos-qa/testes-e2e-com-cypress) e exemplos de performance e acessibilidade em [robot_framework_qa_starter](https://github.com/AnaCarolinaSantos-qa/robot_framework_qa_starter).

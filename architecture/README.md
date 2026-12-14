# Arquitetura de qualidade no pipeline

🇧🇷 Português · [🇺🇸 English](README.en.md)

> **Exemplo sintético.** Este diagrama é genérico e foi criado para demonstração; não representa topologia, sistemas ou configurações de nenhuma empresa.

O diagrama mostra onde cada tipo de verificação entra no ciclo de entrega e o que bloqueia o avanço. É a base da estratégia descrita no [estudo de caso](../case-studies/risk-based-quality-strategy.md).

```mermaid
flowchart LR
    subgraph PR["Pull request"]
        A[Análise estática<br/>e testes unitários] --> B[Testes de API<br/>e de contrato]
    end
    subgraph CI["Pipeline de integração"]
        C[Smoke E2E<br/>jornadas críticas] --> D[Testes de<br/>performance]
    end
    subgraph PROD["Produção"]
        E[Deploy gradual] --> F[Observabilidade<br/>e alertas]
    end
    B -->|quality gate| C
    D -->|quality gate| E
    F -.->|realimenta o<br/>mapa de riscos| A
```

## Princípios

| Camada | Pergunta que responde | Bloqueia o merge ou deploy? |
| --- | --- | --- |
| Análise estática e testes unitários | O código faz o que o desenvolvedor pretendia? | Sim |
| API e contrato | As regras de negócio e as integrações continuam válidas? | Sim |
| Smoke E2E | As jornadas críticas funcionam de ponta a ponta? | Sim |
| Performance | O sistema aguenta a carga esperada dentro do limite acordado? | Sim, para fluxos críticos |
| Observabilidade | O usuário real está tendo a experiência esperada? | Não, mas aciona alerta e rollback |

- Cada risco é testado na camada mais barata que consegue detectá-lo.
- Testes intermitentes vão para quarentena com dono e prazo, para não enfraquecer os quality gates.
- O que acontece em produção alimenta o mapa de riscos e muda a estratégia.

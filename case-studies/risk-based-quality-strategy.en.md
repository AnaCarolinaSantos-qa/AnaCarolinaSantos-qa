# Case study: risk-based quality strategy

[🇧🇷 Português](risk-based-quality-strategy.md) · 🇺🇸 English

> **Synthetic scenario.** The company, system, numbers, and names were created for demonstration. They do not represent any real client, employer, or project, in line with the [intellectual property policy](../docs/intellectual-property.en.md).

## Summary

| | |
| --- | --- |
| **Context** | *Agendou*, a fictional online booking platform for clinics, with a web app, a mobile app, and a public API. |
| **Problem** | Slow releases, regressions reaching production, and a large, slow, flaky UI suite. |
| **My role** | QA Lead responsible for the quality strategy of three product teams. |
| **Approach** | Risk map, rebalancing automation across layers, pipeline quality gates, and production monitoring. |
| **Outcome (synthetic)** | Pipeline feedback from 70 to 15 minutes and critical incidents per quarter from 6 to 1. |

## 1. Context

*Agendou* grew fast. Three teams shipped to the same codebase, and the manual regression before each release took two days. The existing automated suite was almost entirely UI: 600 end-to-end tests, 70 minutes per run, and about 12% intermittent failures. The teams had stopped trusting it.

## 2. Diagnosis

Before proposing any tool, I mapped where the risk actually was:

- **Incidents from the last 6 months:** most came from integrations (payments, SMS and e-mail notifications), not from the UI.
- **Business-critical flows:** booking, rescheduling, canceling, and paying.
- **Blind spots:** no contract checks between the mobile app and the API, and no alert on the rate of failed bookings in production.

## 3. Risk map

| Area | Likelihood | Impact | Priority |
| --- | --- | --- | --- |
| Booking payment | Medium | High | 🔴 High |
| API ↔ mobile app contract | High | High | 🔴 High |
| Notifications (SMS/e-mail) | High | Medium | 🟠 Medium |
| Slot search under load | Medium | Medium | 🟠 Medium |
| Admin screens | Low | Low | 🟢 Low |

## 4. Strategy

1. **Test each risk at the cheapest layer that catches it.** Business rules moved to API tests; the UI kept only the critical journeys.
2. **Contract before integration.** Contract tests between the mobile app and the API on every pull request.
3. **Performance as a requirement.** Load scenarios for slot search, with a response-time limit agreed with product.
4. **Clear quality gates.** The pipeline blocks the merge on API, contract, or smoke test failures; flaky tests go to quarantine with an owner and a deadline.
5. **Quality does not end at deploy.** Dashboards and alerts for booking error rate and latency, reviewed by the teams.

The architecture of these layers is in [Quality architecture in the pipeline](../architecture/README.en.md).

## 5. Execution

| Phase | What was done |
| --- | --- |
| Weeks 1–2 | Risk map with product and engineering; critical flows defined. |
| Weeks 3–6 | Business rules moved from UI to API tests; UI suite cut down to 40 critical journeys. |
| Weeks 7–8 | Contract tests in the pipeline and quarantine for flaky tests. |
| Weeks 9–10 | Load scenarios and production alerts; quality gates agreed with the teams. |
| Ongoing | Monthly review of risks and incidents, adjusting the strategy. |

## 6. Outcomes (synthetic)

| Indicator | Before | After |
| --- | --- | --- |
| Pipeline feedback time | 70 min | 15 min |
| Intermittent failures in the suite | ~12% | < 2% |
| Manual regression before release | 2 days | 2 hours |
| Critical incidents per quarter | 6 | 1 |

## 7. What I would take to the next team

- A lean suite focused on the right risks builds more trust than hundreds of unfocused tests.
- A simple risk map aligns product, engineering, and QA better than a coverage metric.
- A flaky test without an owner becomes noise; quarantine with a deadline keeps the suite trustworthy.
- Measuring in production shows whether the test strategy is protecting what matters.

## Related public examples

The layers mentioned appear in public study projects: API tests in [Testes_API_NodeJS](https://github.com/AnaCarolinaSantos-qa/Testes_API_NodeJS), end-to-end journeys in [testes-e2e-com-cypress](https://github.com/AnaCarolinaSantos-qa/testes-e2e-com-cypress), and performance and accessibility examples in [robot_framework_qa_starter](https://github.com/AnaCarolinaSantos-qa/robot_framework_qa_starter).

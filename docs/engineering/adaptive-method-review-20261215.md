# Adaptive engineering and evaluation review — drawlab-evidence

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: README/available contract and open PR metadata, not full source/runtime audit.

## Observed baseline
README/CONTRACT: repositório público de registros e evidências append-only com protocolo M7-v1 congelado.

## Method selection and rationale
Evidence-driven e verificação independente de integridade, proveniência, temporalidade e status. Reavaliação metodológica só para protocolos futuros, sem modificar resultados publicados; não fazer TDD impor conclusões experimentais.

## Candidate qualification scenarios
Conferir hashes, referências e ordenação com verificador independente; ausência de dados/tempo confiável resulta em UNKNOWN. Novos critérios em versão separada e comparável, nunca reclassificação silenciosa de experimento congelado.

## Boundaries and next evidence
Não editar ledger, protocolo, recibos, scorer ou evidências históricas. Não publicar conteúdo privado de DrawLab nem alegar previsão. Este PR adiciona somente proposta de governança futura.

## Adaptive lifecycle decision
For permitted material changes, inspect actual code, requirements, tests, decisions and risk; compare current approach, alternatives (including new ones), hybrid and simplification/no change. Research current primary sources when material and permitted; record date/version, evidence, fit, cost and limitations. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit capability versus essential contract; preserve approved criteria/frozen regressions, test benign and negative controls, distinguish actual evidence from mock, qualify the grader. Reassess when evidence changes; no new dependencies or universal gate. All scenarios NOT_RUN and subject to boundaries above.

## Research leads (recheck at adoption)
- https://sigsim.acm.org/conf/pads/2026/blog/artifact-evaluation/
- https://scikit-learn.org/stable/common_pitfalls

## Evidence-only contract review (NOT_RUN)

Preserve the frozen ledger, existing verifier and historical protocol. Candidate synthetic receipt refers to an invented run with source SHA, artifact digest and protocol identifier; independently compare expected hash and reference. Missing artifact, modified bytes or incompatible protocol must be distinguished from a verified receipt. Verification proves identity/integrity, not predictive advantage, actual gain or scientific validity. Reconcile DrawLab proposal #3 without editing old results or weakening holdout. If methodology changes require a new protocol version, retain old verification and publish a distinct authorized record. No live experiments or ledger edits. [ACM artifact evaluation](https://sigsim.acm.org/conf/pads/2026/blog/artifact-evaluation/).

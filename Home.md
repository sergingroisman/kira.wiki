# KIRA — Wiki

> CLI Rust local-first: ingestão → digestão → emissão de conhecimento sobre o seu repositório, com Ollama local e SQLite `bundled`. Wiki espelhada de `.kira/wiki/` (fonte viva do binário) e `docs/kira-wiki/` (repo). ADR-0041.

## Índice

- [[getting-started]] — jornada do zero: setup → connect → ingest → trust → digest → publish → dashboard
- [[contexto]] — o que o KIRA é (engenharia/resumo, índice para RAG)
- [[engenharia-kira]] — a tese de engenharia do binário
- [[decisoes]] — ponteiro para os ADRs + as decisões que moldam o binário
- [[padroes]] — invariantes que o código prova (bytes, erro acionável, redact, fail-open/closed)
- [[engenharia-agent-skills]] — wiki de engenharia do agent-skills
- [[engenharia-harness-toolkit]] — wiki de engenharia do harness-toolkit
- [[glossario]] — nomenclatura canônica + termos de RAG/medição

## Referências

- ADRs: `docs/adr/` no repo
- Nomenclatura canônica: `docs/nomenclatura.md`
- Ledger de execução: `docs/BUILD-PROGRAM.md`

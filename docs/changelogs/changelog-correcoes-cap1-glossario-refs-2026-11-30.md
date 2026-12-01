# Changelog — Correções da Fase 2: Cap. 1, Glossário e Referências (30/11/2026)

Autoria: agy - ap (Gemini 4 Hydrogen High). Pedido do usuário: fechar lacunas abertas e corrigir achados baixos da auditoria do Capítulo 1, Introdução, Glossário e Referências antes de prosseguir para o Capítulo 2.

## O que mudou

- `guia-engenharia-llms.html` (`62f3b63fdf6c6be3` → `859422cf24f8830b`, `3.196.058` bytes):
  - **Cap. 1 (`1.6a`, L1623):** "100 estudos de caso" → "mais de 100 estudos de caso" (conforme *AI Engineering*, p. 42: `over 100 case studies`).
  - **Cap. 1 (`1.7c`, L1852):** Gemma 4 atualizado para "aceita texto, imagem e vídeo por quadros (além de áudio em E2B, E4B e 12B)" (conforme ficha `gemma-4-31b.txt`, seções *Extended Multimodalities* e *Video Understanding*).
  - **Cap. 5 (`5.5b`, L6890, L6905) e Referências (L25651):** OpenAI Evals atualizada do futuro para encerrada em 30/11/2026 (com migração indicada para Promptfoo na página vigente `evaluation-best-practices`).
  - **Glossário (*Esforço*, L25179):** `effort` → `reasoning.effort` no GPT-6 (conforme `openai-caching.txt` e `latest-model.md`).
  - **Referências (L25718):** *Release Engineering* do Google *Site Reliability Engineering* corrigido de capítulo `13` para capítulo `8` (conforme `sre-release.txt`).
  - **URLs canônicas (HTML e Referências):** padronizados links `anthropic.com/engineering/` → `anthropic.com/research/` (`20` linhas), `docs.claude.com/...` → `platform.claude.com/docs/...` (`4` linhas) e `platform.openai.com/docs/guides/...` → `developers.openai.com/api/docs/guides/...` (`8` linhas; preservada a nota histórica em L25797), além de ajuste na nota de L25646.
- `docs/fontes/pacotes-de-fontes-capitulo-1.md` (`1.3-T5`, `1.3-T11`) e `docs/fontes/pacotes-de-fontes-revisao-1.md` (`R2-T5b`, `R2-T7`): trechos literais sincronizados com as páginas vigentes em `cache-fontes/textos/` (aspas/apóstrofos tipográficos e `100 percent` / `50 percent`).
- `CLAUDE.md` e `guia-engenharia-llms.pdf` (`749` páginas, `18.007.574` bytes, sha16 `93669ab30204f4cf`): atualizados; cópia anterior do HTML e do PDF salva em `arquivo/antes-correcao-cap1-glossario-refs-2026-11-30/`.

## Validação

- `conferir-trechos.py`: `1.3-T5`, `1.3-T11`, `R2-T5b` e `R2-T7` passaram a `APROVADO`.
- `guia.py fechar`: `0` falhas (`426` partes, `502` questões, `168` tabelas com `.rolagem`, `552` termos no glossário, `24` SVGs, `28` blocos Python OK, HTML sha16 `859422cf24f8830b`).
- `testar-ferramentas.py`: `24` testes OK em `56.039s`.
- `guia.py pdf --substituir --motivo correcao-cap1-glossario-refs`: PDF gerado com `749` páginas e substituído.
- `rascunho-local/revisao-conteudo/`: atualizados `achados/cap-01.md`, `achados/intro-glossario-referencias.md` e `relatorio.md`.
- Não executados: `auditar-guia-navegador.mjs` (sem mudança de layout/JS/CSS; além disso, dependências externas), `executar_labs.py` e `executar_smoke.py` (HTML/docs não alteram laboratórios).

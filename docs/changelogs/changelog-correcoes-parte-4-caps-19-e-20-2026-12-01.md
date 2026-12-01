# Changelog — Correções da Fase 2: Parte IV, Caps. 19 e 20, e fechamento da Fase 2 (01/12/2026)

Autoria: claude - pessoal (Sonnet 5.5 High). Pedido do usuário: auditar o conteúdo dos capítulos contra fontes primárias e corrigir os achados; esta etapa fecha a Fase 2 (Caps. 1 a 20). Fontes: documentação de LangChain, LangGraph, OpenAI Agents SDK, CrewAI, LlamaIndex, Semantic Kernel, Microsoft Agent Framework e AutoGen; documentação do Azure, do Amazon Bedrock e do Google Cloud; LGPD (Planalto); Anthropic; registros do P08 e do P06 em `laboratorios-mercado/`. Conferidas no cache local (24–25/11/2026) e ao vivo em 01/12/2026.

## O que mudou

- `guia-engenharia-llms.html` (`71141efa50685abc` → `7d5f3113d6fdf2fc`, `3.199.331` bytes). Nenhum achado crítico, alto ou médio; três baixos, todos no Cap. 19, corrigidos; Cap. 20 sem desvio:
  - **Cap. 19, parte 19.3a:** `decidir_apos_agente` tem seis linhas no corpo (`agente_grafo.py`), não quatro.
  - **Cap. 19, parte 19.1c:** o LangGraph overview recomenda, para um laço de nível mais alto, o Deep Agents ou os agentes do LangChain; o texto citava só o LangChain e passa a citar os dois.
  - **Cap. 19, abertura:** a orientação da Anthropic sobre começar sem framework foi reconferida em 01/12/2026 (o site recusa download simples; leitura com cliente de navegador); a nota de "não pôde ser baixada" saiu.
  - **Cap. 20:** 32 páginas das três nuvens comparadas com o cache de 25/11/2026 (só formatação difere), LGPD arts. 33 e 39 e o bloco `cod-20-6a-py` conferidos.
- `guia-engenharia-llms.pdf` (`750` páginas, `18.018.088` bytes, sha16 `3d28652aa7fc0447`): regenerado e substituído; cópia anterior em `arquivo/antes-fase-2-parte-4-caps-19-e-20-2026-12-01/`. Backup do HTML em `arquivo/antes-correcao-parte-4-2026-12-01/`.
- `CLAUDE.md`: sha16, páginas do PDF, Parte IV concluída e referência a este changelog.

## Validação

- `guia.py fechar`: `0` falhas (`426` partes, `502` questões, `168` tabelas com `.rolagem`, `552` termos, `24` SVGs, `28` blocos Python OK).
- `testar-ferramentas.py`: OK (roda em sandbox e não altera o PDF do projeto, conferido por hash).
- Conferência visual das páginas 626, 630 e 637 do PDF (trechos alterados): sem quebra nem corte; o número de páginas não mudou.
- Blocos `cod-19-3c-py` e `cod-20-6a-py` reexecutados com `python3 -I`: saídas idênticas às declaradas.
- Números do P08 (linhas, latências, critérios, chamadas MCP) conferidos contra `execucoes/p08-langgraph-agentes-*.json`; 13 testes do P08 e 13 do P06 (nuvem) contados; pacotes de fontes: 29 fontes e 59 trechos (Cap. 19), 38 e 79 (Cap. 20).
- Validações finais (01/12/2026, depois do commit `1ef765d`, sem alterar arquivos): `executar_labs.py` com `84` testes OK; `executar_smoke.py` com `147` testes OK; `auditar-guia-navegador.mjs` com `0` falhas (reflow em 320 px sem estouros nas `426` seções, `502` questões sem falhas, axe-core 4.11.0 com `0` violações em 1280×800 e 320×640, sem erros de página). O texto do PDF commitado é idêntico ao de um PDF regenerado do HTML atual (`750` páginas).

## Fechamento da Fase 2

- As 18 chaves que faltavam no cache (`anthropic-*`, `bea`, `azure-trace`, `cormack-rrf`) foram baixadas em 01/12/2026 e conferidas nas afirmações do guia: 200 mil tokens e 50–100 tokens do Contextual Retrieval, 150 mil para 2 mil tokens do Code execution with MCP, 4× e 15× do sistema multiagente, 84% do sandboxing, 20–50 tarefas e citações do Demystifying evals, harnesses de longa duração, Writing effective tools, Effective context engineering, traces no Application Insights e k = 60 do RRF. Sem desvios. NIST AI 100-1 e AI 600-1 já tinham sido conferidos ao vivo na Parte III.
- Resumo da Fase 2: achados médios nos Caps. 2, 4, 5 e 7 (por exemplo, OpenAI background mode no Cap. 2 e OWASP no Cap. 7); o resto, baixos; todos corrigidos. Changelogs: Cap. 1, Glossário e Referências; Parte I; Parte II; Parte III; este.

## Achados e pendências

- Detalhes em `rascunho-local/revisao-conteudo/achados/cap-19.md` e `cap-20.md` (fora do Git).
- Nenhuma pendência aberta da Fase 2.

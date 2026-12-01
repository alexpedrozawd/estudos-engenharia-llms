# Changelog — Correções da Fase 2: Parte II, Caps. 6 a 11 (01/12/2026)

Autoria: claude - pessoal (Sonnet 5.5 High). Pedido do usuário: auditar o conteúdo dos capítulos contra fontes primárias e corrigir os achados. Fontes: livros de Huyen (texto completo), documentação e pesquisas de Anthropic, OpenAI, Google Cloud, MCP (revisão 2026-07-28), A2A, OWASP, arXiv, consultadas em 30/11/2026.

## O que mudou

- `guia-engenharia-llms.html` (`f7d39c9f28753a2d` → `c369bb57974c2676`, `3.197.665` bytes):
  - **Cap. 6:** Pickle: o aviso de execução de código vem da documentação do Python, não de Huyen; DuckDB deixa de ser exemplo de separação entre armazenamento e computação (é banco analítico com consultas transacionais); "Apache Beam" removido da citação a Huyen (o livro cita o Flink); "mais por real investido" → "com menos recursos".
  - **Cap. 7 (médio):** OWASP LLM08:2025 recomenda controles de acesso e particionamento, mas não "exige" apagar ou substituir vetores; a prática de manter o índice em dia ficou separada como prática de engenharia. Baixos: padrões 800/400 e faixa 100–4096 dos *vector stores* da OpenAI atribuídos à especificação OpenAPI; Google *Get text embeddings* sem "bi-encoders" nem "entre idiomas"; Huyen sem "dois milhões de tokens" e sem "autoridade da fonte"; `detail` da OpenAI inclui `original`.
  - **Cap. 8:** Microsoft GraphRAG tem quatro modos principais (acrescentado o DRIFT).
  - **Cap. 9:** desconto do cache implícito do Google depende do modelo (90% no Gemini 2.5 e 3, 95% no Gemini 4).
  - **Cap. 10:** registro dinâmico de clientes do MCP está obsoleto (*deprecated*), ainda disponível.
  - **Cap. 11:** nenhum desvio.
- `guia-engenharia-llms.pdf` (`749` páginas, `18.013.010` bytes, sha16 `c8c16772eb5c2cb9`): regenerado e substituído; cópia anterior em `arquivo/antes-pdf-antes-da-parte-2-2026-11-30-2026-11-30/`. Backup do HTML em `arquivo/antes-correcao-parte-2-2026-11-30/`.
- `CLAUDE.md`: sha16 e referência a este changelog.

## Validação

- `guia.py fechar`: `0` falhas (`426` partes, `502` questões, `168` tabelas com `.rolagem`, `552` termos, `24` SVGs, `28` blocos Python OK).
- `testar-ferramentas.py`: OK.
- Blocos Python dos Caps. 6 a 9 e 11 reexecutados com `python3 -I`: saídas idênticas às declaradas.
- Não executados: `auditar-guia-navegador.mjs` (sem mudança de layout/JS/CSS), `executar_labs.py` e `executar_smoke.py` (HTML/docs não alteram laboratórios).

## Achados e pendências

- Detalhes por capítulo em `rascunho-local/revisao-conteudo/achados/cap-06.md` a `cap-11.md` (fora do Git).
- Lacuna encerrada em 01/12/2026 (`agy - ap`): a "medição local de 23/10/2026" do Cap. 9 (dado próprio, rotulado como ilustração) foi conferida contra o relatório original `medicao-fluxo-de-tokens-20261023.md` (fora do repositório; seções 2 e 3); todos os números (`20` sessões, `2.025` respostas, `481 M` de cache lido, `2,33 M` de saída, `≈ 44,5 mil` tokens fixos, `≈ 2,7 mil` tokens/turno e `46%` nas `3` maiores sessões) conferem integralmente, sem alteração no guia.
- Pendente: Fase 2 das Partes III (Caps. 12–18) e IV (19–20).

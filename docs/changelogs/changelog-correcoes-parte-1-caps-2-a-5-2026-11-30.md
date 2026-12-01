# Changelog — Correções da Fase 2: Parte I, Caps. 2 a 5 (30/11/2026)

Autoria: claude - pessoal (Sonnet 5.5 High). Pedido do usuário: auditar o conteúdo dos capítulos contra fontes primárias, corrigir os achados e deixar o PDF para depois das correções da Parte I.

## O que mudou

- `guia-engenharia-llms.html` (`859422cf24f8830b` → `f7d39c9f28753a2d`, `3.196.527` bytes):
  - **Cap. 2:** *background mode* da OpenAI descrito conforme a página vigente (resposta consultada por ID, janelas de 2 h e 8 h com desconto; sem "~10 min" nem HTTP 202); "memória exigida de 1 GB para 16 GB" (DMLS) no lugar de "pesos"; rascunho IETF `Idempotency-Key` atualizado para a revisão 09 de 21/11/2026 (HTML e Referências) e "Stripe e outras APIs de pagamento"; agentes ≈ 4× e multiagente ≈ 15× tokens (Anthropic); ">10 min migram para streaming ou lote".
  - **Cap. 3:** sexto passo do ciclo do DMLS = análise de negócio; ">95%" no lugar de "99%" (AIE, caso LinkedIn); removido "60%–80%" sem fonte; estudo da NASA: o custo de um erro sobe uma ordem de grandeza por fase; Scrum Guide só define a Definição de Pronto e Anthropic *Demystifying evals* no lugar de "Anthropic e OpenAI"; termos não verificáveis da NASA ("suficiente", "claramente").
  - **Cap. 4:** estudo de caso pede "três ajustes" (rubrica tem três); caso GoDaddy descrito como caso (prompt > 1.500 tokens, melhorou ao dividir), sem regra atribuída a Huyen; OpenAI GPT-6.2 manda omitir `temperature` e `top_p` ao migrar, sem condição de esforço.
  - **Cap. 5:** correlação de 0,87–0,90 passa a ser a de benchmarks do mesmo ranking (AIE, Tabela 4-5), não de "formatos do avaliador".
- `guia-engenharia-llms.pdf` (`749` páginas, `18.009.552` bytes, sha16 `c6625578cb1ef6f1`): regenerado e substituído; cópias anteriores em `arquivo/antes-correcao-cap2-2026-11-30/` e `arquivo/antes-correcao-caps-2-a-5-2026-11-30/` (fora do Git).
- `CLAUDE.md`: sha16 e referência a este changelog.

## Validação

- `guia.py fechar`: `0` falhas (`426` partes, `502` questões, `168` tabelas com `.rolagem`, `552` termos, `24` SVGs, `28` blocos Python OK, HTML sha16 `f7d39c9f28753a2d`, PDF sha16 `c6625578cb1ef6f1`).
- `testar-ferramentas.py`: `24` testes OK em `50.031s`.
- Blocos Python dos Caps. 2, 3, 4 e 5 reexecutados com `python3 -I`: saídas idênticas às declaradas.
- Não executados: `auditar-guia-navegador.mjs` (sem mudança de layout/JS/CSS), `executar_labs.py` e `executar_smoke.py` (HTML/docs não alteram laboratórios).

## Achados e pendências

- Detalhes por capítulo em `rascunho-local/revisao-conteudo/achados/cap-02.md` a `cap-05.md` (fora do Git).
- Pendente: Fase 2 das Partes II (Caps. 6–11), III (12–18) e IV (19–20).

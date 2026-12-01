# Changelog — Correções da Fase 2: Parte III, Caps. 12 a 18 (01/12/2026)

Autoria: claude - pessoal (Sonnet 5.5 High). Pedido do usuário: auditar o conteúdo dos capítulos contra fontes primárias (foco em cibersegurança no Cap. 12) e corrigir os achados. Fontes: OWASP Top 10 for LLM Applications 2025, MCP (Security Best Practices), NIST AI 600-1 e AI 100-1, LGPD, arXiv (Wallace, Denison, DeepSeek-V2, YaRN, FlashAttention-2, LoRA, QLoRA), Anthropic, OpenAI, Google Cloud, vLLM, llama.cpp, Ollama, LiteLLM, OpenRouter, OpenTelemetry, Langfuse, SWE-bench e os livros de Huyen, conferidas no cache local (17–24/11/2026) e, quando faltava, online em 01/12/2026.

## O que mudou

- `guia-engenharia-llms.html` (`c369bb57974c2676` → `71141efa50685abc`, `3.199.207` bytes). Nenhum achado crítico, alto ou médio; todos baixos, todos corrigidos (o último, Flex da OpenAI, veio no fechamento de lacunas):
  - **Contagem de partes** na abertura: Cap. 7 de 19 para 20, Cap. 12 de 17 para 19, Cap. 14 de 17 para 19 e Cap. 17 de 21 para 22 (iguais ao número de unidades `unidade-N-*`).
  - **Cap. 12:** o cenário do currículo com texto oculto é rotulado pelo OWASP como *Data Poisoning* no LLM08, e o LLM04 inclui embeddings (texto reescrito); a linha do Google na tabela de retenção passa a citar o registro de prompts para monitoramento de abuso; Greshake et al. (2023) ganha o identificador arXiv:2302.12173.
  - **Cap. 13:** NIST AI 600-1 GV-1.7-001 pede protocolos para desativar sistemas "quando necessário" (sem "emergência" na fonte); a Anthropic fala em milhares de ferramentas, não centenas; Huyen cita 96 falhas de pipelines de ML, não "incidentes de IA".
  - **Cap. 14:** os 93,3% do DeepSeek-V2 comparam-se ao DeepSeek 67B (modelo diferente), não só à MLA; a redução de mais de 20× do KV cache vem de um serviço em produção que combina três técnicas, não de MQA/GQA; nota da Anyscale sobre 100 tokens de entrada por token de saída.
  - **Cap. 15:** na Roblox, os 7× de latência e 8× de vazão vêm da quantização para 8 bits; o ajuste parcial precisa atualizar cerca de 25% dos parâmetros do BERT-large (explicação da questão p15-4b).
  - **Cap. 17:** "quatro noves" deixa de ser atribuído a Huyen (DMLS cap. 8) e vira exemplo do guia.
  - **Cap. 18:** cache implícito do Google: 90% no Gemini 2.5 e 3 e 95% no Gemini 4 e posteriores (mesmo ajuste feito no Cap. 9).
  - **Cap. 18 (fechamento de lacunas):** a OpenAI trata o Flex processing como recurso em desativação gradual, indisponível nos modelos mais novos; o texto passa a indicar o modo em segundo plano (janelas de 2 e 8 horas a 30% e 40% abaixo do padrão).
  - **Cap. 16:** nenhum desvio.
- `guia-engenharia-llms.pdf` (`750` páginas, `18.017.822` bytes, sha16 `56639be738f1a1df`): regenerado e substituído; cópias anteriores em `arquivo/antes-pdf-antes-da-parte-3-2026-12-01/` e `arquivo/antes-pdf-antes-do-fechamento-de-lacunas-parte-3-2026-12-01/`. Backup do HTML em `arquivo/antes-correcao-cap-12-2026-12-01/`.
- `CLAUDE.md`: sha16, páginas do PDF e referência a este changelog.

## Validação

- `guia.py fechar`: `0` falhas (`426` partes, `502` questões, `168` tabelas com `.rolagem`, `552` termos, `24` SVGs, `28` blocos Python OK).
- `testar-ferramentas.py`: OK.
- Conferência visual das páginas 354, 411, 469, 559, 599 e 613 do PDF (trechos alterados): sem quebra nem corte; o PDF cresceu uma página (749 para 750).
- Blocos Python dos Caps. 12 a 18 reexecutados com `python3 -I`: saídas idênticas às declaradas.
- Não executados: `auditar-guia-navegador.mjs` (sem mudança de layout/JS/CSS), `executar_labs.py` e `executar_smoke.py` (HTML/docs não alteram laboratórios).

## Achados e pendências

- Detalhes por capítulo em `rascunho-local/revisao-conteudo/achados/cap-12.md` a `cap-18.md` (fora do Git).
- Lacunas fechadas em 01/12/2026: EU AI Act (Art. 2, Anexo III de educação, GPAI), ISO/IEC 42001 e SOC 2 conferidos no texto; Ovadia, Rafailov (DPO), Hinton, Mixtral, PagedAttention, DistServe, SGLang, MX, Model Soups, TIES e Grammarly Flan-T5 conferidos nos artigos e em Huyen; Ollama, llama.cpp, vLLM, LiteLLM, OpenRouter e OpenAI Flex reconferidos ao vivo; SRE Book caps. 8 e 9, Microsoft (traces), Grafana, GitHub Actions, MLflow e Google ML.VALIDATE_DATA_DRIFT conferidos.
- Pendente: Fase 2 da Parte IV (Caps. 19 e 20) e reavaliação das 18 chaves ausentes do cache.

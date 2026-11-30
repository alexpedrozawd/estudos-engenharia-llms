# Changelog — Remoção das imagens e reauditoria do PDF (30/11/2026)

Autoria: claude - pessoal. Pedido do operador: remover por completo as imagens do material e conferir quebras e cortes no PDF.

## O que mudou

- `guia-engenharia-llms.html`: removidas as `20` aquarelas de abertura (`figure.imagem`, `data-imagem="cap-1"`..`"cap-20"`) e as `3` regras de CSS delas. Tamanho: `6.718.864` → `3.195.820` bytes (HTML final). Os `24` diagramas `<svg>` ficam (são conteúdo técnico, não imagem raster).
- `@media print`: `.page:not(#referencias) .fontes` ganhou `break-inside: avoid`. Antes, "Fontes da unidade" do Cap. 15 se partia e deixava a página 513 com 2 linhas.
- `ferramentas/validar-guia.py`: a checagem de molduras/imagens virou "sem imagens raster" e reprova `<img>`, `data-imagem=`, `class="imagem"` e `data:image/`. `ferramentas/guia.py`: tirou `molduras_imagem` do esqueleto de changelog (a chave de `contar` continua e vale `0`).
- Docs: `CLAUDE.md`, `README.md` e `requisitos-de-formato-html-do-material.md` (§8 e §9).
- Backup do HTML e do PDF anteriores: `arquivo/antes-remocao-das-imagens-2026-11-30/` (fora do Git).

## Auditoria do PDF novo (`749` páginas A4)

Método: `pdftotext -bbox-layout` (geometria de cada linha) e `-layout` (texto), mais 4 páginas renderizadas.

- Estouro lateral além das margens de `17 mm`: `0`. Margens esquerda e direita simétricas (`|esq − dir| ≤ 12 pt`) em todas as páginas.
- Questões partidas (página iniciando em alternativa, `Resposta:` ou terminando em "Pergunta"): `0`.
- Tabelas: `168`; as `7` suspeitas por cabeçalho repetido eram texto citado, não divisão (conferidas por leitura das páginas). Nenhuma tabela partida.
- Página quase vazia: só a última (referências). Duas páginas de fim de capítulo (`288` e `516`) ficam só com o bloco "Fontes da unidade", inteiro, antes de "Questões do capítulo".
- Vãos grandes no pé de página (`> 200 pt`): `74`. Vêm de blocos que não se partem (questão, código, tabela) ou de quebra obrigatória antes de capítulo/questões. É o custo de manter cada bloco inteiro.

## Validação

- `guia.py fechar`: `0` falhas (`validar-guia.py` `18 OK`, trechos `28 OK`, `426` partes, `502` questões, `168` tabelas, HTML sha16 `62f3b63fdf6c6be3`).
- `testar-ferramentas.py`: `24` testes OK.
- PDF substituído por `guia.py pdf --substituir --motivo remocao-das-imagens`.
- Não executados: `auditar-guia-navegador.mjs` (sem `playwright`/`axe-core`) e os laboratórios, que o HTML não afeta.

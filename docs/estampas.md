# Estampas de camisa

Prepara a estampa do cliente para impressão DTF: um PDF por tamanho de camisa e lado (frente, costas,
mangas), na medida exata da arte, que ocupa o maior tamanho possível dentro da área segura. Um lado pode
ter várias estampas (sem sobreposição); o PDF do lado tem o tamanho do conjunto. Tabela de medidas e
geometria em `modules/estampas.py` (valores "a confirmar" sinalizados), rotas em `modules/estampas_api.py`,
mockups em `modules/estampas_mockups.py` e tela em `static/estampas.js`. Prompts das fotos com modelo em
[prompts-mockups-estampas.md](prompts-mockups-estampas.md).

Mockups: fotos da camisa branca vestida (`<tipo>-<tamanho>-<vista>.png`, 1080 × 1350) com a máscara de
cada uma (`mask-<nome>.png`: tecido pintado, resto transparente ou preto). Para trocar fotos ou máscaras,
rode uma vez, com scipy instalado só para isso, `python modules/estampas_dados/preparar_mockups.py "<pasta>"`:
ele grava as fotos em JPG, as máscaras e as medidas de cada foto (escala, gola, mangas) em
`modules/estampas_dados/mockups/` e `mockups.json`. O sistema recolore a camisa, aplica a arte na medida
real e a deforma com o corpo (curva do tronco, volume pela luz da foto e dobras).

Desenho das camisas: `camisa-comum.svg` e `camisa-baby-look.svg`, em mm e na proporção real do tamanho M, com as
vistas `frente` e `costas`; em cada uma, `contorno-<vista>` (silhueta fechada), `detalhes-<vista>` (linhas com traço),
`largura-<vista>` (axila a axila) e `altura-<vista>` (ombro à barra). Para trocar, salve os SVGs novos numa pasta e rode
`python modules/estampas_dados/extrair_camisas.py "<pasta>"`: ele mede o desenho e regrava
`modules/estampas_dados/camisas.json`. O sistema ajusta cada desenho à largura do peito e à altura de cada tamanho.

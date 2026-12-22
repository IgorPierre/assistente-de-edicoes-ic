# Assistente de Edições — Indoor Channel

Sistema web da Indoor Channel para preparar o que vai para as telas: padroniza artes, monta vídeos e gera VTs de ofertas. Roda no navegador, num PC da empresa ou no servidor ([assistente-edicao.indoorchannel.com.br](https://assistente-edicao.indoorchannel.com.br)).

## Ferramentas

| Ferramenta | O que faz | Detalhes |
|---|---|---|
| Imagens | Padroniza artes nos formatos das telas (1280×720, 720×1280 ou personalizado) e exporta VT 1, VT 2… em JPG/PNG | [docs/imagens.md](docs/imagens.md) |
| Vídeos | Monta vídeos em timeline com cortes, faixas, logos e áudio; exporta MP4 em fila | [docs/videos.md](docs/videos.md) |
| Ofertas | Gera VTs de ofertas de supermercado a partir de templates e encartes em PDF | [ofertas/README.md](ofertas/README.md) |
| Cartelas de VT | Organiza pedidos, monta e revisa cartelas 1280×720 e prepara materiais para o Photoshop | [cartelas/README.md](cartelas/README.md) |
| Molduras de TV | Cria a moldura da TV do cliente: folha de impressão e faca de corte em PDF | [docs/molduras.md](docs/molduras.md) |
| Estampas de camisa | Prepara estampas para impressão DTF, com mockups | [docs/estampas.md](docs/estampas.md) |
| Logo EAP | Remove o fundo ou vetoriza a logo; entrega PNG 1024×1024 em fundo branco, preto e transparente | — |
| Vetorização M6S | Converte a logo em peças vetoriais de 12 mm de altura, em DXF para o corte a laser | — |
| Relatórios | Horas e tarefas da equipe a partir do Clockify | [docs/relatorios.md](docs/relatorios.md) |

## Como executar

**Windows:** instale o Python 3.12 ou superior, abra `Instalar.bat` uma vez e depois `Iniciar.bat`. Acesse http://localhost:8080 no Chrome ou Edge; colegas da rede usam http://NOME-DO-PC:8080.

**macOS:** use `Instalar.command` e `Iniciar.command`.

Passo a passo completo: [docs/manual-de-uso.md](docs/manual-de-uso.md). Mídias, edições e histórico ficam na pasta `dados`, fora do Git.

## Servidor

O servidor roda em Docker (`deploy/`) e tem login com cargos e convites: [docs/usuarios-e-acesso.md](docs/usuarios-e-acesso.md). Todo push na `main` com os testes passando é publicado automaticamente: [docs/ci-cd.md](docs/ci-cd.md).

## Desenvolvimento

- **Tecnologia:** Python (Waitress, Pillow, PyMuPDF, SQLite), interface em HTML/CSS/JavaScript, FFmpeg para vídeo e Node.js para o motor de Ofertas.
- **Testes:** `.venv/Scripts/python.exe -m unittest discover -s tests -q`; detalhes em [docs/testes.md](docs/testes.md).
- **Versões:** `version.py` define a versão exibida; cada lançamento entra no [CHANGELOG.md](CHANGELOG.md).
- **Outros documentos:** pasta [docs/](docs/).

As logos e a identidade visual pertencem à Indoor Channel.

# Testes

```powershell
.venv/Scripts/python.exe -m unittest discover -s tests -q
node tests/test_undo.cjs
cd ofertas/motor && npm test   # contrato de templates de Ofertas
```

A V1.13.0 tem 220 testes Python, incluindo os do módulo Ofertas (os 20 que dependem do motor são pulados sem Node.js e o do extrator com encartes reais conferidos é pulado sem `OFERTAS_ENCARTES`), além de cinco testes JavaScript e oito testes do contrato em `ofertas/motor`. Os testes de vídeo usam
FFmpeg e arquivos sintéticos temporários. Node.js é necessário apenas para os testes JavaScript.
O teste de navegador em `tests/test_composition_browser.cjs` usa Playwright, uma instância
isolada, um vídeo sintético de cinco segundos e imagens verdes/amarelas ao lado dele.
Verifica faixas, biblioteca, preparação de fontes, imagens, encaixe, prévia, atalhos,
desfazer/refazer, recuperação, compatibilidade com montagens antigas e exportação.
Os testes `test_video_browser.cjs` e `test_montage_browser.cjs` registram os fluxos das
etapas iniciais do desenvolvimento e não correspondem à interface atual.
`tests/test_compact_browser.cjs` confere cinco dimensões de tela, separação da exportação,
rolagem interna, reprodução compacta e dicas com atraso de três segundos.
`tests/test_timeline_navigation_browser.cjs` confere tempo digitado, régua, limites de
zoom, navegação em uma hora e logo na biblioteca/faixa, com transparência e recuperação.
`tests/test_projects_browser.cjs` confere arraste externo, timelines, copiar/colar,
renomeação, exclusão, desfazer/refazer, recuperação e exportação real da fila.
`tests/test_queue_cancel_browser.cjs` cancela durante o segundo item de uma fila real
e confere o arquivo concluído, fila pendente salva, numeração e nova tentativa.
Verificações manuais de cada versão: [validacao.md](validacao.md).

## Executável portátil

Código de empacotamento em `packaging/`; consulte [packaging/LEIA-ME.md](../packaging/LEIA-ME.md). Arquivo único com lançador C/MinGW, Python Windows embutido, FFmpeg/FFprobe e janela Edge/Chrome em modo aplicativo. Sem PyInstaller.

Build Windows de 07/10/2026: 117 testes Python aprovados, 19 pulados, cinco testes JavaScript de desfazer e oito de contrato aprovados. O teste automatizado do executável confirmou imagens, vídeo com áudio, DXF, EAP e limpeza dos temporários. A janela do navegador, o seletor nativo e o fechamento pelo lockfile ainda precisam de validação manual. Ofertas mantém a dependência externa de Node.js e do motor instalado.

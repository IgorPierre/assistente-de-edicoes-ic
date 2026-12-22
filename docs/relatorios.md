# Relatórios (Clockify)

A equipe registra o tempo no Clockify; a tela **Relatórios** (só superadmins, no servidor com login) lê os registros
do mês pela API e mostra horas registradas, tarefas, alterações e colaboradores; horas por etiqueta, projeto,
colaborador e tarefa; tarefas com mais alterações e todos os registros com filtro. **Exportar PDF** e
**Exportar Excel** geram o mesmo mês. Tarefa é a descrição do registro (vários registros com a mesma descrição são a
mesma tarefa); alteração é a tarefa com "alteração" na descrição ou numa etiqueta. Os dados ficam 2 minutos em
memória; **Atualizar** busca de novo. Cronômetro esquecido ligado conta só até o fim do mês do relatório.

- **Chave:** variável de ambiente `CLOCKIFY_API_KEY` (Clockify → Preferências → Avançado → Gerar chave de API). No
  servidor, ela vem do secret `CLOCKIFY_API_KEY` do GitHub: a cada deploy a CI grava `deploy/.env` no pacote enviado
  à VM, e o `compose.yaml` a repassa ao sistema. Trocou a chave? Atualize o secret; ela chega ao servidor no
  próximo push na `main`. A chave nunca vai para o repositório.
- **Espaço de trabalho:** o ativo do dono da chave; `CLOCKIFY_WORKSPACE` fixa outro pelo id.
- Para ver a equipe inteira, a chave precisa ser de um administrador do espaço de trabalho no Clockify.
- O cronômetro próprio do sistema (caixa "Nova atividade" antes das ferramentas) está guardado e desligado;
  `INDOOR_CRONOMETRO=1` religa.

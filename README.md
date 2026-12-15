# Agente pessoal

Memória e "código" do agente pessoal do Ref. Cada rotina agendada é uma sessão nova do Claude que lê `CLAUDE.md`, `Perfil.md` e o prompt em `Sistema/rotinas/`, usa os conectores e faz commit do que mudou. Para desfazer qualquer coisa: `git revert`.

## Estrutura

- `CLAUDE.md`: regras globais (autonomia, segurança, fontes da verdade).
- `Perfil.md`: preferências explícitas e aprendidas.
- `Sistema/rotinas/`: um arquivo por rotina.
- `Sistema/log.md`, `Sistema/suspeitos.md`, `Sistema/observacoes.md`: falhas, conteúdo hostil, observações para aprendizado.
- `Diario/`: um arquivo por dia.
- `Revisoes/`: revisões semanais.
- `Estudos/<materia>/`: resumos de aula e tópicos mais cobrados (cópia em Google Docs no Drive, pasta Estudos Faculdades).
- `Sistema/pendencias.md`: pendências (substitui as tarefas do Notion).
- `Sistema/drive.md`: ids das pastas do Drive.

## Rotinas

| Quando | Rotina | Status |
|---|---|---|
| Todo dia 21h | Resumo do dia seguinte | pausada nas férias, volta 01/02/2027 |
| Domingo 18h | Revisão semanal (avaliações e pendências; plano de estudos em pausa) | ativa |
| Todo dia 20h30 | Material de aula (Canvas, e-Disciplinas) + resumo no Drive | pausada nas férias, volta 01/02/2027 |
| Segunda ~9h40 | Restaurantes Beatriz (jantar mensal: data, confirmação, reserva) | ativa |
| Todo dia ~9h | Triagem de email (só aviso em tópicos, sem rascunho) | ativa |
| ~~Semanal~~ | ~~Entidades (HJE, InovaBio, IC)~~ | cancelada em 15/12/2026: Ref deixou a diretoria da HJE e da InovaBio e vira conselheiro |

## Para mudar algo

Edite o arquivo da rotina ou `Perfil.md` aqui mesmo, ou peça ao Claude no chat.

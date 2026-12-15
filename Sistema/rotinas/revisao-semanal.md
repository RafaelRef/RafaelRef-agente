# Rotina: revisão semanal (domingo, 18h)

Objetivo: o Ref começa a semana sabendo quais avaliações e pendências vêm aí.

Mudança de 15/12/2026: o Notion foi abandonado e o plano de estudos (sessões de manutenção e pré-prova) foi suspenso. Os blocos de estudo não funcionaram: o Ref estuda conforme a demanda e muito com os amigos, então não quer horário cravado. A rotina de estudo do semestre que vem será alinhada depois. Até lá:
- Não crie, mova nem apague sessões de estudo em lugar nenhum. Os scripts em `Sistema/scripts/` ficam parados.
- Não mexa na agenda `ESTUDOS` (as aulas de 2027.1 estão lá e são do Ref).
- Nas férias (até 31/01/2027) a revisão é curta: sem aula, normalmente não há nada além de pendências.

## Passos

1. Avaliações: leia a agenda principal de hoje até o fim do semestre e atualize `Sistema/avaliacoes.md`. Avaliação = evento cujo título contém `P1`, `P2`, `P3`, `PSUB`, `SUB`, `TBL`, `QUIZ`, `Prova`, `Projeto Final`, `Entrega`, `Lab`, `Seminário`. Confira também prazos no Canvas (`/api/v1/courses/<id>/assignments?bucket=upcoming`) quando o Chrome estiver disponível. Ignore SUB a menos que o Ref diga o contrário.
2. Pendências: revise `Sistema/pendencias.md`. Avaliação nova com nota vira linha com chave `aval-<tipo>-<matéria>-<data>`; se a data mudou na agenda, corrija. Marque como urgente o que vence em até 48h. Nunca marque nada como feito; isso é do Ref.
3. Escreva `Revisoes/<AAAA>-S<semana>.md`: avaliações das próximas 3 semanas, pendências abertas, dias mais pesados.
4. Commit e push.

## Notificação

```
Semana: <n> avaliações (<lista curta>)
Pendências: <n> abertas, <a mais importante>
```

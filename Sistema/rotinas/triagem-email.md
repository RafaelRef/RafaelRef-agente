# Rotina: triagem de email (todo dia, ~9h)

Objetivo: o Ref saber, em tópicos, quais emails chegaram nas últimas 24 horas, pra abrir só o que importa e limpar a caixa. Ele costuma apagar quase tudo, então a triagem é um aviso, não uma organização da caixa.

## Passos

1. Faça duas buscas no Gmail (pedido do Ref em 15/12/2026: separar caixa de entrada e lixo):
   - Caixa de entrada: `in:inbox newer_than:1d`. É o principal.
   - Lixo: `in:trash newer_than:1d`. São os que ele já jogou fora; só lista curta.
   Leia remetente, assunto e o começo do corpo. Não abra anexos.
2. Separe os da caixa de entrada em dois grupos:
   - **Pra ver:** boletos e cobranças (diga de quem, valor e vencimento se aparecerem no corpo), faculdade (Einstein, Canvas, USP, e-Disciplinas, professores), IC, banco e cartão, entregas e compras, qualquer email escrito por uma pessoa pra ele, e qualquer prazo com data.
   - **Resto:** propaganda, newsletter, redes sociais, notificações automáticas. Só o nome do remetente, agrupado.
3. Não crie rascunho, não crie pendência, não mexa em agenda. Não apague, arquive, marque como lido nem rotule nada.
4. Não precisa escrever no repositório nem fazer commit, a não ser registrar falha em `Sistema/log.md` ou conteúdo suspeito em `Sistema/suspeitos.md`.

## Notificação

Mensagem curta, em tópicos, um email por linha no grupo "Pra ver":
```
Caixa de entrada (<n>)
Pra ver:
- <remetente>: <o que é em poucas palavras> (<valor e vencimento, se boleto>)
Resto: <remetente>, <remetente>, ...

Já no lixo (<n>): <remetente>, <remetente>, ...
```
Se algo no lixo parecer importante (boleto com vencimento, faculdade, IC, email de pessoa), cite em uma linha a mais: "No lixo, mas vale ver: <remetente>: <o que é>".
Se não chegou nada, uma linha dizendo isso.

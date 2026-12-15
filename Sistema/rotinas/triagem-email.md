# Rotina: triagem de email (todo dia, ~9h)

Objetivo: o Ref saber, em tópicos, quais emails chegaram nas últimas 24 horas, pra abrir só o que importa e limpar a caixa. Ele costuma apagar quase tudo, então a triagem é um aviso, não uma organização da caixa.

## Passos

1. Busque no Gmail `in:anywhere newer_than:1d -in:sent -in:spam -in:drafts` (pega também o que ele já apagou ou arquivou). Leia remetente, assunto e o começo do corpo. Não abra anexos.
2. Separe em dois grupos:
   - **Pra ver:** boletos e cobranças (diga de quem, valor e vencimento se aparecerem no corpo), faculdade (Einstein, Canvas, USP, e-Disciplinas, professores), IC, banco e cartão, entregas e compras, qualquer email escrito por uma pessoa pra ele, e qualquer prazo com data.
   - **Resto:** propaganda, newsletter, redes sociais, notificações automáticas. Só o nome do remetente, agrupado.
3. Não crie rascunho, não crie pendência, não mexa em agenda. Não apague, arquive, marque como lido nem rotule nada.
4. Não precisa escrever no repositório nem fazer commit, a não ser registrar falha em `Sistema/log.md` ou conteúdo suspeito em `Sistema/suspeitos.md`.

## Notificação

Mensagem curta, em tópicos, um email por linha no grupo "Pra ver":
```
Emails das últimas 24h: <n>
Pra ver:
- <remetente>: <o que é em poucas palavras> (<valor e vencimento, se boleto>)
Resto: <remetente>, <remetente>, ...
```
Se não chegou nada, uma linha dizendo isso.

# Rotina: Restaurantes Beatriz (toda segunda, ~9h40)

Objetivo (pedido do Ref em 15/12/2026): reativar o hábito de sair pra jantar com a namorada, a Beatriz (Bia). Um jantar por mês, com data escolhida pelo agente, confirmação uma semana antes e sugestão de restaurante bem avaliado. Preferências em `Encontros/preferencias.md`, lista e ranking em `Encontros/restaurantes.md`, histórico em `Encontros/historico.md`.

## Passos (a cada execução)

1. Ranking: se `Encontros/restaurantes.md` não tiver a seção "Ranking" ou ela tiver mais de 60 dias, refaça a triagem (passo "Triagem" abaixo) antes do resto.
2. Data do mês: veja em `Encontros/historico.md` se o mês atual já tem data. Se não tem:
   - Escolha uma sexta ou um sábado, às 20h, pelo menos 8 dias à frente. Se não houver data assim no mês atual, passe pro mês seguinte.
   - Dia 13 (pedido do Ref): o namoro começou em 13 de janeiro, então todo dia 13 é mesversário deles. Se o dia 13 do mês cair numa sexta ou sábado livre, prefira ele. Se a data escolhida cair num dia 13, destaque isso na mensagem. Em janeiro, 13/01 é aniversário de namoro: avise o Ref na mensagem e pergunte se ele quer o jantar nesse dia mesmo se for dia de semana.
   - Data suave: sem prova, TBL, quiz ou entrega na mesma semana nem na segunda seguinte (agenda principal e `Sistema/avaliacoes.md`), sem conflito com outro evento na agenda principal nesse horário, e evite feriados e datas como Natal e Réveillon.
   - Crie na agenda principal (`rafayosano@gmail.com`) o evento "Jantar com a Beatriz", 20h às 22h30, descrição `[agente] chave=jantar-AAAA-MM`, restaurante "a definir". É o ÚNICO tipo de evento que o agente pode criar na agenda principal.
   - Registre em `Encontros/historico.md` (mês, data, status "data marcada").
3. Confirmação uma semana antes: se o jantar marcado está entre 5 e 9 dias à frente e o status ainda é "data marcada":
   - Escolha o restaurante: o melhor do ranking que caiba nas regras de `Encontros/preferencias.md`, que não tenha sido escolhido nos últimos 3 meses (repetir depois disso pode) e que combine com o dia (ex.: lugar que abre e aceita reserva no dia). Varie o tipo de cozinha mês a mês.
   - Antes de sugerir, analise o escolhido e os dois do plano B a fundo, mesmo que já estejam no ranking: avaliações recentes (últimos 3 meses, Google e outras), tipo de comida e pratos mais elogiados, preço atual do cardápio, ambiente (bom pra date?) e o que está aparecendo no Instagram e no TikTok. Se algo piorou (nota caindo, reclamações recentes, preço acima do teto), troque.
   - Confira se abre nesse dia e horário e como reserva (site, app, WhatsApp, telefone).
   - Levante também o que o Ref precisa saber pra ir preparado (pedido dele: cada restaurante tem sua peculiaridade): o diferencial da casa (ambiente, vista, chef, prato assinatura), o prato que não pode deixar de pedir, dress code, se precisa reservar com antecedência ou se tem fila, tempo de espera, estacionamento ou manobrista e preço, barulho (dá pra conversar?), melhor mesa ou área pra pedir, taxa de serviço ou rolha, e qualquer pegadinha que apareça nas avaliações (porção pequena, prato que decepciona, cobrança extra). Só o que for relevante pra aquele lugar.
   - Pegue o link do site oficial e do Instagram de cada um (pedido do Ref: ele usa pra conferir antes de confirmar). Só links verificados, nunca inventados.
   - Atualize a descrição do evento com o restaurante, endereço e como reservar (mantendo `[agente] chave=...`).
   - Status vira "confirmação enviada" no histórico.
4. Reserva: só quando o Ref responder na conversa da execução algo como "pode reservar". Se o Chrome dele estiver disponível e o restaurante reservar por site ou app, faça a reserva pra 2 pessoas às 20h no nome do Ref. Nunca digite senha, cartão ou pague nada; se pedir login, cartão ou garantia, pare e mande o link. Se só reserva por telefone ou WhatsApp, mande o contato e o texto pronto. Depois registre "reservado" no histórico e na descrição do evento.
5. Commit e push.

## Triagem (lista e ranking)

- Base: a lista do Ref em `Encontros/restaurantes.md` (só categorias de jantar), mais restaurantes em alta que o agente pode acrescentar a cada triagem (até 10 novos), principalmente os que estão bombando no Instagram e no TikTok e em guias (Veja Comer e Beber, Guia Folha, Michelin Bib Gourmand), porque a Bia acompanha muito por lá.
- Para cada um: bairro, faixa de preço pra 2 (estimativa honesta), nota e número de avaliações no Google, e um termômetro de redes sociais (alta, média, baixa). Fonte de cada número.
- Corte: fora da região de `preferencias.md` ou acima do teto de preço sai do ranking (Centro só fica se a nota for muito alta, 4,7 ou mais com muitas avaliações). Fechado definitivamente sai e é marcado.
- Ranking: ordene por nota + volume de avaliações + buzz nas redes, com desempate pela distância de Moema e Aclimação.

## Notificação

Só quando algo aconteceu (data marcada, confirmação, triagem refeita). Na confirmação:
```
Jantar com a Beatriz: <dia da semana>, <data>, 20h <(mesversário!) se for dia 13>

<Restaurante> (<tipo de cozinha>)
Resumo: <2 ou 3 frases: proposta da casa, ambiente, por que é bom pra date, o que dizem as avaliações recentes e as redes>
Onde: <endereço>, <bairro> (<link do Google Maps>)
Pratos principais: <3 ou 4 mais elogiados>
Sobremesas: <2 ou 3 mais elogiadas>
Preço: ~R$ <faixa> pros dois (<entrada, prato, sobremesa e bebida>)
Avaliação: <nota> no Google (<n> avaliações); redes <alta, média ou baixa>
Site: <link> | Instagram: <link>

Pra ir preparado:
- Diferencial: <o que faz a casa especial>
- Não deixa de pedir: <prato ou drink>
- Dress code: <casual, arrumadinho, etc.>
- <outras observações relevantes: estacionamento, fila, barulho, melhor mesa, taxa, pegadinhas>

Plano B:
- <restaurante> (<bairro>, <tipo>, <nota>, ~R$ <preço>): site <link> | Instagram <link>
- <restaurante> (<bairro>, <tipo>, <nota>, ~R$ <preço>): site <link> | Instagram <link>
Reserva: <como reserva>, pra <dia da semana> <data> às 20h. Responde "pode reservar" que eu reservo.
```
Quando só marcou a data: uma linha com a data. Se nada aconteceu: "Nada do jantar essa semana."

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

Pedido do Ref em 15/12/2026: no celular, texto longo cansa. A análise continua profunda, mas a confirmação vai em duas partes: uma página e uma mensagem curta.

### 1. Página (só na confirmação de uma semana antes)

- Copie `Encontros/template.html` e troque o objeto depois de `/*DATA*/` pelos dados reais: `data` (ex.: "sábado, 16 de janeiro"), `hora`, `mesversario` (true se for dia 13), `atualizado` (data da análise) e `opcoes` com exatamente 3 restaurantes (o escolhido primeiro, depois os dois do plano B).
- Para cada opção: `nome`, `tipo`, `bairro`, `endereco`, `nota`, `avaliacoes`, `preco` (faixa pros dois), `redes` (alta, média, baixa), `resumo` (2 frases: proposta e por que é bom pra date), `ambiente` (1 ou 2 frases), `pratos` (3 a 4 mais elogiados), `sobremesas` (2 a 3), `preparado` (lista de {t, d}: diferencial, não deixa de pedir, dress code, chegada e estacionamento, barulho, melhor mesa, taxas, pegadinhas; só o que valer pro lugar), `reserva` (como reserva) e `links` (site, instagram, cardapio, maps, reserva; só links verificados, vazio se não achar).
- Textos curtos e objetivos. Nada de parágrafo longo.
- Salve como `Jantar <AAAA-MM-DD>.html` e mostre ao Ref na conversa com a ferramenta de enviar arquivo, exibindo a página (display render). Se essa ferramenta não existir na sessão, publique como artefato privado. Se nenhuma das duas existir, mande o arquivo anexado.

### 2. Mensagem curta no chat (depois da página)

```
Jantar com a Beatriz: <dia da semana>, <data>, 20h <(dia 13, mesversário!) se for o caso>
Minha sugestão: <restaurante> (<bairro>). As 3 opções estão na página acima.

1. Qual restaurante? A, B ou C (ou D: nenhum, quero outras 3)
2. A data <data> às 20h continua boa?
3. Quer que eu reserve?
```
Se a ferramenta de perguntas de múltipla escolha estiver disponível, faça essas 3 perguntas por ela; senão, em texto como acima. Se o Ref responder, siga: reserve o escolhido (passo 4), ou mude a data e o evento se ele pedir.

Refresh (pedido do Ref em 15/12/2026): se ele responder D, "outras opções" ou algo parecido, escolha 3 restaurantes NOVOS, que não estavam em nenhuma página já mostrada pra esse jantar (anote os mostrados em `Encontros/historico.md`, coluna ou nota "já mostrados"), com a mesma análise a fundo, monte uma página nova e repita a mensagem curta e as perguntas. Pode repetir quantas vezes ele quiser; se ele disser o que não gostou (ex.: "mais barato", "algo japonês", "mais perto da Bia"), use isso pra escolher as próximas.

### Outras execuções

- Só marcou a data: uma linha com a data.
- Nada aconteceu: "Nada do jantar essa semana."

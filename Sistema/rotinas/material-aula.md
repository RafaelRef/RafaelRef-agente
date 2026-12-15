# Rotina: material de aula (todo dia, 20h30)

Status: em pausa nas férias. Volta em 01/02/2027 com as matérias de 2027.1; os ids de cursos abaixo são de 2sem2026 e precisam ser atualizados. Se rodar antes disso, termine sem fazer nada e com uma linha dizendo que está em pausa.

Depende do Chrome do Ref ligado com a extensão Claude in Chrome e logado no Canvas e no e-Disciplinas. Nunca digite senha; se pedir login, pare e avise.

## Canvas (Einstein) — testado em 2026-10-14, funciona

- Base: `https://einstein.instructure.com`. A API responde com a sessão do navegador, sem token.
- Cursos: `GET /api/v1/courses?enrollment_state=active&per_page=50` (ler com get_page_text).
  Ids atuais: Bioética 46174, Bio Sist. Digestório/Endócrino/Hemato (BSDigEH) 46178, Biomateriais 45055, Física Médica 46179, Modelagem e Simulação 46180, Sistemas Digitais 46181. Ignorar 24756 (CPA), 31026 (Graduação), 46393 (Código Social, Ref é professor).
- Arquivos novos: `GET /api/v1/courses/<id>/files?sort=updated_at&order=desc&per_page=10`. Compare com `Sistema/material-visto.md`.
- Leitura: abra `/courses/<id>/files/<file_id>` (visualizador, NÃO o link `download`). O texto fica dentro do visualizador e get_page_text não pega; leia por screenshot: clique em tela cheia, diminua o zoom 2x e role, usando zoom na região do documento.
- Arquivos `.cv` (CircuitVerse) e `.csv` não são slides: só registre que existem.

## e-Disciplinas (Poli) — login ok, leitura pendente

- Base: `https://edisciplinas.usp.br`. A lista em /my/courses.php carrega vazia para o leitor; use a AJAX do Moodle via javascript na página:
  `core_course_get_enrolled_courses_by_timeline_classification` (classification inprogress) e `core_courseformat_get_state` (courseid) para listar recursos.
- Ids 2sem2026: TCC 144956, Cidades Inteligentes 142512, PCC3412 145010, PEF3401 143508, PEF3402 144954, PTR3432 144264, PTR3514 145054, PTR3522 145852 e 146072, PTR3534 144092.
- O ícone do recurso na página do curso (`li.activity.modtype_resource img`, ex.: `f/pdf`) diz o tipo antes de abrir. `core_course_get_contents` NÃO está disponível.
- `mod/resource/view.php` redireciona para `pluginfile.php/...`. PDF abre no visualizador do Chrome (testado 2026-10-14, não baixou). O Ref liberou download em 2026-10-14, mas prefira o método abaixo, que não salva nada.

## Método preferido para PDF: extrair texto na própria página (testado, rápido)

Com a aba numa página HTML do mesmo site (ex.: a página do curso), rode no javascript_tool:
1. `const pdfjs = await import('https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.2.67/pdf.min.mjs'); pdfjs.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.2.67/pdf.worker.min.mjs';`
2. Pegue a URL do pluginfile (abra o view.php uma vez e leia a URL da aba, ou procure `pluginfile.php` no HTML), faça `fetch(url).then(r=>r.arrayBuffer())`, `getDocument({data})`, junte `getTextContent()` de cada página e guarde em `window.__txt`.
3. NÃO retorne o texto inteiro: a extensão bloqueia respostas com URLs e trunca respostas longas. Remova links (`/\S*(https?:|www\.|\?|=|&)\S*/g`), remova o rodapé repetido e devolva em blocos de 6 páginas, até ~1900 caracteres por chamada, usando browser_batch.
4. Páginas sem texto são imagens/gráficos: anote e, se forem importantes, leia por screenshot.
No Canvas (testado 2026-10-15, funciona): o fetch do link `download` falha (CORS). Em vez disso abra `/courses/<id>/files/<file_id>`, espere o iframe cujo src contém `canvadoc_session`, faça `location.href = iframe.src` (vai para canvadocs.instructure.com/1/sessions/<sessão>/view) e, nessa página, o PDF está no mesmo domínio em `location.pathname.replace(/\/view$/,'') + '/file/file.pdf'`. Rode o pdf.js ali. Não retorne a URL da sessão (a extensão bloqueia).
- Respostas do javascript_tool truncam por volta de 1000 caracteres: use blocos de ~950.
- Slides com animação incremental repetem texto: descarte a página cujo texto é prefixo da seguinte.
- Cursos do Canvas sem aba Arquivos (Bioet, BSDigEH, FisMed, ModelS) dão 403 em `/files`; liste por `/api/v1/courses/<id>/modules?include[]=items&per_page=50` (itens tipo File) e pegue `updated_at` em `/api/v1/courses/<id>/files/<file_id>`.
- e-Disciplinas: `fetch('/mod/resource/view.php?id=<cmid>&redirect=1')` já devolve o PDF (mesmo domínio), sem abrir a aba. Recurso mais novo = maior cmid.
PPTX: não testado. Mesma ideia com JSZip (cdnjs) lendo `ppt/slides/slide*.xml`.

## Passos

1. Liste material novo nas duas plataformas (prioridade para aulas dos próximos 2 dias e Einstein). Leitura e resumo: máximo 6 por execução. Cópia para o Drive (passo 2): todo material novo, sem limite.
2. Cópia do arquivo no Drive (pedido do Ref em 15/12/2026): todo slide ou material novo (PDF, PPTX, DOCX, XLSX) de qualquer matéria das duas faculdades vai, no formato original, para a pasta da matéria em `Estudos Faculdades/<faculdade>/<semestre>/<matéria>/` (ids em `Sistema/drive.md`). Exemplo: slide novo de Engenharia Clínica no Canvas vai para `Faculdade Einstein/2027.1 (7º semestre)/EngClin (CEP)`.
   - Baixe pelo Chrome do Ref (link de download do Canvas ou `pluginfile.php` do e-Disciplinas); o arquivo cai em `Downloads` no computador dele.
   - Traga o arquivo para a sessão com as ferramentas do computador (`device_stage_files`) e suba para a pasta da matéria com `create_file` do Google Drive, usando referência de arquivo (`sha256:<hash>:<caminho>`), nunca base64 digitado.
   - Nome no Drive (pedido do Ref): `Aula NN AAAA-MM-DD <título>`, com o número da aula com dois dígitos e a data da aula. Ex.: `Aula 03 2027-02-17 Gestão de equipamentos.pdf`. O número vem do próprio material ou do módulo ("Aula 3"); se não houver, use a sequência da matéria registrada em `Sistema/material-visto.md`. A data é a da aula na agenda; se não der para saber, use a data de publicação. Material que não é de uma aula (plano de ensino, lista, gabarito) fica sem número: `AAAA-MM-DD <título>`.
   - Antes de subir, procure na pasta um arquivo com o mesmo nome (idempotência); se existir e o da plataforma for mais novo, suba com ` atualizado AAAA-MM-DD` no fim do nome, sem apagar o antigo.
   - Matéria sem pasta (ex.: matérias da Poli 2027.1): crie a pasta dentro do semestre com a sigla da matéria e registre o id em `Sistema/drive.md`.
   - Não apague nada no computador do Ref nem no Drive.
   - Se o download ou o upload falhar, registre em `Sistema/log.md`, siga com o resto e cite em uma linha na notificação.
3. Leia cada material (até 6) no visualizador ou pelo texto extraído.
4. Escreva `Estudos/<materia>/<chave>.md`: conceitos-chave curtos, pré-requisitos e o que revisar, link para o original. Lista de exercício: o que cada questão pede, sem resolver. Prova antiga: atualize `Estudos/<materia>/topicos-mais-cobrados.md`.
5. Caderno da matéria (pedido do Ref em 15/12/2026): cada matéria tem UM Google Doc só, o caderno, na pasta da matéria no Drive, com nome `<matéria> Caderno <semestre>` (ex.: `EngClin (CEP) Caderno 2027.1`). O Ref escreve as anotações da aula dentro dele, então ele cresce aula a aula.
   - Quando aparecer material da próxima aula (pré-aula, slides publicados antes da aula), acrescente no FIM do caderno uma seção nova:
     - título `Aula NN AAAA-MM-DD Pré-aula: <assunto>` (mesma regra de número e data do passo 2);
     - resumo do assunto pra ele chegar na aula sabendo o essencial: conceitos-chave, pré-requisitos, o que prestar atenção e o que ler antes, em tópicos curtos, com o link do material original;
     - logo abaixo, um subtítulo `Anotações da aula` vazio, onde o Ref escreve durante a aula.
   - Se o caderno ainda não existir, crie com essa primeira seção e registre o id em `Sistema/drive.md`.
   - Só ACRESCENTE no fim. Nunca apague, reescreva nem mova o que já está no caderno, principalmente as anotações do Ref.
   - Idempotência: antes de acrescentar, procure no caderno o título `Aula NN AAAA-MM-DD Pré-aula`; se já existe, não repita. Se o material da mesma aula for atualizado, acrescente uma linha `Atualização AAAA-MM-DD:` no fim da seção dessa aula só se ela ainda estiver sem anotações do Ref; se já tiver anotações, crie a atualização como seção nova no fim.
   - Material que não é pré-aula (lista, gabarito, slide publicado depois da aula) não abre seção nova: vai só para a pasta (passo 2) e, se for útil, uma linha em `Estudos/<materia>/`.
6. Pendências: tudo no material que pede ação do Ref (instalar programa, entregar, ler antes, levar algo) vira uma linha em `Sistema/pendencias.md`, com prazo quando houver e chave `<plataforma>-<id>-<assunto>`. Busque a chave antes de criar.
7. Registre em `Sistema/material-visto.md` (plataforma, curso, id, nome, data, e se foi copiado para o Drive).
8. Commit e push.

## Notificação

```
Material: <n> novos lidos (<matérias>), <n> arquivos copiados pro Drive
Pendências: <n> novas (<a mais urgente>)
<falhas em uma linha, se houver>
```
Se o Chrome não estiver disponível: uma linha dizendo que pulou o dia.

## Decisões

- 2026-10-14: Ref liberou download no e-Disciplinas.
- 2026-12-15: Ref pediu que todo slide novo das duas faculdades seja baixado e guardado no Drive, na pasta da matéria. Para ler e resumir, extrair o texto na página continua sendo o método mais rápido.

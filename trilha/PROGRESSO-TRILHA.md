# Progresso da trilha — Jeziel

> Atualizado pela rotina da trilha (seg–sex, 11h). Grade: trilha/GRADE.md. Início: 07/12/2026.
> A partir de 14/12/2026: plano de 3 MESES, 2 AULAS POR DIA (~1h), grade compacta de 119 aulas (fim previsto ~11/03/2027; limite 12/03). Só seg–sex: sábado e domingo não tem aula. Hacking ético virou trilha própria depois.
> Escala por aula/conceito: 0 = não viu · 1 = reconhece · 2 = explica com as próprias palavras · 3 = aplica num caso novo.

## Posição atual
- 17/12 CONCLUÍDO (feito e corrigido NO CHAT, ≈2,75/4): NÃO gerar outro dia em 17/12. Dias sem resposta: 0.
- Próximas aulas (18/12, sexta): Aula A = REFAZER Módulo 1 aula 1 ("O que é requisito") com abordagem nova + Aula B = Módulo 1 aula 4 ("Regra de negócio"). A aula 5 ("História de usuário") passa para segunda, 21/12. Última pergunta = estudo de caso da semana.
- Nova tentativa em 17/12 (sócio pede gráfico de pizza na tela de horas): PARCIAL. Saiu do componente e perguntou "que tipo de informação ele precisa?" (avanço), mas voltou ao formato/gráfico e não disse PARA QUÊ (a decisão que o sócio vai tomar). Abordagem para 18/12: escada componente → informação → decisão, com diálogo pronto.
- Objeção dele em 17/12 (partir dela na Aula A de 18/12): "o dev não precisa saber o que o sócio vai fazer com a informação, só entregar a informação". Reconhecer o que está certo (a decisão é do sócio; o pedido era vago) e mostrar por que perguntar: o uso define QUAL dado entregar (mesmo pedido "horas", 3 usos → 3 consultas diferentes). Ele mesmo listou a ambiguidade certa: "horas de cliente, de prazo, de processo, de fornecedor?" → isso JÁ é levantamento; falta transformar a lacuna em PERGUNTA em vez de supor. Cenário vago deve dizer "o pedido está incompleto de propósito".
- Enunciados de requisito: ele achou a q5 de 17/12 confusa (não ficou claro o que já existia e o que era novo). SEMPRE dizer no cenário o que existe hoje, o que é pedido novo e o que se espera na resposta.
- (antes) Próximas aulas: Módulo 1, aulas 2 ("Levantamento: entrevista, observação e protótipo/mock") e 3 ("Requisito funcional × não funcional") em 17/12. Abrir com 5 min de reforço de "requisito = necessidade, não solução" (16/12 q3: escolheu o botão de Excel e listou tarefas técnicas como requisito) e usar isso na revisão.
- 16/12: aulas de 15/12 (M0.7+8) e 16/12 (M0.9 + M1.1) feitas e corrigidas NO CHAT, 6/8. MÓDULO 0 CONCLUÍDO. Dias sem resposta: 0.
- Próximas aulas: Módulo 0, aula 9 ("Revisão + estudo de caso: abrir a tela de documentos do cliente") + Módulo 1, aula 1 ("O que é requisito e por que projeto falha por requisito ruim") em 16/12. Depois: Módulo 1, aulas 2 + 3 (17/12).
- 15/12 (11h): aulas 7+8 publicadas (trilha/2026-12-15.json), aguardando resposta. Sem Issues da trilha para corrigir (14/12 já corrigida no chat). q6 = revisão de idempotência (POST × PUT, duplo clique em 'Lançar horas'). Total publicado: 4/119. Dias sem resposta acumulados antes de hoje: 0.
- 14/12: aulas 5+6 feitas e corrigidas NO CHAT (pelo celular), ≈5,5/6. FECHARAM: 401 × 403 (token vencido = 401 com o porquê certo) e GET "seguro" (disse sozinho que o Teams abre o link para montar a prévia). Abertos: ver "Pontos para reforçar" de 14/12.
- (antes) Próximas aulas (14/12, 1º dia do formato de 2 aulas): Módulo 0, aulas 5 ("Headers, corpo e JSON") e 6 ("Stateless: cookies, sessão e token"), REFEITAS no formato novo (aulas diferentes das de 10–11/12, mesmo conceito). Depois: 7+8 (15/12), 9 + Módulo 1 aula 1 (16/12). Numeração do Módulo 0 continua a da grade antiga; do Módulo 1 em diante vale a da GRADE compacta.
- 14/12: usuário aprovou o plano de 3 meses com 2 aulas/dia e pediu para tirar as aulas pendentes de 10/12 e 11/12 (sem resposta) e refazê-las no plano novo → arquivos e itens removidos; contador de dias sem resposta ZERADO. Pendências dessas aulas que valem para hoje: q4 da aula 5 era o GET 'seguro' pela 3ª vez (prévia de link do Teams) — se ainda não fechou, tratar no chat; usar 401 × 403 (token vencido = 401) e idempotência POST × PUT nas revisões.
- 11/12 (11h, sexta): aula 6 publicada ("Stateless: cookies, sessão e token", trilha/2026-12-11.json). Aula 5 (10/12) ainda não respondida (1 acumulada). q2/q3 = estudo de caso da semana (aulas 3–6): q2 confere 401×403 (token vencido = 401); q4 = revisão de idempotência (POST × PUT, duplo clique). Aula 7 pode ligar HTTPS com 'token no header viaja cifrado'.
- 10/12 (11h): aula 5 publicada ("Headers, corpo e JSON", arquivo trilha/2026-12-10.json — mesma data da aula 4, já corrigida). feedbackAnterior com o reforço da aula 4 (401×403, 201, 409, GET seguro via prévia de link do Teams/WhatsApp). q4 = GET seguro pela 3ª vez (prévia do Teams); se errar de novo, tratar no chat. Aula 6 pode abrir ligando com a q1 da aula 5 (HTTP não lembra: cada pedido leva o token).
- 10/12 (correção, manhã): aula 4 respondida e corrigida (Issue #69, ≈2,5/4). Faixas 2xx/4xx/5xx ok e 403 certo na q1, mas aplicou 403 na sessão expirada (é 401) → 401 × 403 a reforçar. q3 deu motivo válido (log/mapeamento) sem o status certo (409). GET 'seguro' errado pela 2ª vez (09/12 q3 e 10/12 q4: 'endpoint errado'/'executa quantas vezes for chamado') → a aula 5 começa com reforço de 5 min com abordagem NOVA e concreta (prévia de link do WhatsApp/Teams/Outlook abre a URL sozinha; robô do antivírus) e a revisão espaçada repete; não repetir a aula 3 inteira (o conceito central — escolher o método — está certo).
- 09/12 (correção, tarde): aula 3 respondida e corrigida (Issue #67, ≈3/4). Papel cliente × servidor FECHOU (q4: .NET = cliente da empresa de assinatura 'porque estou esperando resposta de alguém') → não repetir a aula 2. Ponto aberto da aula 3: POR QUE GET não pode mudar dados (respondeu 'clareza/convenção'; o motivo é que navegador, cache e robôs chamam GET sozinhos) → reforço de 5 min no feedbackAnterior da aula 4 + revisão espaçada sobre isso.
- Revisão espaçada sugerida para a aula 4: GET é 'seguro' (navegador/robôs chamam sozinho — por isso não pode apagar) e POST não é idempotente (ex.: duplo clique em 'Lançar horas').

## FORMATO DA AULA (obrigatório para a rotina) — 2 aulas por dia, desde 14/12/2026
- ~1h por dia: AULA A (~15 min) + AULA B (~15 min) = as 2 próximas aulas da GRADE, num único arquivo trilha/AAAA-MM-DD.json e numa única página.
- Campo "aula": as duas aulas no mesmo HTML, cada uma aberta com <h2>Aula A — título</h2> / <h2>Aula B — título</h2>. "titulo" = "Título A + Título B"; "modulo" = "Módulo N — nome · aulas X e Y de Z" (se atravessar módulos: "Módulo N · aula X de Z + Módulo M · aula 1 de W"); "minutos": 60.
- Cada aula: o que é · por que existe (o problema que resolve) · analogia do dia a dia · exemplo no contexto dele (escritório de advocacia: clientes, documentos, chat, prazos, timesheet) · erro/confusão mais comum · "em uma frase". Sem código, ou com o mínimo; foco em entender e decidir. Linguagem simples, objetiva, didática. Termos técnicos sempre com a tradução em português na 1ª vez.
- 6 PERGUNTAS (~25 min): q1 reconhecer A (escolha com opções) · q2 aplicar A num caso concreto · q3 reconhecer B (escolha) · q4 aplicar B num caso concreto · q5 "explique para um estagiário" ou decidir/justificar ligando A e B · q6 REVISÃO espaçada (tema "Revisão — ..."). Cada pergunta com UMA tarefa, campo "dica" (1–2 frases) e formato de resposta com exemplo preenchido.
- Revisão espaçada: 1 pergunta curta de uma aula de 1 a 3 semanas atrás (prioridade para os "Pontos para reforçar").
- Sextas: a q5 vira ESTUDO DE CASO juntando as aulas da semana.
- Aula "Estudo de caso + entrega" (fim de módulo): ela ocupa uma das 2 vagas do dia; a pergunta de aplicar dela vira o pedido do mini-documento (até 1 página, texto livre), corrigido como um arquiteto revisaria.
- Conceito antes da forma: explicação certa com as próprias palavras = acerto. Nunca penalizar vocabulário técnico faltando; mostrar o termo certo no feedback.
- Avançar: 2 aulas novas por dia. Se ele errar o conceito central de uma aula, o dia seguinte começa com 5 min de reforço dela (no feedback) e repete o conceito na revisão; só repete a aula inteira se errar 2 dias seguidos.
- Sem resposta: não penalizar; seguir normalmente (o dia anterior fica no portal até ser respondido). Se acumular 3 DIAS sem resposta, o dia seguinte é uma REVISÃO leve (~20 min) desses dias, sem conteúdo novo (isso empurra o fim previsto; avisar na resposta final).
- Prazo: 119 aulas até ~11/03/2027. Se o calendário escorregar mais de 2 dias, avisar na resposta final.

## Andamento por módulo
| Módulo | Status | Observação |
|---|---|---|
| 0 Base da web | concluído 16/12 | aula 1 ✓ (07/12, ≈2,6/3) · aula 2 ≈2,4/4 (08/12; papel cliente×servidor a reforçar) · aula 3 ≈3/4 (09/12; cliente×servidor fechou; falta o porquê do GET seguro) · aula 4 ≈2,5/4 (10/12; 401×403 e GET seguro a reforçar) · aulas 5 e 6 refeitas e corrigidas no chat em 14/12 (≈5,5/6; 401×403 e GET seguro FECHARAM) · aulas 7 e 8 publicadas em 15/12 (aguardando resposta) |
| 1 Requisitos | em andamento | aula 1 (16/12, no chat): q3 ✗ requisito = botão/tarefas (a reforçar), q4 ✓ 3 boas perguntas · aulas 2 e 3 (17/12, no chat): observação ✓, F × NF ✓, requisito mensurável ≈✓, pergunta sem solução ✗ (2º dia) |
| 2 Processo e ágil | — | |
| 3 Modelagem do domínio | — | |
| 4 Banco de dados | — | |
| 5 Design de software | — | |
| 6 Arquitetura | — | |
| 7 Distribuídos e resiliência | — | |
| 8 Segurança de aplicações | — | |
| 9 LGPD e privacidade | — | |
| 10 Qualidade | — | |
| 11 Entrega e operação | — | |
| 12 Performance e custo | — | |
| 13 Legado e refatoração | — | |
| 14 UX e acessibilidade | — | |
| 15 IA aplicada | — | |
| 16 Habilidades de sênior | — | |
| 17 Projeto de sistemas | — | |
| Hacking ético (+ redes) | depois (trilha própria) | Fora da grade compacta, a partir de ~março/2027 |

## Histórico de aulas
| Data | Aula | Acertos | Observações |
|---|---|---|---|
| 2026-12-07 (tarde) | M0 · 1 O caminho de um clique | ≈2,6/3 (q1 ✓ com porquê; q2 ⅔: front com regra desnecessária ✓, consulta pesada 'não mapeada' ✓, 'falta de tipagem' ✗ não é causa de lentidão; q3 ✓ servidor controla quem pede e se tem permissão) — corrigido no chat em 07/12 | Entendeu o caminho e o papel do back como 'controle'. Não citou rede/servidor como paradas próprias. Nível da aula: 2 (explica com as próprias palavras). |
| 2026-12-08 | M0 · 2 Cliente × servidor, front × back, API | ≈2,4/4 (q1 ✗ A: 'servidor porque roda numa máquina de servidor' — papel × máquina; q2 ½: front visual pela flag ✓, back 'verificar o status' sem dizer RECUSAR e sem porquê; q3 ✓ senha exposta + API controla quem acessa; q4 ≈✓ 5 paradas com servidor e requisição/resposta (rede implícita), lentidão no servidor ✓ — 'não usar LINQ' não é causa) — corrigido no chat em 08/12 | Entendeu API = porteiro e front só visual. Falta: papel cliente/servidor muda conforme quem PEDE; no back a regra é RECUSAR (não só consultar). Nível da aula: 1–2. |
| 2026-12-09 | M0 · 3 Métodos HTTP (GET, POST, PUT, PATCH, DELETE) | ≈3/4 (q1 ✓ C PATCH, sem frase; q2 ✓ GET·POST·PATCH·DELETE·POST — porquê do 5 'sequência de informações para tomada de decisão' ≈ ação com regra; q3 ½: DELETE ✓, perigo = 'clareza para quem lê' ✗ (motivo real: GET é chamado sozinho por navegador/cache/robôs); q4 ≈✓ cliente da empresa de assinatura por quem pede ✓; para o navegador respondeu o papel do navegador (cliente) em vez do .NET (servidor)) — corrigido no chat em 09/12 | Papel cliente/servidor fechou (aula 2 não precisa repetir). Sabe escolher o método; falta o PORQUÊ técnico do GET não mudar dados. Nível da aula: 2. |
| 2026-12-10 | M0 · 4 Status HTTP (2xx, 3xx, 4xx, 5xx) | ≈2,5/4 (q1 ✓ 403 'sabe quem é mas não pode'; q2 ≈⅗: 200 ✓, 200 no lançar ½ (201), 400 ✓, 403 ✗ na sessão expirada (401), 500 ✓; q3 ½: motivo log/mapeamento ✓, sem status certo (409); q4 ¼: 'endpoint errado, GET executa quantas vezes for chamado' — não disse que algo chamou SOZINHO) — corrigido no chat em 10/12 | Entende as faixas e o 403. Falta: 401 = sessão/identificação; regra de negócio = 4xx (409); GET seguro (2ª vez). Nível da aula: 1–2. |
| 2026-12-10 | M0 · 5 Headers, corpo e JSON | não respondida → removida em 14/12 | Refeita em 14/12 (formato novo). |
| 2026-12-11 | M0 · 6 Stateless: cookies, sessão e token | não respondida → removida em 14/12 | Refeita em 14/12 (formato novo). |
| 2026-12-14 (no chat) | M0 · 5 Headers, corpo e JSON + 6 Stateless | ≈5,5/6 (q1 ✓ C header Authorization, mas disse que 'o token não vai para a API' e que o servidor sabe quem é por um ID do usuário passado pela tela; q2 ✓ falta do Content-Type e Angular monta sozinho, sem 'desserializar' e sem saber investigar; q3 ✓ B — definiu sessão como 'tempo logado' (sentido do dia a dia), token ✓; q4 ✓ 401 'API não sabe quem está logado', faltou o que a tela faz; q5 ½ causa ✓ (pedidos caem em servidores diferentes, sem sincronia), solução = 1 servidor ou ativo/passivo (funciona, mas não escala) — não citou sessão compartilhada/token; q6 ✓ Teams abre o link para a prévia, sem o 'GET promete não mudar') | 401×403 e GET seguro fecharam. Nível: 2. |
| 2026-12-15 (no chat em 16/12) | M0 · 7 DNS e HTTPS + 8 Processo, memória, thread | 3/4 (q1 ✓ C cadeado = caminho + domínio, começou dizendo 'permissão'; q2 ✓ cache do IP (já viveu isso), solução 'limpar cache' — faltou TTL baixo antes + manter o antigo no ar; q3 ✗ B 'cada advogado ganha um processo' (confundiu com o front, que roda em cada PC); q4 ✓ static compartilhado faz um usar o cliente do outro — misturou cliente do escritório com usuário logado) | Falta: 1 processo da API atende todos (threads dividem a memória). Nível: 2. |
| 2026-12-16 (no chat) | M0 · 9 Revisão (um clique ponta a ponta) + M1 · 1 O que é requisito | 3/4 (q1 ✓ B ordem; q2 ✓ DNS · API · banco — chamou 403 de 'unauthorized' (é Forbidden; 401 = Unauthorized); q3 ✗ começou em B e trocou para A: 'o requisito é ter um botão' + listou tarefas técnicas (botão, exportar, busca, biblioteca); q4 ✓ quais advogados · quando · tipos de prazo — faltou 'por qual canal') | Módulo 0 concluído. Reforçar: requisito = pessoa + necessidade (para quê?), não componente. |
| 2026-12-17 (no chat) | M1 · 2 Levantamento + 3 Funcional × não funcional | ≈2,75/4 (q1 ✓ B observar; q2 ✗ perguntou 'que tipo de filtro: combo, lista, texto?' e a necessidade ficou em 'o que o filtro retorna'; q3 ✓ 4/4 F/NF; q4 ¾ 'busca por filtro em menos de 2 segundos', faltou o volume/condição; não entendeu bem o enunciado) | Classifica F × NF com segurança e põe número. Reforçar: perguntar sobre a PESSOA e a situação, não sobre o componente. Nível: aula 2 = 1, aula 3 = 2. |

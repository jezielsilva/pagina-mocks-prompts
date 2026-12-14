# Progresso da trilha — Jeziel

> Atualizado pela rotina da trilha (seg–sex, 11h). Grade: trilha/GRADE.md. Início: 07/12/2026.
> A partir de 14/12/2026: plano de 3 MESES, 2 AULAS POR DIA (~1h), grade compacta de 119 aulas (fim previsto ~11/03/2027; limite 12/03). Só seg–sex: sábado e domingo não tem aula. Hacking ético virou trilha própria depois.
> Escala por aula/conceito: 0 = não viu · 1 = reconhece · 2 = explica com as próprias palavras · 3 = aplica num caso novo.

## Posição atual
- 14/12: aulas 5+6 geradas às 10h15 em trilha/2026-12-14.json e feitas NO CHAT (pedido do Jeziel); a correção fica registrada pelo chat. Próximas: 7+8 (15/12).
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
| 0 Base da web | em andamento | aula 1 ✓ (07/12, ≈2,6/3) · aula 2 ≈2,4/4 (08/12; papel cliente×servidor a reforçar) · aula 3 ≈3/4 (09/12; cliente×servidor fechou; falta o porquê do GET seguro) · aula 4 ≈2,5/4 (10/12; 401×403 e GET seguro a reforçar) · aulas 5 e 6 (10–11/12) sem resposta → removidas e refeitas em 14/12 no formato de 2 aulas |
| 1 Requisitos | — | |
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

## Pontos para reforçar (usar no feedback e na revisão)
- 10/12 aula 4 (usar no feedbackAnterior da aula 5, resumido): (1) parabéns — q1 perfeita ('sabe quem é mas não pode' = 403) e as faixas certas na q2 (400 para dado inválido, 500 para o banco caído); (2) q2 item 4: sessão expirada = o sistema NÃO SABE MAIS quem você é → 401 (a tela manda para o login); 403 é quando sabe quem é e não pode. Regra prática: '401 = quem é você?' · '403 = sei quem é, não pode'; (3) q2 item 2: lançar horas criou algo novo → 201 (200 funciona, 201 é o preciso); (4) q3: seu motivo está certo (500 mistura regra com bug no log e no monitoramento); faltou o status: 409 (conflito com o estado atual: já está assinado) + 'Documento assinado não pode ser excluído'; (5) q4 (2ª vez): ninguém chamou 'o endpoint errado' — quem abriu o link foi uma FERRAMENTA, sozinha: o antivírus do e-mail ou a prévia do link (como o WhatsApp/Teams mostram a miniatura de um link: eles abrem a URL antes de você clicar). Como GET promete não mudar nada, essas ferramentas abrem GET à vontade — e o GET de excluir apagou o rascunho. DELETE/POST ninguém dispara sozinho.
- 09/12 aula 3 (usar no feedbackAnterior da aula 4, resumido): (1) parabéns — q2 com os 5 métodos certos, inclusive POST para 'enviar para aprovação'; e q4: '.NET é cliente porque está esperando resposta de alguém' = papel por quem PEDE, conceito da aula 2 fechado; (2) q4 2ª parte: a pergunta era o papel do .NET — para o navegador o .NET é SERVIDOR (o navegador pede, o .NET atende); você respondeu o do navegador (cliente), que também está certo; (3) q3: DELETE ✓, mas o perigo não é só clareza — GET é 'seguro' por contrato, então o navegador (pré-carregar link, reabrir aba), cache, antivírus e robôs chamam GET sozinhos: um link de excluir pode apagar documentos sem ninguém clicar; certo: DELETE /api/documentos/57 (e o back confere permissão/ASSINADO); (4) q2 item 5: o termo é 'ação com regra' (valida semana, trava edição, avisa o sócio) — por isso POST e não PATCH de um campo.
- 08/12 aula 2 (ENTREGUE no feedbackAnterior da aula 3 em 09/12; conferir na q4 da aula 3 se o papel cliente/servidor fechou): (1) parabéns — q3 perfeita: senha do banco no navegador + a API decide quem pode acessar; e o front 'só visual pela flag' na q2 está certo; (2) q1: cliente e servidor são PAPÉIS, não máquinas — cliente é quem PEDE, servidor é quem ATENDE. Para o navegador o .NET é servidor; quando o .NET pede dados ao Mongo, ele é CLIENTE do banco (resposta B). Analogia: o advogado atende o cliente (servidor), mas liga para o cartório pedindo uma certidão (aí ele é o cliente); (3) q2: o back não só 'verifica o status' — ele RECUSA editar/excluir se estiver ASSINADO (devolve erro com mensagem). Porquê: a tela pode ser burlada (F12, Postman); (4) q4: 'requisição' e 'resposta' passam pela REDE — conte a rede como parada própria; LINQ não é lento nem rápido por si: lentidão no servidor é processamento pesado ou muitas chamadas em série.
- 07/12 aula 1 (feedback entregue na aula 2; conferir na q4 da aula 2 se citou REDE e SERVIDOR): (1) parabéns — ordem tela → servidor → banco certa e 'o servidor controla quem pede e se pode' é exatamente o motivo; (2) 'consulta não mapeada' → o termo é ÍNDICE (Módulo 4); (3) tipagem (TypeScript/C#) não deixa nada lento: ela ajuda a achar erro antes de rodar — as paradas que faltaram foram a REDE (pedido/resposta grande) e o SERVIDOR; (4) bônus da q3: se a tela falasse com o banco, a senha do banco ficaria no navegador, visível para qualquer um. Revisão espaçada da aula 2: 'cite as 5 paradas do caminho de um clique'.

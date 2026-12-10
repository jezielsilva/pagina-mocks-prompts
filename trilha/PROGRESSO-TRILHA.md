# Progresso da trilha — Jeziel

> Atualizado pela rotina da trilha (seg–sex, 11h; até 07/12 era 22h). Grade: trilha/GRADE.md. Início: 07/12/2026.
> Escala por aula/conceito: 0 = não viu · 1 = reconhece · 2 = explica com as próprias palavras · 3 = aplica num caso novo.

## Posição atual
- Próxima aula: Módulo 0, aula 5 ("Headers, corpo, JSON").
- 10/12: aula 4 (Status HTTP) JÁ PUBLICADA a pedido do Jeziel às 08:50 (não gerar outra hoje); aguardando resposta. feedbackAnterior com o reforço da aula 3 (GET seguro) e a q4 é a revisão espaçada disso (link de e-mail com GET apagando rascunhos). Ao corrigir: se a q4 errar o porquê do GET de novo, a aula 5 começa com reforço.
- 09/12 (correção, tarde): aula 3 respondida e corrigida (Issue #67, ≈3/4). Papel cliente × servidor FECHOU (q4: .NET = cliente da empresa de assinatura 'porque estou esperando resposta de alguém') → não repetir a aula 2. Ponto aberto da aula 3: POR QUE GET não pode mudar dados (respondeu 'clareza/convenção'; o motivo é que navegador, cache e robôs chamam GET sozinhos) → reforço de 5 min no feedbackAnterior da aula 4 + revisão espaçada sobre isso.
- Revisão espaçada sugerida para a aula 4: GET é 'seguro' (navegador/robôs chamam sozinho — por isso não pode apagar) e POST não é idempotente (ex.: duplo clique em 'Lançar horas').

## FORMATO DA AULA (obrigatório para a rotina)
- ~30 min: AULA (~15 min) + 3 PERGUNTAS em degrau (~12 min) + 1 REVISÃO espaçada (~3 min).
- 1 conceito por noite (a aula da vez na GRADE). Sem código, ou com o mínimo; foco em entender e decidir.
- Aula: o que é · por que existe (o problema que resolve) · analogia do dia a dia · exemplo no contexto dele (escritório de advocacia: clientes, documentos, chat, prazos, timesheet) · erro/confusão mais comum · "em uma frase". Linguagem simples, objetiva, didática (mesmo estilo do treino de código). Termos técnicos sempre com a tradução em português na 1ª vez.
- Perguntas: q1 reconhecer (escolha com opções), q2 aplicar num caso concreto do dia a dia dele, q3 "explique para um estagiário" (3 linhas com as próprias palavras) ou decidir/justificar uma escolha. Cada pergunta com UMA tarefa, campo "dica" (1–2 frases) e formato de resposta com exemplo preenchido.
- Revisão espaçada: 1 pergunta curta de uma aula de 1 a 3 semanas atrás (só depois da 5ª aula; antes disso, da aula anterior).
- Sextas: a q2/q3 vira ESTUDO DE CASO juntando as aulas da semana.
- Fim de módulo (aula "Estudo de caso + entrega"): pedir um mini-documento (até 1 página, texto livre) e corrigir como um arquiteto revisaria.
- Conceito antes da forma: explicação certa com as próprias palavras = acerto. Nunca penalizar vocabulário técnico faltando; mostrar o termo certo no feedback.
- Avançar: 1 aula nova por noite. Se ele errar o conceito central da aula anterior, a próxima noite começa com 5 min de reforço dela (no feedback) e repete o conceito na revisão; só repete a aula inteira se errar 2 noites seguidas.
- Sem resposta: não penalizar; seguir para a próxima aula normalmente (a anterior fica no portal até ser respondida); se acumular 3 aulas sem resposta, a noite seguinte é uma REVISÃO leve (~15 min) das 3, sem conteúdo novo.

## Andamento por módulo
| Módulo | Status | Observação |
|---|---|---|
| 0 Base da web | em andamento | aula 1 ✓ (07/12, ≈2,6/3) · aula 2 ≈2,4/4 (08/12; papel cliente×servidor a reforçar) · aula 3 ≈3/4 (09/12; cliente×servidor fechou; falta o porquê do GET seguro) · aula 4 publicada (10/12) |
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
| 18 Hacking ético (+ redes) | — | |

## Histórico de aulas
| Data | Aula | Acertos | Observações |
|---|---|---|---|
| 2026-12-07 (tarde) | M0 · 1 O caminho de um clique | ≈2,6/3 (q1 ✓ com porquê; q2 ⅔: front com regra desnecessária ✓, consulta pesada 'não mapeada' ✓, 'falta de tipagem' ✗ não é causa de lentidão; q3 ✓ servidor controla quem pede e se tem permissão) — corrigido no chat em 07/12 | Entendeu o caminho e o papel do back como 'controle'. Não citou rede/servidor como paradas próprias. Nível da aula: 2 (explica com as próprias palavras). |
| 2026-12-08 | M0 · 2 Cliente × servidor, front × back, API | ≈2,4/4 (q1 ✗ A: 'servidor porque roda numa máquina de servidor' — papel × máquina; q2 ½: front visual pela flag ✓, back 'verificar o status' sem dizer RECUSAR e sem porquê; q3 ✓ senha exposta + API controla quem acessa; q4 ≈✓ 5 paradas com servidor e requisição/resposta (rede implícita), lentidão no servidor ✓ — 'não usar LINQ' não é causa) — corrigido no chat em 08/12 | Entendeu API = porteiro e front só visual. Falta: papel cliente/servidor muda conforme quem PEDE; no back a regra é RECUSAR (não só consultar). Nível da aula: 1–2. |
| 2026-12-09 | M0 · 3 Métodos HTTP (GET, POST, PUT, PATCH, DELETE) | ≈3/4 (q1 ✓ C PATCH, sem frase; q2 ✓ GET·POST·PATCH·DELETE·POST — porquê do 5 'sequência de informações para tomada de decisão' ≈ ação com regra; q3 ½: DELETE ✓, perigo = 'clareza para quem lê' ✗ (motivo real: GET é chamado sozinho por navegador/cache/robôs); q4 ≈✓ cliente da empresa de assinatura por quem pede ✓; para o navegador respondeu o papel do navegador (cliente) em vez do .NET (servidor)) — corrigido no chat em 09/12 | Papel cliente/servidor fechou (aula 2 não precisa repetir). Sabe escolher o método; falta o PORQUÊ técnico do GET não mudar dados. Nível da aula: 2. |

## Pontos para reforçar (usar no feedback e na revisão)
- 09/12 aula 3 (usar no feedbackAnterior da aula 4, resumido): (1) parabéns — q2 com os 5 métodos certos, inclusive POST para 'enviar para aprovação'; e q4: '.NET é cliente porque está esperando resposta de alguém' = papel por quem PEDE, conceito da aula 2 fechado; (2) q4 2ª parte: a pergunta era o papel do .NET — para o navegador o .NET é SERVIDOR (o navegador pede, o .NET atende); você respondeu o do navegador (cliente), que também está certo; (3) q3: DELETE ✓, mas o perigo não é só clareza — GET é 'seguro' por contrato, então o navegador (pré-carregar link, reabrir aba), cache, antivírus e robôs chamam GET sozinhos: um link de excluir pode apagar documentos sem ninguém clicar; certo: DELETE /api/documentos/57 (e o back confere permissão/ASSINADO); (4) q2 item 5: o termo é 'ação com regra' (valida semana, trava edição, avisa o sócio) — por isso POST e não PATCH de um campo.
- 08/12 aula 2 (ENTREGUE no feedbackAnterior da aula 3 em 09/12; conferir na q4 da aula 3 se o papel cliente/servidor fechou): (1) parabéns — q3 perfeita: senha do banco no navegador + a API decide quem pode acessar; e o front 'só visual pela flag' na q2 está certo; (2) q1: cliente e servidor são PAPÉIS, não máquinas — cliente é quem PEDE, servidor é quem ATENDE. Para o navegador o .NET é servidor; quando o .NET pede dados ao Mongo, ele é CLIENTE do banco (resposta B). Analogia: o advogado atende o cliente (servidor), mas liga para o cartório pedindo uma certidão (aí ele é o cliente); (3) q2: o back não só 'verifica o status' — ele RECUSA editar/excluir se estiver ASSINADO (devolve erro com mensagem). Porquê: a tela pode ser burlada (F12, Postman); (4) q4: 'requisição' e 'resposta' passam pela REDE — conte a rede como parada própria; LINQ não é lento nem rápido por si: lentidão no servidor é processamento pesado ou muitas chamadas em série.
- 07/12 aula 1 (feedback entregue na aula 2; conferir na q4 da aula 2 se citou REDE e SERVIDOR): (1) parabéns — ordem tela → servidor → banco certa e 'o servidor controla quem pede e se pode' é exatamente o motivo; (2) 'consulta não mapeada' → o termo é ÍNDICE (Módulo 4); (3) tipagem (TypeScript/C#) não deixa nada lento: ela ajuda a achar erro antes de rodar — as paradas que faltaram foram a REDE (pedido/resposta grande) e o SERVIDOR; (4) bônus da q3: se a tela falasse com o banco, a senha do banco ficaria no navegador, visível para qualquer um. Revisão espaçada da aula 2: 'cite as 5 paradas do caminho de um clique'.

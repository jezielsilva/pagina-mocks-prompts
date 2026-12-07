# Progresso da trilha — Jeziel

> Atualizado pela rotina da trilha (seg–sex, 11h; até 07/12 era 22h). Grade: trilha/GRADE.md. Início: 07/12/2026.
> Escala por aula/conceito: 0 = não viu · 1 = reconhece · 2 = explica com as próprias palavras · 3 = aplica num caso novo.

## Posição atual
- Próxima aula: Módulo 0, aula 2 ("Cliente × servidor; front × back; o que é uma API").
- 07/12 (tarde): a aula 1 foi feita fora do horário, a pedido dele (~15 min, sem revisão), com id `2026-12-07-tarde` (arquivo trilha/2026-12-07-tarde.json; Issue "Trilha 2026-12-07-tarde — respostas"). A rotina de 08/12 às 11h corrige essa Issue se já tiver chegado e gera a aula 2 normalmente em trilha/2026-12-08.json (a das 22h de 07/12 foi cancelada a pedido dele); a revisão espaçada da aula 2 é sobre a aula 1.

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
| 0 Base da web | em andamento | aula 1 ✓ (07/12, ≈2,6/3) |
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

## Pontos para reforçar (usar no feedback e na revisão)
- 07/12 aula 1 (JÁ corrigida no chat; na aula 2 colocar no feedbackAnterior um resumo de 3 linhas): (1) parabéns — ordem tela → servidor → banco certa e 'o servidor controla quem pede e se pode' é exatamente o motivo; (2) 'consulta não mapeada' → o termo é ÍNDICE (Módulo 4); (3) tipagem (TypeScript/C#) não deixa nada lento: ela ajuda a achar erro antes de rodar — as paradas que faltaram foram a REDE (pedido/resposta grande) e o SERVIDOR; (4) bônus da q3: se a tela falasse com o banco, a senha do banco ficaria no navegador, visível para qualquer um. Revisão espaçada da aula 2: 'cite as 5 paradas do caminho de um clique'.

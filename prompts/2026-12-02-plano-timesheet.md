# Plano — Timesheet (controle de tempo) · elaw adv

- Mock: **https://jezielsilva.github.io/pagina-mocks-prompts/artefatos/timesheet-mock.html**
- Status: **planejamento** (decisões abaixo antes de virar prompt de implementação).

## 0. Revisão — drawer contextual (decisão atual; prevalece sobre as seções 2 e 3)
- **Drawer "Meu dia" (grande, ~880 px)**, aberto pelo ⏱ do header, pela pílula do cronômetro ou por qualquer botão "Contar tempo". É o uso diário.
  - **Contextual:** se a tela atual é um processo, cliente, tarefa, prazo, audiência, publicação ou atendimento, o drawer abre com um cartão "Você está em…" e as ações **Contar aqui / Lançar aqui**, já com o vínculo e o cliente/processo derivados. O ⏱ do header ganha um ponto roxo quando há contexto.
  - Conteúdo: cronômetro em andamento (pausar/parar), números do dia (hoje, faturável, % da meta, a revisar), lançamentos de hoje (com "Revisar" para os automáticos) e **sugestões** (atendimento da agenda, publicação aberta) com "Lançar" em 1 clique.
  - Rodapé: "Ver tudo no Timesheet" → a **página** fica só para gestão: semana/mês, filtros, revisão, relatórios, exportação.
- **Drawer de lançamento abre SOBRE o "Meu dia"** (voltar/fechar retorna ao primeiro).
  - **Vincular a** em **combo** (Processo, Cliente, Tarefa, Prazo, Audiência, Publicação, Atendimento, Interno) + campo **autocomplete** do tipo escolhido (busca por número, nome, CPF/CNPJ, parte, data; teclado ↑↓ Enter). Ao escolher, mostra os vínculos derivados (ex.: prazo → processo + cliente) preenchidos automaticamente.
  - **Atividade** em autocomplete: primeiro as **sugeridas para o vínculo**, depois "Outras"; digitar algo inexistente oferece **+ Cadastrar**. A atividade define o faturável e o valor/hora padrão.
  - **Responsável** em autocomplete (padrão: usuário logado).
- **3 formas de registrar — distintas e explicadas no próprio cartão:**
  | Forma | Pergunta que responde | Quando usar | Campos |
  |---|---|---|---|
  | **Cronômetro** | "Vou começar agora" | trabalho que começa neste momento (petição, estudo, ligação) | nenhum; conta até parar, revisão ao parar |
  | **Início e fim** | "Já fiz e sei o horário" | reunião/audiência com horário (14:00–15:30) | data, início, fim; calcula a duração e **avisa sobreposição** com outros lançamentos |
  | **Só a duração** | "Já fiz, sei quanto tempo" | trabalho picado ao longo do dia, sem horário | data, duração (atalhos 0:15/0:30/1:00/2:00) |
- **Cadastro de atividades** (configuração do escritório): nome, grupo, faturável padrão, valor/hora padrão, vínculos em que é sugerida, ativa/inativa. Lista inicial de exemplo:
  - *Peças e documentos:* petição inicial, contestação, recurso, réplica/manifestação, contrato, parecer, notificação extrajudicial, revisão de peça/contrato.
  - *Estudo e pesquisa:* estudo do caso, pesquisa de jurisprudência, análise de documentos, leitura de autos/laudo.
  - *Reuniões e atendimento:* reunião com cliente, consulta inicial, ligação/mensagem, negociação de acordo.
  - *Audiências e diligências:* preparação, participação em audiência, sustentação oral, diligência/deslocamento, despacho com juiz.
  - *Acompanhamento:* acompanhamento processual, análise de publicação/intimação, protocolo/peticionamento.
  - *Financeiro e cálculos:* cálculos judiciais, relatório ao cliente.
  - *Interno (não faturável):* administrativo, capacitação, prospecção, reunião interna.
- **Totais nas telas:** detalhe do processo e do cliente mostram "Tempo neste processo/cliente" com os últimos lançamentos e "Ver no Timesheet" (página já filtrada).

### 0.x Grid de lançamentos — ações
- Linha: **▶ Continuar** (novo cronômetro com mesma atividade/vínculo) e **✎ Editar**; menu **⋮**: Editar, Duplicar para hoje, Revisar e confirmar (só automáticos), Marcar faturável/não faturável, Dividir em dois, Mover vínculo, Ir para processo/cliente, Ver histórico (auditoria), Excluir (com desfazer).
- **Faturado** (enviado ao Financeiro) trava: só Duplicar, Ir para e Histórico.
- **Em andamento**: o cronômetro ativo aparece no topo da grid com ⏹ Parar.
- Lote (checkbox): Confirmar, Faturável, Não faturável, Mover vínculo, Enviar ao Financeiro (só faturáveis já revisados), Exportar CSV, Excluir.
- Filtros: período, responsável, tipo de vínculo, status, busca; agrupado por dia com subtotal e faturável do dia.
- **Meta semanal: definida pelo próprio usuário** (decidido). Exibida no "Meu dia" e na página.
- Contar tempo a partir de uma tela abre **só** o drawer de contagem.
- Relatório (gestor vê tudo): KPIs, horas por dia, por cliente, por atividade, produtividade da equipe, por processo, extrato para o cliente.

### 0.y Valor/hora em 3 níveis (decidido)
Ordem de cálculo: **1. contrato do cliente → 2. profissional → 3. atividade** (primeiro preenchido vale). Ajuste manual por lançamento grava o valor no próprio lançamento. Tela "Valores por hora" para configurar. Relatório calculado a partir dos lançamentos reais (período, responsável, cliente, faturável), com exportação CSV e PDF.

## 1. O que é
Uma página própria **Timesheet** no menu, mais um **cronômetro global** que pode ser iniciado de várias telas do sistema e fica visível no topo enquanto conta.

## 2. Página Timesheet
- **Indicadores:** horas de hoje, da semana (com meta), faturável no mês (horas × valor/hora) e lançamentos **pendentes de revisão** (contagens automáticas).
- **Lista por dia:** origem (cronômetro ou manual), tipo de atividade, vínculo (chip colorido), responsável, duração e se é faturável.
- **Filtros:** período, responsável, tipo de vínculo, faturável.
- **Ações:** "Lançamento manual" e "Iniciar cronômetro".
- **Relatório (fase 2):** horas por cliente, processo, responsável e tipo; exportação; envio ao Financeiro.

## 3. Lançamento (drawer à direita)
- **Vincular a:** Processo · Cliente · Tarefa · Prazo · Atendimento · Audiência · Publicação · **Interno** (administrativo, capacitação, prospecção — não cobrável).
- **Item vinculado:** busca com autocomplete do tipo escolhido.
- **Tipo de atividade:** Elaboração de Petição, de Contrato, de Parecer, Estudo de Caso, Pesquisa de Jurisprudência, Análise de Documentos, Revisão de Peça, Reunião Interna/Externa, Atendimento ao Cliente, Ligação/Mensagem, Audiência, Diligência/Deslocamento, Protocolo, Acompanhamento Processual, Cálculos, Administrativo. (Lista editável pelo escritório.)
- **Responsável** (padrão: usuário logado).
- **Tempo em 3 modos:** informar horas · início e fim · cronômetro.
- **Descrição** (vai para o relatório do cliente), **Faturável** (sim/não) e **valor/hora** (padrão do escritório ou do responsável, editável).

## 4. Cronômetro global
- **Onde aparece:** pílula no **header de todas as telas** (tempo, atividade e vínculo, pausar, parar) + mini-tempo no item "Timesheet" do menu lateral.
- **Um por usuário:** tentar iniciar outro mostra aviso (ou oferece trocar, registrando o atual).
- **Parar = revisar:** modal com a duração (ajustável), tipo, descrição e faturável → Registrar / Continuar contando / Descartar. **Nada é salvo sem confirmação.**
- **Ociosidade:** sem atividade por 15 min → pergunta se mantém ou desconta o período ocioso.
- **Persistência:** o cronômetro vive no **back-end** (início, pausas, contexto). Recarregar a página, trocar de aba ou de computador não perde a contagem. O front só exibe.

## 5. Onde oferecer "⏱ Contar tempo" (ações demoradas)
| Tela | Gatilho | Vínculo/tipo preenchidos |
|---|---|---|
| Gerador de peças (editor) | **Sugestão** ao abrir; para ao salvar/baixar | Processo · Elaboração de Petição |
| Detalhe do processo | Botão + total de horas do processo | Processo · Acompanhamento Processual |
| Prazo / Expediente do dia | Botão; sugere parar ao marcar como cumprido | Prazo · Elaboração de Petição |
| Tarefas | **Sugestão** ao mover para "Em andamento"; parar ao concluir | Tarefa · conforme a tarefa |
| Publicações / Intimações | Botão ao tratar | Publicação · Acompanhamento Processual |
| Agenda / Audiências | **Lembrete** na hora do evento | Audiência · Audiência |
| Cliente / Atendimento | "Registrar atendimento" com cronômetro | Atendimento · Atendimento ao Cliente |
| Meus documentos | Botão ao abrir documento longo | Processo · Análise de Documentos |
| Financeiro | Consome as horas faturáveis | — |

Regras: sugestões automáticas são **opt-in** (o usuário pode desligar em Configurações) e contagens automáticas entram como **"Revisar"** até a confirmação.

## 6. Como escrever (arquitetura)
- **Back-end (toda a regra):** cadastro de lançamentos; **um cronômetro ativo por usuário**; cálculo de duração e valor; tipos de atividade por escritório; permissões (quem vê e edita o tempo de quem); relatório.
- **Front (burro):**
  - **um serviço global de cronômetro** (singleton) que consulta o cronômetro ativo ao carregar e atualiza só o display a cada segundo;
  - **um componente de pílula** no header do layout;
  - **um botão reutilizável "Contar tempo"** que recebe o contexto (tipo de vínculo, id, rótulo, tipo de atividade sugerido) — cada tela só coloca o botão passando o contexto.
- **Sincronizar abas:** evento entre abas (BroadcastChannel/storage) ou polling leve para a pílula refletir pausa/parada feita em outra aba.
- **Banco (responsabilidade do usuário):** coleção de lançamentos (vínculo tipo+id+rótulo, tipo de atividade, responsável, início/fim/duração, faturável, valor/hora, origem manual/cronômetro/automática, status revisar/confirmado), coleção do cronômetro ativo por usuário e tipos de atividade por escritório.

## 7. Fases
1. Página + lançamento manual + cronômetro global (header) + botão "Contar tempo" no **processo, prazo e cliente**.
2. Sugestões automáticas (Gerador de peças, Tarefas, Agenda) + ociosidade + revisão.
3. Relatórios, exportação e integração com Financeiro (cobrança por hora).

## 8. Decisões em aberto
1. Valor/hora: por escritório, por responsável ou por cliente/contrato?
2. Usuário pode lançar/ver tempo de outros (gestor)? Quem aprova?
3. Meta semanal: existe? Por usuário?
4. Quais telas entram na fase 1 além de processo, prazo e cliente?
5. Arredondamento (ex.: frações de 6 ou 15 min, comum em cobrança por hora)?
6. Lançamentos podem ser editados depois de faturados?

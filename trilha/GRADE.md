# Trilha de Engenharia de Software — grade COMPACTA (3 meses, 2 aulas por dia)

Aprovada em 14/12/2026 (substitui a grade de 180 aulas de 07/12). Objetivo: saber construir uma aplicação de ponta a ponta — pensada, arquitetada e embasada — não só codificar.
Rotina: só seg–sex (sábado e domingo não tem aula) às 11h, **2 aulas por dia (~1h)**. 119 aulas de 14/12/2026 a ~11/03/2027 (sem 25/12, 01/01 e Carnaval 08–09/02); 12/03 é o limite (pouca folga: cada dia de revisão empurra o fim).
Ordem: do módulo 0 ao 17, sem pular. Na lista, cada número é 1 aula (1 conceito; algumas juntam 2 tópicos vizinhos). As 2 aulas do dia são as 2 próximas da fila, mesmo que atravessem o fim de um módulo.
Exemplos sempre do dia a dia (escritório de advocacia: clientes, documentos, chat, prazos, timesheet).
Hacking ético (antigo Módulo 18) virou trilha própria, a partir de ~março/2027.

Já feitas (07–11/12, 1 aula por dia): Módulo 0, aulas 1 a 4 (caminho de um clique; cliente × servidor e API; métodos HTTP; status HTTP). As aulas 5 e 6 de 10–11/12 ficaram sem resposta e foram refeitas no formato novo (abaixo).


## Módulo 0 — Base da web (restante) (5 aulas · previsão 14/12 a 16/12)
5. Headers, corpo e JSON (refeita no formato novo)
6. Stateless: cookies, sessão e token (refeita no formato novo)
7. DNS, domínio e HTTPS (só o essencial, sem redes)
8. Onde o código roda: processo, memória, thread (o básico)
9. Revisão + estudo de caso: "abrir a tela de documentos do cliente"

## Módulo 1 — Engenharia de Requisitos (9 aulas · previsão 16/12 a 22/12)
1. O que é requisito e por que projeto falha por requisito ruim
2. Levantamento: entrevista, observação e protótipo/mock como ferramenta de requisito
3. Requisito funcional × não funcional
4. Regra de negócio (e onde ela mora: no back)
5. História de usuário (formato e INVEST)
6. Critérios de aceite (Dado / Quando / Então) + casos de uso e fluxos de exceção
7. Priorização (MoSCoW, valor × esforço) e MVP: o que fica fora
8. Rastreabilidade e mudança de requisito
9. Estudo de caso + entrega: documento de requisitos de 1 página

## Módulo 2 — Processo e metodologias ágeis (6 aulas · previsão 23/12 a 28/12)
1. Cascata × ágil + Scrum (papéis, eventos, artefatos)
2. Kanban: fluxo, WIP, gargalo
3. Backlog, refinamento, DoR e DoD (preparado e pronto)
4. Estimativa (pontos, t-shirt) e por que estimar é difícil
5. Métricas do time (lead time, cycle time, throughput) + git flow × trunk-based
6. Estudo de caso: planejar uma sprint de uma funcionalidade real

## Módulo 3 — Modelagem do domínio (8 aulas · previsão 29/12 a 04/01)
1. Por que modelar antes de codar; linguagem ubíqua
2. Entidade × objeto de valor (value object)
3. Agregado e raiz do agregado
4. Regras e invariantes ("um documento assinado não pode ser editado")
5. Máquina de estados (pendente → assinado → arquivado)
6. Contextos delimitados (bounded contexts) + eventos de domínio
7. Diagramas úteis: caso de uso, sequência, estado, classes (o mínimo)
8. Estudo de caso + entrega: modelo de domínio do módulo de documentos

## Módulo 4 — Banco de dados (9 aulas · previsão 05/01 a 11/01)
1. Para que serve um banco; relacional × documental × chave-valor; SQL × NoSQL com argumentos
2. Modelagem relacional e normalização (e quando desnormalizar)
3. Modelagem no Mongo: embutir × referenciar
4. Índices: o que são, como funcionam, custo
5. Consultas eficientes e o problema N+1
6. Transações e ACID
7. Concorrência: lock, conflito, versão otimista
8. Replicação, backup e cache (o que, onde e quando invalidar)
9. Estudo de caso + entrega: modelo de dados do timesheet

## Módulo 5 — Design de software (9 aulas · previsão 11/01 a 15/01)
1. Acoplamento e coesão
2. SOLID 1: S (responsabilidade única) e O (aberto/fechado)
3. SOLID 2: L (Liskov) e I (segregação de interfaces)
4. SOLID 3: D — inversão de dependência e injeção de dependência
5. Composição × herança + padrões de criação (Factory, Builder)
6. Padrões estruturais: Adapter, Decorator, Facade
7. Padrões de comportamento: Strategy, Observer, Mediator
8. Repository/Unit of Work + clean code de design (nomes, tamanho, abstração certa)
9. Estudo de caso: ler um código "cheio de padrão" e explicar

## Módulo 6 — Arquitetura de software (10 aulas · previsão 18/01 a 22/01)
1. O que é arquitetura e o que é atributo de qualidade
2. Monolito, monolito modular, microserviços (prós × contras)
3. Camadas, Clean Architecture e Hexagonal (portas e adaptadores)
4. CQRS
5. Mensageria: filas, pub/sub, eventos
6. Desenho de APIs REST: recursos, contratos, versionamento, paginação
7. Alternativas (gRPC, GraphQL, WebSocket/SignalR) + integração com terceiros (webhooks, camada anticorrupção)
8. Desenhar e registrar: modelo C4 e ADR
9. Trade-offs: como argumentar uma escolha
10. Estudo de caso + entrega: arquitetura do chat em C4 + 2 ADRs

## Módulo 7 — Sistemas distribuídos e resiliência (6 aulas · previsão 25/01 a 27/01)
1. Por que distribuir dá trabalho (falácias) + consistência eventual e CAP (sem matemática)
2. Idempotência (requisição repetida não duplica)
3. Retry, backoff, timeout e circuit breaker
4. Saga e transação distribuída
5. Outbox pattern
6. Estudo de caso: "o e-mail de notificação saiu 2 vezes"

## Módulo 8 — Segurança de aplicações (11 aulas · previsão 28/01 a 04/02)
1. Confidencialidade, integridade, disponibilidade + autenticação × autorização
2. Senhas: hash, salt, por que nunca criptografia reversível
3. Sessão × JWT: riscos de cada
4. OAuth2 e OpenID Connect (login com Google/Microsoft)
5. Controle de acesso: RBAC, por recurso, IDOR
6. OWASP — injeção
7. OWASP — XSS e CSRF
8. Configuração, componentes vulneráveis e segredos (connection string, chaves, cofres)
9. Upload seguro de arquivos + logs de auditoria
10. Modelagem de ameaças (STRIDE)
11. Estudo de caso: "ache as falhas" numa tela de documentos

## Módulo 9 — LGPD e privacidade (5 aulas · previsão 04/02 a 10/02)
1. LGPD em linguagem simples + bases legais
2. Direitos do titular e o impacto no sistema
3. Privacy by design, retenção, anonimização e pseudonimização
4. Incidente de dados + sigilo profissional (advocacia) × LGPD
5. Estudo de caso: o que guardar e por quanto tempo nos documentos de clientes

## Módulo 10 — Qualidade (5 aulas · previsão 11/02 a 15/02)
1. O que é qualidade + pirâmide de testes (o que vale testar)
2. Unidade × integração × ponta a ponta (conceito)
3. Code review e análise estática/lint
4. Dívida técnica: como medir e negociar
5. Estudo de caso: revisar um PR gerado por IA

## Módulo 11 — Entrega e operação (8 aulas · previsão 15/02 a 19/02)
1. Ambientes, build, artefato e versionamento (SemVer)
2. CI/CD
3. Containers/Docker + Kubernetes em 1 aula
4. Nuvem (IaaS, PaaS, SaaS, serverless) + custo de nuvem (FinOps básico)
5. Configuração por ambiente e feature flags
6. Deploy sem queda: blue-green, canary, rollback
7. Observabilidade (logs, métricas, tracing) + alertas e post-mortem
8. Estudo de caso: pipeline de entrega do sistema do escritório

## Módulo 12 — Performance (5 aulas · previsão 19/02 a 23/02)
1. Latência × throughput, percentis (p95) e achar o gargalo antes de otimizar
2. Cache em camadas (navegador, CDN, servidor, banco)
3. Processamento assíncrono/filas + escalar vertical × horizontal
4. Performance no front (carregamento, bundle, lazy loading)
5. Estudo de caso: "a listagem de processos ficou lenta"

## Módulo 13 — Legado e refatoração (4 aulas · previsão 24/02 a 25/02)
1. Código legado e ler código que não é seu (e de IA)
2. Refatoração segura (passos pequenos) + code smells
3. Strangler fig + migração de dados sem parar o sistema
4. Estudo de caso: plano para refatorar um serviço grande

## Módulo 14 — UX e acessibilidade para dev (3 aulas · previsão 26/02 a 01/03)
1. Heurísticas de Nielsen + estados de tela (vazio, carregando, erro, sucesso)
2. Formulários, mensagens de erro boas e acessibilidade (WCAG) essencial
3. Design system + estudo de caso: revisar uma tela real

## Módulo 15 — IA aplicada a sistemas (6 aulas · previsão 01/03 a 04/03)
1. Como um LLM funciona (sem matemática) + tokens, contexto e custo
2. Prompt como parte do sistema (versão, teste, guarda)
3. RAG, embeddings e busca vetorial
4. Agentes e ferramentas (function calling)
5. Riscos (alucinação, prompt injection, vazamento) + arquitetura de uma funcionalidade com IA
6. Estudo de caso: assistente que resume documentos do cliente

## Módulo 16 — Habilidades de sênior (5 aulas · previsão 04/03 a 08/03)
1. O que muda de pleno para sênior + comunicar decisão técnica com prós e contras
2. Documentação técnica (RFC, ADR, README)
3. Code review que ensina + mentorar e delegar
4. Negociar prazo e escopo + estimar com incerteza
5. Estudo de caso: defender uma arquitetura numa reunião

## Módulo 17 — Projeto de sistemas (capstone) (5 aulas · previsão 09/03 a 11/03)
1. Roteiro de system design: requisitos → números → desenho → riscos
2. Caso: chat em tempo real
3. Caso: upload e gestão de documentos + notificações (e-mail, push, WhatsApp)
4. Caso: timesheet/faturamento + busca de processos
5. Entrega final: design doc completo de um sistema

## Depois: trilha de Hacking ético (a partir de ~março/2027)
Ética, lei e escopo · redes para pentest (IP, portas, DNS, HTTP por dentro, proxy) · Linux para segurança · metodologia de pentest · reconhecimento e enumeração · Burp/ZAP · OWASP em laboratório · relatório de pentest · TryHackMe/HackTheBox e certificações.

# Trilha de Engenharia de Software — grade (aprovada em 07/12/2026)

Objetivo: saber construir uma aplicação de ponta a ponta — pensada, arquitetada e embasada — não só codificar.
Rotina: seg–sex às 22h (aula de ~30 min no portal). Ordem: do módulo 0 ao 18, sem pular.
Cada aula = 1 conceito. Exemplos sempre do dia a dia (escritório de advocacia: clientes, documentos, chat, prazos, timesheet).

## Módulo 0 — Base da web
1. O caminho de um clique: navegador → servidor → banco → volta
2. Cliente × servidor; front × back; o que é uma API
3. HTTP: métodos (GET, POST, PUT, PATCH, DELETE) e o que cada um significa
4. Status HTTP (2xx, 3xx, 4xx, 5xx) e quando usar cada um
5. Headers, corpo, JSON
6. Stateless: cookies, sessão e token
7. DNS, domínio e HTTPS (só o essencial, sem redes)
8. Onde o código roda: processo, memória, thread (o básico)
9. Revisão + estudo de caso: "abrir a tela de documentos do cliente"

## Módulo 1 — Engenharia de Requisitos
1. O que é requisito e por que projeto falha por requisito ruim
2. Técnicas de levantamento: entrevista, observação, protótipo
3. Requisito funcional × não funcional
4. Regra de negócio (e onde ela mora: no back)
5. História de usuário (formato e INVEST)
6. Critérios de aceite (Dado / Quando / Então)
7. Casos de uso e fluxos alternativos/exceção
8. Priorização: MoSCoW e valor × esforço
9. Escopo e MVP: o que fica fora
10. Rastreabilidade e mudança de requisito
11. Protótipo/mock como ferramenta de requisito
12. Estudo de caso + entrega: documento de requisitos de 1 página

## Módulo 2 — Processo e metodologias ágeis
1. Cascata × ágil: o porquê do ágil
2. Scrum: papéis, eventos, artefatos
3. Kanban: fluxo, WIP, gargalo
4. Backlog e refinamento
5. Estimativa (pontos, t-shirt) e por que estimar é difícil
6. Definição de pronto (DoD) e de preparado (DoR)
7. Métricas do time: lead time, cycle time, throughput
8. Git flow / trunk-based e o processo de entrega
9. Estudo de caso: planejar uma sprint de uma funcionalidade real

## Módulo 3 — Modelagem do domínio
1. Por que modelar antes de codar; linguagem do negócio (linguagem ubíqua)
2. Entidade × objeto de valor (value object)
3. Agregado e raiz do agregado
4. Regras e invariantes ("um documento assinado não pode ser editado")
5. Máquina de estados (pendente → assinado → arquivado)
6. Contextos delimitados (bounded contexts)
7. Eventos de domínio
8. Diagramas úteis: caso de uso, sequência, estado, classes (o mínimo)
9. Estudo de caso + entrega: modelo de domínio do módulo de documentos

## Módulo 4 — Banco de dados
1. Para que serve um banco; relacional × documental × chave-valor
2. Modelagem relacional: tabelas, chaves, relacionamentos
3. Normalização (1FN, 2FN, 3FN) e quando desnormalizar
4. Modelagem no Mongo: embutir × referenciar
5. Índices: o que são, como funcionam, custo
6. Consultas eficientes e o problema N+1
7. Transações e ACID
8. Concorrência: lock, conflito, versão otimista
9. Consistência, replicação e backup
10. Cache (o que, onde e quando invalidar)
11. Escolhendo SQL × NoSQL com argumentos
12. Estudo de caso + entrega: modelo de dados do timesheet

## Módulo 5 — Design de software
1. Acoplamento e coesão
2. S — responsabilidade única
3. O — aberto/fechado
4. L — substituição de Liskov
5. I — segregação de interfaces
6. D — inversão de dependência e injeção de dependência
7. Composição × herança
8. Padrões de criação: Factory, Builder
9. Padrões estruturais: Adapter, Decorator, Facade
10. Padrões de comportamento: Strategy, Observer, Mediator
11. Repository e Unit of Work
12. Clean code de design: nomes, tamanho, abstração certa
13. Estudo de caso: ler um código "cheio de padrão" e explicar

## Módulo 6 — Arquitetura de software
1. O que é arquitetura e o que é atributo de qualidade
2. Monolito, monolito modular, microserviços (prós × contras)
3. Arquitetura em camadas
4. Clean Architecture e Hexagonal (portas e adaptadores)
5. CQRS
6. Mensageria: filas, pub/sub, eventos
7. Desenho de APIs REST: recursos, contratos, versionamento, paginação
8. Alternativas: gRPC, GraphQL, WebSocket/SignalR (quando cada um)
9. Integração com terceiros: webhooks, anti-corruption layer
10. Desenhar a arquitetura: modelo C4
11. Registrar decisões: ADR
12. Trade-offs: como argumentar uma escolha
13. Estudo de caso + entrega: arquitetura do chat em C4 + 2 ADRs

## Módulo 7 — Sistemas distribuídos e resiliência
1. Por que distribuir dá trabalho (falácias)
2. Idempotência (requisição repetida não duplica)
3. Retry, backoff e timeout
4. Circuit breaker e fallback
5. Consistência eventual e teorema CAP (sem matemática)
6. Saga e transação distribuída
7. Outbox pattern
8. Estudo de caso: "o e-mail de notificação saiu 2 vezes"

## Módulo 8 — Segurança de aplicações
1. Confidencialidade, integridade, disponibilidade
2. Autenticação × autorização
3. Senhas: hash, salt, por que nunca criptografia reversível
4. Sessão × JWT (riscos de cada)
5. OAuth2 e OpenID Connect (login com Google/Microsoft)
6. Controle de acesso: RBAC, por recurso, IDOR
7. OWASP Top 10 — injeção
8. OWASP — XSS e CSRF
9. OWASP — falhas de configuração, componentes vulneráveis
10. Segredos: connection string, chaves, cofres
11. Upload seguro de arquivos
12. Modelagem de ameaças (STRIDE)
13. Logs de auditoria
14. Estudo de caso: "ache as falhas" numa tela de documentos

## Módulo 9 — LGPD e privacidade
1. LGPD em linguagem simples: dado pessoal, dado sensível, titular
2. Bases legais (consentimento não é a única)
3. Direitos do titular (acesso, correção, exclusão) e o impacto no sistema
4. Privacy by design: coletar o mínimo
5. Retenção, anonimização e pseudonimização
6. Incidente de dados: o que fazer
7. Sigilo profissional (advocacia) × LGPD
8. Estudo de caso: o que guardar e por quanto tempo nos documentos de clientes

## Módulo 10 — Qualidade (conceito)
1. O que é qualidade de software
2. Pirâmide de testes e o que vale testar
3. Testes de unidade × integração × ponta a ponta (conceito)
4. Code review: o que olhar
5. Análise estática e lint
6. Dívida técnica: como medir e negociar
7. Estudo de caso: revisar um PR gerado por IA

## Módulo 11 — Entrega e operação
1. Ambientes: dev, homologação, produção
2. Build, artefato e versionamento (SemVer)
3. CI/CD
4. Containers e Docker (conceito)
5. Orquestração (Kubernetes) em 1 aula
6. Nuvem: IaaS, PaaS, SaaS, serverless
7. Configuração por ambiente e feature flags
8. Deploy sem queda: blue-green, canary, rollback
9. Observabilidade: logs, métricas, tracing
10. Alertas e resposta a incidentes (post-mortem)
11. Estudo de caso: pipeline de entrega do elawadv

## Módulo 12 — Performance e custo
1. Latência × throughput; percentis (p95)
2. Achar o gargalo antes de otimizar
3. Cache em camadas (navegador, CDN, servidor, banco)
4. Processamento assíncrono e filas para tarefas pesadas
5. Escalar vertical × horizontal
6. Performance no front (carregamento, bundle, lazy loading)
7. Custo de nuvem (FinOps básico)
8. Estudo de caso: "a listagem de processos ficou lenta"

## Módulo 13 — Legado e refatoração
1. O que é código legado e por que ele existe
2. Ler código que não é seu (e de IA)
3. Refatoração segura: passos pequenos
4. Code smells mais comuns
5. Estrangulamento (strangler fig) para trocar partes antigas
6. Migração de dados sem parar o sistema
7. Estudo de caso: plano para refatorar um serviço grande

## Módulo 14 — UX e acessibilidade para dev
1. Princípios de usabilidade (heurísticas de Nielsen)
2. Estados de tela: vazio, carregando, erro, sucesso
3. Formulários e mensagens de erro boas
4. Acessibilidade (WCAG) essencial
5. Design system e componentes
6. Estudo de caso: revisar uma tela real

## Módulo 15 — IA aplicada a sistemas
1. Como um LLM funciona (sem matemática)
2. Tokens, contexto e custo
3. Prompt como parte do sistema (versão, teste, guarda)
4. RAG: a IA consultando seus documentos
5. Embeddings e busca vetorial
6. Agentes e ferramentas (function calling)
7. Riscos: alucinação, prompt injection, vazamento de dados
8. Arquitetura de uma funcionalidade com IA
9. Estudo de caso: assistente que resume documentos do cliente

## Módulo 16 — Habilidades de sênior
1. O que muda de pleno para sênior
2. Comunicar decisão técnica com prós e contras
3. Escrever documentação técnica (RFC, ADR, README)
4. Code review que ensina
5. Negociar prazo e escopo
6. Estimar e lidar com incerteza
7. Mentorar e delegar
8. Estudo de caso: defender uma arquitetura numa reunião

## Módulo 17 — Projeto de sistemas (capstone)
1. Roteiro de system design: requisitos → números → desenho → riscos
2. Caso: chat em tempo real
3. Caso: upload e gestão de documentos
4. Caso: notificações (e-mail, push, WhatsApp)
5. Caso: timesheet e faturamento
6. Caso: busca de processos
7. Entrega final: design doc completo de um sistema

## Módulo 18 — Hacking ético (fase 2)
1. Ética, lei e escopo (autorização é tudo)
2. Redes só o que o pentest usa: IP, portas, protocolos
3. Redes: DNS, HTTP por dentro, proxy
4. Linux essencial para segurança
5. Metodologia de pentest (reconhecimento → exploração → relatório)
6. Reconhecimento e enumeração
7. Ferramentas: proxy de interceptação (Burp/ZAP)
8. Pentest web na prática: falhas do OWASP em laboratório
9. Escrever o relatório de pentest
10. Laboratórios e CTFs (TryHackMe, HackTheBox) e caminho de certificações

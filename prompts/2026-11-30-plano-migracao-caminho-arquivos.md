# Plano — Corrigir o caminho dos arquivos ("itens") e migrar em background

> Resumo para levar ao Claude com acesso ao projeto. Tudo aqui é descrito **por função**; o Claude local localiza classes, rotas e coleções no código.

## 1. O problema (como relatado)
- Uma alteração anterior passou a incluir o segmento **`itens`** no caminho de armazenamento dos arquivos (chave no S3/Amazon e chave de armazenamento gravada no banco).
- Afeta **Meus documentos** e os **anexos**: cliente, tarefa, fornecedor (e verificar prazo — talvez não tenha sido alterado).
- Sintoma: para **alguns usuários funciona, para outros não**. O **usuário principal** enxerga; **usuários adicionais** muitas vezes **não enxergam** os documentos.
- Uma tentativa anterior de correção mexeu em muita coisa e não ficou boa → **descartar e refazer com escopo controlado**.

## 2. Regra correta (a CONFIRMAR pelo histórico do git)
Lembrança do padrão antigo (validar nos commits anteriores à mudança):
```
<id do usuário PAI (conta principal)> / <contexto: documentos | cliente | tarefa | prazo | fornecedor> / <id da pasta> / <id do arquivo (ou nome?)>
```
Pontos a confirmar no código antigo:
- se o último segmento era o **id do arquivo** ou o **nome do arquivo** (com extensão?);
- se o primeiro segmento é sempre o **usuário pai**, mesmo quando quem envia é um usuário adicional;
- o nome exato de cada contexto (ex.: como "cliente", "tarefa" eram escritos);
- se havia prefixo de ambiente/bucket.

## 3. Etapa A — Levantamento (somente leitura, nada é alterado)
Entregar um relatório com:
1. **Commit que introduziu `itens`**: `git log -S "itens"` / `git log -G "itens"` nos repositórios de back e front; data, autor, arquivos e diff.
2. **Todos os pontos que usam `itens`** no caminho/chave: onde **monta** o caminho, onde **salva** no S3, onde **grava** a chave no banco, onde **busca/lê/baixa/gera URL assinada**, onde **exclui**, onde **move/renomeia**, onde **copia** (ex.: duplicar), em cada contexto (Documentos, cliente, tarefa, prazo, fornecedor).
3. **Regra antiga exata**: o código de montagem do caminho ANTES da mudança, com exemplo real de chave (sem dados de cliente).
4. **Causa do usuário adicional**: verificar se o caminho/consulta usa o **id do usuário logado** em vez do **id do usuário pai** (hipótese principal), e se a consulta ao banco filtra por dono em vez de por conta. Listar hipóteses com evidência.
5. **Tamanho do estrago**: contagem de registros no banco com chave contendo `itens` por contexto, e se o objeto existe no S3 na chave nova, na antiga ou em ambas (amostragem + contagem).
6. Também a **tentativa de correção anterior** (o que ela alterou), para não conflitar.

## 4. Etapa B — Corrigir o código (fonte única do caminho)
- **Um único construtor de caminho no back-end** (camada Business) usado por TODOS os fluxos (upload, leitura, download, URL assinada, exclusão, cópia, movimentação), voltando à **regra antiga sem `itens`**. Nenhum outro lugar monta caminho "na mão".
- Sempre usar o **id do usuário pai** no primeiro segmento (corrige o usuário adicional, se a hipótese se confirmar).
- **Leitura tolerante durante a transição**: ao buscar um arquivo, tentar a chave correta; se não existir, tentar a chave com `itens` (legado). Assim nada quebra enquanto a migração roda. Remover o fallback só no fim (Etapa F).
- Remover do sistema todas as ocorrências de `itens` ligadas a caminho/chave de arquivo (Documentos e anexos).

## 5. Etapa C — Migração em background
### O que migrar (por arquivo)
1. Calcular a **chave correta** a partir dos dados do banco (usuário pai, contexto, pasta, arquivo).
2. **S3 não tem "mover"**: `CopyObject` da chave errada → chave correta (mantendo metadados/Content-Type), **conferir** (HeadObject: existe e mesmo tamanho/ETag), **atualizar a chave no banco** (`$set` só do campo da chave + marcador de migração), e só então **apagar o objeto antigo** (ou marcar para exclusão posterior — ver Etapa F).
3. Se a chave correta já existir (ex.: arquivo já estava certo no S3 e só o banco errado), só atualizar o banco.
4. Se nenhum dos dois existir: registrar como **órfão** no log (não apagar nada, não mostrar erro).

### Garantias (100% de acurácia, invisível ao usuário)
- **Idempotente**: rodar de novo não duplica nem estraga (sempre parte do estado do banco + existência no S3).
- **Por arquivo e em ordem segura**: copiar → verificar → atualizar banco → remover antigo. Se falhar no meio, a próxima execução retoma.
- **Trava por escopo** (lock por conta/contexto) para dois processos não migrarem o mesmo arquivo ao mesmo tempo.
- **Novas tentativas** com espera crescente (ex.: 3 tentativas: 1 min, 5 min, 30 min); falhas definitivas vão para uma lista de pendências com o motivo.
- **Nunca exibir erro** ao usuário; tudo só em log/telemetria.
- **Não bloquear a tela**: o front apenas dispara (fire-and-forget) e segue; quem executa é o back-end (fila/serviço em segundo plano), nunca o navegador.
- **Lotes pequenos** e limite de concorrência para não pesar no S3/banco.
- **Dry-run** obrigatório antes: modo que só calcula e registra o que faria (de → para), sem alterar nada.

### Gatilho — individual × geral (recomendação)
**Recomendado: híbrido.**
| Gatilho | O que faz | Por quê |
|---|---|---|
| Ao abrir **Meus documentos** | Enfileira a migração **da conta inteira** (todas as categorias), uma vez por conta (marcador "migrado"); depois não roda mais | Resolve tudo de quem usa o sistema, sem custo repetido |
| Ao abrir **anexos** de um cliente/tarefa/fornecedor | Enfileira só **aquele registro**, com prioridade | O que a pessoa está vendo é corrigido primeiro |
| **Job agendado** (madrugada) | Varre o que sobrou (contas que não acessaram) | Garante 100% sem depender de acesso |

Enquanto não migrou, a **leitura tolerante** (Etapa B) garante que o usuário vê o arquivo normalmente.

## 6. Etapa D — Banco de dados (responsabilidade do usuário)
- Os agentes **não alteram o banco por conta própria** fora do serviço de migração aprovado. Se for preciso índice/campo novo (ex.: marcador de migração, coleção de log de migração), entregar como **"🗄️ Pedido ao Banco"** para o usuário criar.
- Campo sugerido por arquivo: `migracaoCaminho: { status: pendente|ok|orfao|erro, tentativas, chaveAnterior, data }`.

## 7. Etapa E — Verificação
- Relatório pós-migração: total migrado, já correto, órfãos, erros, por contexto e por conta.
- Conferência por amostragem: abrir/baixar arquivos como **usuário principal** e como **usuário adicional** em Documentos e em cada tipo de anexo.
- Confirmar que nenhum registro no banco ainda tem `itens` na chave.

## 8. Etapa F — Limpeza
- Após período de segurança (ex.: 15–30 dias sem acesso a chaves antigas): apagar objetos antigos que ficaram, remover a leitura tolerante (fallback) e o código de migração/gatilhos.

## 9. Ordem de execução
1. Etapa A (levantamento) → revisar com o usuário.
2. Etapa B (código correto + leitura tolerante) → deploy.
3. Dry-run da migração → revisar o relatório.
4. Migração real (híbrida) → acompanhar logs.
5. Verificação (inclui usuário adicional) → Limpeza.

## 10. Perguntas em aberto (decidir antes da Etapa B)
- Último segmento: **id** ou **nome** do arquivo?
- Prazo foi alterado ou não?
- Apagar o objeto antigo na hora (após verificação) ou só na limpeza?
- Período de segurança antes da limpeza.

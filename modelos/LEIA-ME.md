# Lote inicial — 59 modelos do sistema (importação)

- Arquivo para importar: **[lote-inicial-59-modelos.json](https://raw.githubusercontent.com/jezielsilva/pagina-mocks-prompts/main/modelos/lote-inicial-59-modelos.json)** (formato `versao: 1` da Issue #54).
- Classificações com os nomes EXATOS do catálogo padrão (25 categorias / 41 subcategorias). Modelos "Gerais" vão com `classificacoes: []`. Trabalhista, Penal, Tributário e Administrativo vão só com a categoria (`subcategoria: null`), porque não têm subcategorias no catálogo.
- `origemRecomendada`: `manual` (peças iniciais/extrajudiciais) ou `processo` (peças dentro de um processo já existente). **Confirmar se o importador aceita `processo`**; se só aceitar `manual`, trocar em lote.
- Campos padronizados em grupos (Cliente, Parte contrária, Advogado, Processo, Conteúdo, Valores, Dados gerais e grupos específicos). Formatos usados: Texto, CpfCnpj, NumeroProcesso, Moeda, MoedaExtenso, DataExtenso, Lista.
- Texto jurídico revisado pela legislação vigente até a data, mas **cada modelo deve passar por revisão de advogado antes de ir para produção**.

## Modelos

| # | Nome | Categoria › Subcategoria | Origem |
|---|---|---|---|
| 1 | Procuração Ad Judicia et Extra | Geral (sem classificação) | manual |
| 2 | Substabelecimento | Geral (sem classificação) | processo |
| 3 | Declaração de Hipossuficiência | Geral (sem classificação) | manual |
| 4 | Contrato de Honorários Advocatícios | Geral (sem classificação) | manual |
| 5 | Notificação Extrajudicial | Geral (sem classificação) | manual |
| 6 | Juntada de Documentos | Geral (sem classificação) | processo |
| 7 | Manifestação / Petição Simples | Geral (sem classificação) | processo |
| 8 | Pedido de Habilitação nos Autos | Geral (sem classificação) | processo |
| 9 | Embargos de Declaração | Geral (sem classificação) | processo |
| 10 | Recurso de Apelação | Geral (sem classificação) | processo |
| 11 | Agravo de Instrumento | Geral (sem classificação) | processo |
| 12 | Acordo Extrajudicial | Geral (sem classificação) | manual |
| 13 | Ação de Cobrança | Direito Civil › Direito das Obrigações | manual |
| 14 | Ação Monitória | Direito Civil › Direito das Obrigações | manual |
| 15 | Execução de Título Extrajudicial | Direito Civil › Direito das Obrigações | manual |
| 16 | Ação de Indenização por Danos Morais e Materiais | Direito Civil › Responsabilidade Civil | manual |
| 17 | Ação de Obrigação de Fazer com Tutela de Urgência | Direito Civil › Direito das Obrigações | manual |
| 18 | Contestação Cível | Direito Civil › Direito das Obrigações | processo |
| 19 | Ação de Usucapião | Direito Civil › Direito das Coisas (Direitos Reais) | manual |
| 20 | Ação de Despejo por Falta de Pagamento | Direito Civil › Direito Imobiliário | manual |
| 21 | Ação de Reintegração de Posse | Direito Civil › Direito Possessório | manual |
| 22 | Divórcio Consensual | Direito Civil › Direito de Família | manual |
| 23 | Ação de Divórcio Litigioso | Direito Civil › Direito de Família | manual |
| 24 | Ação de Alimentos | Direito Civil › Direito de Família | manual |
| 25 | Ação de Guarda e Regulamentação de Convivência | Direito Civil › Direito de Família | manual |
| 26 | Inventário / Arrolamento | Direito Civil › Direito das Sucessões | manual |
| 27 | Ação Declaratória de Inexistência de Débito c/c Danos Morais (Negativação Indevida) | Direito do Consumidor › Práticas comerciais abusivas | manual |
| 28 | Ação Revisional de Contrato Bancário | Direito do Consumidor › Proteção do consumidor bancário | manual |
| 29 | Ação de Repactuação de Dívidas (Superendividamento) | Direito do Consumidor › Superendividamento | manual |
| 30 | Ação por Vício do Produto ou Serviço | Direito do Consumidor › Vícios de produtos e serviços | manual |
| 31 | Ação de Repetição de Indébito | Direito do Consumidor › Práticas comerciais abusivas | manual |
| 32 | Ação de Obrigação de Fazer contra Plano de Saúde | Direito do Consumidor › Contratos de consumo | manual |
| 33 | Ação Indenizatória por Cancelamento/Atraso de Voo | Direito do Consumidor › Responsabilidade pelo fato do produto ou serviço | manual |
| 34 | Reclamação Trabalhista – Verbas Rescisórias | Direito Trabalhista | manual |
| 35 | Reclamação Trabalhista – Horas Extras | Direito Trabalhista | manual |
| 36 | Reclamação Trabalhista – Reconhecimento de Vínculo | Direito Trabalhista | manual |
| 37 | Reclamação Trabalhista – Indenização por Acidente de Trabalho | Direito Trabalhista | manual |
| 38 | Contestação Trabalhista | Direito Trabalhista | processo |
| 39 | Recurso Ordinário Trabalhista | Direito Trabalhista | processo |
| 40 | Homologação de Acordo Extrajudicial Trabalhista | Direito Trabalhista | manual |
| 41 | Requerimento Administrativo ao INSS | Direito Previdenciário › Aposentadoria | manual |
| 42 | Ação de Concessão de Aposentadoria | Direito Previdenciário › Aposentadoria | processo |
| 43 | Ação de Concessão de BPC/LOAS | Direito Previdenciário › BPC | processo |
| 44 | Ação de Restabelecimento de Auxílio por Incapacidade Temporária | Direito Previdenciário › Auxílio por incapacidade temporária | processo |
| 45 | Ação de Concessão de Pensão por Morte | Direito Previdenciário › Pensão | processo |
| 46 | Recurso Administrativo ao CRPS | Direito Previdenciário › Aposentadoria | processo |
| 47 | Resposta à Acusação | Direito Penal | processo |
| 48 | Habeas Corpus | Direito Penal | processo |
| 49 | Pedido de Liberdade Provisória / Relaxamento de Prisão | Direito Penal | processo |
| 50 | Alegações Finais (Memoriais) | Direito Penal | processo |
| 51 | Contrato Social de Sociedade Limitada | Direito Empresarial (Comercial) › Direito Societário | manual |
| 52 | Ação de Dissolução Parcial de Sociedade | Direito Empresarial (Comercial) › Direito Societário | manual |
| 53 | Contrato de Prestação de Serviços Empresariais | Direito Empresarial (Comercial) › Contratos Empresariais | manual |
| 54 | Execução de Duplicata ou Cheque | Direito Empresarial (Comercial) › Direito Cambiário e Títulos de Crédito | manual |
| 55 | Mandado de Segurança Tributário | Direito Tributário | manual |
| 56 | Ação Anulatória de Débito Fiscal | Direito Tributário | manual |
| 57 | Embargos à Execução Fiscal | Direito Tributário | processo |
| 58 | Mandado de Segurança | Direito Administrativo | manual |
| 59 | Defesa / Recurso em Processo Administrativo | Direito Administrativo | manual |

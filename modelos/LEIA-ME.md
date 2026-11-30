# Lote inicial — 59 modelos do sistema (importação)

- Arquivo para importar: **[lote-inicial-59-modelos.json](https://raw.githubusercontent.com/jezielsilva/pagina-mocks-prompts/main/modelos/lote-inicial-59-modelos.json)** (formato `versao: 1` da Issue #54).
- Classificações com os nomes EXATOS do catálogo padrão (25 categorias / 41 subcategorias). Os 12 modelos gerais foram encaixados em Direito Civil (mandato e honorários em Direito Contratual; declaração de hipossuficiência em Direito das Pessoas; notificação e acordo em Direito das Obrigações; peças processuais genéricas só na categoria). Trabalhista, Penal, Tributário e Administrativo vão só com a categoria (`subcategoria: null`), porque não têm subcategorias no catálogo.
- `origemRecomendada`: `manual` (peças iniciais/extrajudiciais) ou `processo` (peças dentro de um processo já existente). **Confirmar se o importador aceita `processo`**; se só aceitar `manual`, trocar em lote.
- Campos padronizados em grupos (Cliente, Parte contrária, Advogado, Processo, Conteúdo, Valores, Dados gerais e grupos específicos). Formatos usados: Texto, CpfCnpj, NumeroProcesso, Moeda, MoedaExtenso, DataExtenso, Lista.
- Texto jurídico revisado pela legislação vigente até a data, mas **cada modelo deve passar por revisão de advogado antes de ir para produção**.

## Modelos

| # | Nome | Categoria › Subcategoria | Origem |
|---|---|---|---|
| 1 | Procuração Ad Judicia et Extra | Direito Civil › Direito Contratual | manual |
| 2 | Substabelecimento | Direito Civil › Direito Contratual | processo |
| 3 | Declaração de Hipossuficiência | Direito Civil › Direito das Pessoas | manual |
| 4 | Contrato de Honorários Advocatícios | Direito Civil › Direito Contratual | manual |
| 5 | Notificação Extrajudicial | Direito Civil › Direito das Obrigações | manual |
| 6 | Juntada de Documentos | Direito Civil | processo |
| 7 | Manifestação / Petição Simples | Direito Civil | processo |
| 8 | Pedido de Habilitação nos Autos | Direito Civil | processo |
| 9 | Embargos de Declaração | Direito Civil | processo |
| 10 | Recurso de Apelação | Direito Civil | processo |
| 11 | Agravo de Instrumento | Direito Civil | processo |
| 12 | Acordo Extrajudicial | Direito Civil › Direito das Obrigações | manual |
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

## Revisão com pesquisa (30/11/2026)
Atualizações aplicadas a partir de pesquisa em fontes oficiais e jurídicas:
- **Juros e correção (Lei nº 14.905/2024):** correção pelo IPCA (art. 389, parágrafo único, CC) e juros pela taxa legal (Selic − IPCA, art. 406, §1º, CC), em cobrança, monitória, execução e indenização (+ Súmulas 43, 54 e 362 do STJ; método bifásico do dano moral).
- **Valores de 2026:** salário mínimo R$ 1.621,00 (Decreto nº 12.797/2025); teto do RGPS R$ 8.475,55; 40% do teto (gratuidade trabalhista) R$ 3.390,22; 1/4 do SM (BPC) R$ 405,25; teto do JEF (60 SM) R$ 97.260,00.
- **Previdenciário:** regras de transição de 2026 (103/93 pontos; idade progressiva 64a6m/59a6m), Temas 334/STF, 995 e 1.030/STJ; BPC com RE 567.985/580.963, Tema 185/STJ e art. 20-B da LOAS; pensão com os prazos de 90/180 dias do art. 74.
- **Consumidor:** plano de saúde com os 5 requisitos cumulativos da ADI 7.265 (STF, 18/09/2025) e a Lei nº 14.454/2022; voo com o art. 251-A do CBA (Lei nº 14.034/2020) e o REsp 1.584.465/MG (dano moral não presumido); negativação com a ressalva da Súmula 385; revisional com as Súmulas 297, 381, 382 e 530; superendividamento com o mínimo existencial (Decreto nº 11.150/2022, red. Decreto nº 11.567/2023).
- **Trabalhista:** Tema 932/STF (responsabilidade objetiva em atividade de risco), ADI 6.050 (art. 223-G como parâmetro orientador), ADI 5.766 (honorários do beneficiário da gratuidade), ADCs 58/59, IN 41/2018 (valores por estimativa), Súmulas 338 e 378 do TST, art. 71, §4º (natureza indenizatória).
- **Civil:** prescrição do art. 206, §5º, I; caução e valor da causa no despejo; art. 733 (divórcio judicial com filhos menores); Súmula 277 (alimentos desde a citação); arts. 48 e 610, §1º, no inventário; via extrajudicial da usucapião.
- **Penal:** ANPP (art. 28-A) e sursis processual; revisão da preventiva a cada 90 dias (art. 316, parágrafo único); vedação da preventiva de ofício (art. 311).
- **Tributário:** Súmulas 112 e 213 do STJ, Súmula Vinculante 28, prazos do art. 16 da LEF.
- Campo novo: `danoMoral` (valor pretendido de dano moral), separado de `valor` (dano material).

⚠️ Jurisprudência e valores mudam: **revisar antes de cada uso** e passar todos os modelos por revisão de advogado.

## Classificação no Gerador (Categoria › Subcategoria) — 30/11/2026
4 categorias, cada uma com suas subcategorias. Totais: Petições iniciais 36 · Petições intermediárias 10 · Recursos 5 · Documentos de apoio 8.
Casos de fronteira: Habeas Corpus (48) e Homologação de acordo trabalhista (40) = iniciais (ação própria); Embargos à Execução Fiscal (57) = intermediária (defesa no processo, embora seja ação incidental); Defesa/Recurso administrativo (59) = intermediária (vira Recursos se for usado só como recurso); Requerimento ao INSS (41) = inicial (abre o pedido administrativo).

| # | Modelo | Categoria › Subcategoria |
|---|---|---|
| 1 | Procuração Ad Judicia et Extra | Documentos de apoio › Procuração |
| 2 | Substabelecimento | Documentos de apoio › Procuração |
| 3 | Declaração de Hipossuficiência | Documentos de apoio › Declaração |
| 4 | Contrato de Honorários Advocatícios | Documentos de apoio › Contrato |
| 5 | Notificação Extrajudicial | Documentos de apoio › Notificação |
| 6 | Juntada de Documentos | Petições intermediárias › Processo Civil |
| 7 | Manifestação / Petição Simples | Petições intermediárias › Processo Civil |
| 8 | Pedido de Habilitação nos Autos | Petições intermediárias › Processo Civil |
| 9 | Embargos de Declaração | Recursos › Processo Civil |
| 10 | Recurso de Apelação | Recursos › Processo Civil |
| 11 | Agravo de Instrumento | Recursos › Processo Civil |
| 12 | Acordo Extrajudicial | Documentos de apoio › Contrato |
| 13 | Ação de Cobrança | Petições iniciais › Direito Civil |
| 14 | Ação Monitória | Petições iniciais › Direito Civil |
| 15 | Execução de Título Extrajudicial | Petições iniciais › Direito Civil |
| 16 | Ação de Indenização por Danos Morais e Materiais | Petições iniciais › Direito Civil |
| 17 | Ação de Obrigação de Fazer com Tutela de Urgência | Petições iniciais › Direito Civil |
| 18 | Contestação Cível | Petições intermediárias › Direito Civil |
| 19 | Ação de Usucapião | Petições iniciais › Direito Civil |
| 20 | Ação de Despejo por Falta de Pagamento | Petições iniciais › Direito Civil |
| 21 | Ação de Reintegração de Posse | Petições iniciais › Direito Civil |
| 22 | Divórcio Consensual | Petições iniciais › Direito Civil |
| 23 | Ação de Divórcio Litigioso | Petições iniciais › Direito Civil |
| 24 | Ação de Alimentos | Petições iniciais › Direito Civil |
| 25 | Ação de Guarda e Regulamentação de Convivência | Petições iniciais › Direito Civil |
| 26 | Inventário / Arrolamento | Petições iniciais › Direito Civil |
| 27 | Ação Declaratória de Inexistência de Débito c/c Danos Morais (Negativação Indevida) | Petições iniciais › Direito do Consumidor |
| 28 | Ação Revisional de Contrato Bancário | Petições iniciais › Direito do Consumidor |
| 29 | Ação de Repactuação de Dívidas (Superendividamento) | Petições iniciais › Direito do Consumidor |
| 30 | Ação por Vício do Produto ou Serviço | Petições iniciais › Direito do Consumidor |
| 31 | Ação de Repetição de Indébito | Petições iniciais › Direito do Consumidor |
| 32 | Ação de Obrigação de Fazer contra Plano de Saúde | Petições iniciais › Direito do Consumidor |
| 33 | Ação Indenizatória por Cancelamento/Atraso de Voo | Petições iniciais › Direito do Consumidor |
| 34 | Reclamação Trabalhista – Verbas Rescisórias | Petições iniciais › Direito do Trabalho |
| 35 | Reclamação Trabalhista – Horas Extras | Petições iniciais › Direito do Trabalho |
| 36 | Reclamação Trabalhista – Reconhecimento de Vínculo | Petições iniciais › Direito do Trabalho |
| 37 | Reclamação Trabalhista – Indenização por Acidente de Trabalho | Petições iniciais › Direito do Trabalho |
| 38 | Contestação Trabalhista | Petições intermediárias › Direito do Trabalho |
| 39 | Recurso Ordinário Trabalhista | Recursos › Direito do Trabalho |
| 40 | Homologação de Acordo Extrajudicial Trabalhista | Petições iniciais › Direito do Trabalho |
| 41 | Requerimento Administrativo ao INSS | Petições iniciais › Direito Previdenciário |
| 42 | Ação de Concessão de Aposentadoria | Petições iniciais › Direito Previdenciário |
| 43 | Ação de Concessão de BPC/LOAS | Petições iniciais › Direito Previdenciário |
| 44 | Ação de Restabelecimento de Auxílio por Incapacidade Temporária | Petições iniciais › Direito Previdenciário |
| 45 | Ação de Concessão de Pensão por Morte | Petições iniciais › Direito Previdenciário |
| 46 | Recurso Administrativo ao CRPS | Recursos › Direito Previdenciário |
| 47 | Resposta à Acusação | Petições intermediárias › Direito Penal |
| 48 | Habeas Corpus | Petições iniciais › Direito Penal |
| 49 | Pedido de Liberdade Provisória / Relaxamento de Prisão | Petições intermediárias › Direito Penal |
| 50 | Alegações Finais (Memoriais) | Petições intermediárias › Direito Penal |
| 51 | Contrato Social de Sociedade Limitada | Documentos de apoio › Contrato |
| 52 | Ação de Dissolução Parcial de Sociedade | Petições iniciais › Direito Empresarial |
| 53 | Contrato de Prestação de Serviços Empresariais | Documentos de apoio › Contrato |
| 54 | Execução de Duplicata ou Cheque | Petições iniciais › Direito Empresarial |
| 55 | Mandado de Segurança Tributário | Petições iniciais › Direito Tributário |
| 56 | Ação Anulatória de Débito Fiscal | Petições iniciais › Direito Tributário |
| 57 | Embargos à Execução Fiscal | Petições intermediárias › Direito Tributário |
| 58 | Mandado de Segurança | Petições iniciais › Direito Administrativo |
| 59 | Defesa / Recurso em Processo Administrativo | Petições intermediárias › Direito Administrativo |

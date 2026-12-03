# Health Score e Gestão de Riscos

### <b>Metodologia de Health Score e Priorização de Carteira<br /></b>

O Health Score é um indicador que avalia a saúde do cliente em uma escala de 0 a 100, permitindo identificar riscos de churn, direcionar ações preventivas e apoiar a priorização estratégica da carteira.

Para este modelo demonstrativo de uma operação SaaS B2B, foram definidos seis critérios de avaliação, com pesos atribuídos de acordo com sua relevância para a retenção, a geração de valor e a sustentabilidade da receita recorrente.

- Adoção e utilização da solução: 25%.
- Engajamento e relacionamento: 15%.
- Satisfação do cliente: 15%.
- Experiência com o suporte: 10%.
- Percepção de valor e resultados: 15%.
- Comportamento contratual e financeiro: 20%.

### Metodologia de Avaliação e Pontuação

Modelo demonstrativo para SaaS B2B: as metas abaixo são propostas para simulação, não benchmarks universais. Devem ser calibradas por segmento, maturidade, contrato e jornada do cliente.

<b>Regra de cálculo:</b> cada subindicador recebe uma pontuação proporcional ao cumprimento da meta, limitada ao máximo previsto. Pontos = peso do subindicador × mínimo entre 1 e (resultado observado ÷ meta). Para taxas, usar a mesma unidade no resultado e na meta. Somar os subindicadores de cada critério e, depois, os seis critérios. Não arredondar etapas intermediárias; arredondar o total apenas para apresentação, se necessário.

| Critério | Subindicador | Meta demonstrativa | Pontos máximos | Fonte |
| --- | --- | --- | --- | --- |
| Adoção | Frequência de uso: dias ativos em relação aos dias úteis esperados | 100% dos dias esperados | 10 | Telemetria |
| Adoção | Funcionalidades estratégicas utilizadas / previstas no plano | 100% | 10 | Telemetria |
| Adoção | Usuários ativos / licenças contratadas | 100% | 5 | Relatório de usuários |
| Engajamento | Reuniões realizadas / planejadas | 100% | 5 | CRM |
| Engajamento | Solicitações respondidas no prazo acordado / solicitações enviadas | 100% | 5 | CRM |
| Engajamento | Ações do cliente concluídas no prazo / ações previstas | 100% | 5 | Plano de sucesso |
| Satisfação | Respostas positivas à pesquisa CSAT / respostas válidas | 100% | 10 | Pesquisa CSAT |
| Satisfação | Nota de relacionamento (escala 0 a 10) | 10 | 5 | Pesquisa de relacionamento |
| Suporte | Chamados resolvidos dentro do SLA / chamados encerrados | 100% | 5 | Sistema de tickets |
| Suporte | Chamados sem reabertura / chamados encerrados | 100% | 5 | Sistema de tickets |
| Valor percebido | Metas de negócio atingidas / metas previstas | 100% | 10 | Plano de sucesso e indicadores do cliente |
| Valor percebido | Nota de percepção de valor (escala 0 a 10) | 10 | 5 | Reunião de resultados |
| Contratual e financeiro | Pagamentos no prazo / pagamentos vencidos no período | 100% | 10 | Financeiro |
| Contratual e financeiro | Nota de intenção de continuidade (escala 0 a 10) | 10 | 10 | Reunião de renovação / CRM |

<b>Periodicidade:</b> avaliação mensal; considerar os últimos 30 dias para uso, engajamento e suporte, e os últimos 90 dias para pesquisas, resultados e pagamentos, respeitando o ciclo contratual. Se não houver observação válida ou denominador for zero, registrar como não avaliado e sinalizar Health Score incompleto, sem presumir nota zero ou máxima. A calculadora demonstrativa pressupõe todos os critérios preenchidos; a coleta e validação dos dados são manuais.

### Exemplo prático — Gama Fiscal (dados simulados)

| Critério | Evidências simuladas e cálculo | Pontos |
| --- | --- | --- |
| Adoção | 90% da frequência esperada (9) + 100% das funcionalidades previstas (10) + 80% das licenças ativas (4) | 23/25 |
| Engajamento | 100% das reuniões (5) + 80% das respostas no prazo (4) + 80% das ações no prazo (4) | 13/15 |
| Satisfação | CSAT positivo de 90% (9) + nota de relacionamento 10/10 (5) | 14/15 |
| Suporte | 100% dentro do SLA (5) + 80% sem reabertura (4) | 9/10 |
| Valor percebido | 90% das metas atingidas (9) + percepção de valor 8/10 (4) | 13/15 |
| Contratual e financeiro | 100% dos pagamentos no prazo (10) + intenção de continuidade 8/10 (8) | 18/20 |
| <b>Total</b> | <b>Soma direta</b> | <b>90/100</b> |

<b>Classificação e ação sugerida:</b> abaixo de 50 = crítico (intervenção prioritária); de 50 a menos de 80 = atenção (plano preventivo); de 80 a 100 = saudável (consolidação de valor e avaliação de expansão). Sinais críticos, como pedido de cancelamento, devem gerar ação imediata independentemente da nota.

### Identificação de sinais de risco de churn

Considerei sinais como uso da solução, engajamento, solicitações de suporte e indicadores contratuais, como redução de usuários e solicitação de backup ou exportação de dados. Com essa leitura conjunta, antecipava riscos de churn e ativava ações preventivas com áreas internas.

Esses sinais devem ser interpretados em conjunto e contextualizados antes de concluir que existe intenção de cancelamento.

### Calculadora de Health Score

As pontuações dos três clientes são fictícias. A tabela soma os seis critérios; o exemplo acima demonstra como justificar as notas com evidências em uma operação real.

<database url="https://app.notion.com/p/42a126e89b1b8189bcc4f2c92252c238" data-source-url="collection://42a126e8-9b1b-8091-96f0-000b43b35c8b" inline="true"></database>

<p />

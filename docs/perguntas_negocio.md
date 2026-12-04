# 📋 Perguntas de Negócio & Gabarito Executivo — Rede Aurora Odontologia

Este documento consolida o contexto de negócio, as perguntas estratégicas levantadas pela diretoria (Marina Teixeira e Dr. Henrique) e as respostas extraídas do modelo analítico no recorte oficial de avaliação (**Setembro/2026**).

---

## 🔹 Fase 01 — Diagnóstico Comercial: Vendas vs. Metas por Recorte
**Contexto:** Unificação de três planilhas divergentes em uma fonte única da verdade, apresentando **valor** e **quantidade** lado a lado contra suas respectivas metas em 7 recortes navegáveis, com tratamento explícito de `"sem meta"`.

| # | Pergunta de Aprovação (Setembro/2026) | Critério de Cálculo | Resposta Encontrada |
| :--- | :--- | :--- | :--- |
| **1.1** | Qual foi o valor líquido vendido pela rede e qual percentual da meta de valor ele representa? | Valor líquido total da rede; Meta da rede = soma das metas das filiais (% com 1 casa decimal). | `[R$ Valor] — [XX,X%]` *(conferir na Pág. 1)* |
| **1.2** | Qual filial vendeu mais em valor líquido e qual o percentual de atingimento da meta de valor dela? | Ranking de filiais por valor líquido vendido vs. meta de valor da filial. | `[Nome da Filial] — [XX,X%]` *(conferir na Pág. 2)* |
| **1.3** | Qual cidade teve mais vendas em quantidade (número de vendas)? Ela também é a primeira em valor líquido? | Ranking de cidades por contagem de vendas vs. ranking por valor líquido. | `[Nome da Cidade] — [Sim/Não]` *(conferir na Pág. 2)* |
| **1.4** | Entre os vendedores com meta de valor, qual está mais distante da própria meta, em percentual de atingimento? | Menor `% Atingimento Valor` considerando apenas vendedores que possuem meta cadastrada. | `[Nome do Vendedor] — [XX,X%]` *(conferir na Pág. 2)* |
| **1.5** | Qual grupo de serviço mais vendeu em valor e qual a sua participação no total da rede? | Calculado sobre o **valor bruto dos itens** (`itens_venda[valor_total]`), pois o desconto não é rateado por item. | `[Grupo Líder] — [XX,X%]` *(conferir na Pág. 2)* |

---

## 🔹 Fase 02 — Decisão Gerencial: Faixas de Atingimento, Funil, Mix e Governança
**Contexto:** Evolução do painel para ferramenta de ação gerencial: classificação em faixas de desempenho (`< 90%`, `90% a 99%`, `≥ 100%`), diagnóstico de conversão via funil de orçamentos, rateio interno por grupo de serviço e auditoria de cadastros sem meta em 2026.

| # | Pergunta de Aprovação (Setembro/2026) | Critério de Cálculo | Resposta Encontrada |
| :--- | :--- | :--- | :--- |
| **2.1** | Quantas filiais **ativas** bateram 100% ou mais da meta de valor, e quantas bateram a de valor mas **não** a de quantidade? | Dois números inteiros filtrando `Situacao = Ativa` em Set/2026. | `[X] filiais bateram valor` \| `[Y] bateram valor, mas não qtd` *(conferir na matriz da Pág. 3)* |
| **2.2** | Qual filial teve a maior taxa de conversão de orçamentos e ela bateu a meta de valor? | `Conversão = Orçamentos Aprovados ÷ Orçamentos Criados` (pela data do orçamento). | `[Nome da Filial] — [Sim/Não]` *(conferir no gráfico de barras da Pág. 3)* |
| **2.3** | Qual foi o valor líquido de orçamentos perdidos da rede em setembro/2026 e quanto ele representa do valor líquido vendido no mês? | Soma do valor líquido dos orçamentos perdidos e razão `Valor Perdido ÷ Valor Líquido Vendido`. | `[R$ Valor Perdido] — [XX,X%]` *(conferir na Pág. 3)* |
| **2.4** | Quais filiais bateram a meta de valor com taxa de conversão **abaixo** da média da rede? | Cruzamento de `% Atingimento Valor ≥ 100%` com `Taxa de Conversão < Média da Rede` (`Aprovados ÷ Criados` totais). | `[Lista de Filiais]` *(conferir na Pág. 3)* |
| **2.5** | Qual a participação do grupo **Alinhador** no valor total da rede e, dentro dele, qual serviço tem a maior participação e quanto? | Calculado sobre o **valor bruto dos itens** (`valor_total`). | **17,17%** da rede \| **Alinhador Invisível Moderado** (**89,41%** dentro do grupo) |
| **2.6** | *(Auditoria de Governança)* Quantos cadastros estão sem meta definida em 2026 e qual o impacto em vendas? | Verificação na tela de alerta (`TemMeta = "sem meta"`). | **71 cadastros** (10 vendedores, 3 filiais e 58 profissionais) somando **R$ 3.398.380,00** em vendas |

---

## 💡 Principais Insights & Recomendações para a Diretoria
1. **Gestão de Meta (Valor vs. Volume):** A separação entre atingimento de valor e de quantidade permite identificar unidades que batem faturamento via ticket médio elevado (como procedimentos de *Alinhador Invisível Moderado*), mesmo ficando abaixo da meta de volume de atendimentos.
2. **Eficiência Comercial & Funil:** O acompanhamento conjunto da taxa de conversão por filial contra a média da rede evidencia unidades que dependem de alto volume de geração de orçamentos para compensar baixa conversão.
3. **Saneamento de Governança:** A inclusão da tela de alerta impede que cadastros sem meta fiquem ocultos nos rankings, dando visibilidade à diretoria sobre **R$ 3,39 milhões** movimentados sem parâmetro de cobrança em 2026.
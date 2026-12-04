# 🦷 Inteligência Comercial & Governança de Metas — Rede Aurora Odontologia

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%26%20Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Modelagem%20%26%20Métricas-003049?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Fase%2002%20Concluída-0D6E6E?style=for-the-badge)

## 📌 Visão Geral

### 🎯 Situação & Tarefa
A **Rede Aurora Odontologia**, uma rede de clínicas odontológicas com múltiplas filiais, enfrentava dificuldades para consolidar o acompanhamento comercial entre vendas realizadas, metas mensais (em valor e quantidade), eficiência do funil de orçamentos e governança de cadastros ativos sem metas definidas.

O desafio consistiu em projetar e desenvolver uma **solução completa (End-to-End) de Business Intelligence** em entregas evolutivas, transformando bases transacionais e de planejamento em um painel executivo interativo para apoiar decisões da diretoria comercial.

### ⚙️ Ação (Arquitetura & Engenharia Analítica)
- **Modelagem Dimensional (Star Schema):** Integração de tabelas fato (`vendas`, `orcamentos`, `itens_venda`, `metas_valor`, `metas_quantidade`) com dimensões de negócio (`calendario`, `filiais`, `cidades`, `vendedores`, `profissionais`, `grupos_servico`, `servicos`).
- **Engenharia de Métricas em DAX:**
  - Criação de medidas dinâmicas de atingimento e classificação automática por faixas (`≥ 100% Meta Batida`, `90% a 99% Em Atenção`, `< 90% Abaixo da Meta`).
  - Uso de `ALLSELECTED` em nível de coluna para cálculo preciso de rateio interno dentro de hierarquias de grupos de serviço.
  - Tratamento de exceções para identificação de registros `"sem meta"` sem distorcer médias ou rankings.
- **Data Storytelling & UX/UI:** Paleta corporativa sob medida, navegação lateral estilo aplicativo, formatação condicional orientada à ação e banners de alerta para governança cadastral.

### 📈 Resultados & Principais Insights (Recorte: Setembro/2026)
- **Performance de Filiais:** Identificação imediata de **5 filiais** com meta batida (≥ 100%) e **39 filiais** na zona de atenção (90% a 99%), direcionando o foco da gestão comercial.
- **Eficiência do Funil:** Mapeamento da taxa de conversão de orçamentos (**40,16%**) e quantificação do volume financeiro em orçamentos não convertidos.
- **Mix de Receita:** O grupo **Alinhador** representou **17,17%** do faturamento total da rede no período, com forte concentração no serviço *Alinhador Invisível Moderado* (**89,41%** da receita do grupo).
- **Governança de Dados:** Auditoria automatizada revelou **71 cadastros sem meta em 2026** (10 vendedores, 3 filiais e 58 profissionais), que movimentaram **R$ 3,39 milhões** fora do radar de metas.

---

## 🧩 Evolução do Projeto por Fases

### 🔹 Fase 01 — Visão Executiva de Vendas e Atingimento por Recorte
- **Página 1 (Visão Geral):** KPIs consolidados de faturamento, volume, atingimento e evolução temporal.

![Visão Geral](https://github.com/nilatala/aurora-odontologia-bi-comercial/blob/main/fase-01-vendas-e-metas/imagens/pg1_visao_geral.png)

- **Página 2 (Análise Detalhada):** Navegação dinâmica entre 7 recortes comerciais (Filial, Cidade, Vendedor, Profissional, Grupo e Serviço).

![Análise Detalhada](https://github.com/nilatala/aurora-odontologia-bi-comercial/blob/main/fase-01-vendas-e-metas/imagens/pg2_analise_detalhada.png)


### 🔹 Fase 02 — Conversão, Mix de Serviços e Governança de Metas
- **Página 3 (Atingimento & Funil de Orçamentos):** Classificação das filiais por faixa de meta, funil dinâmico (*Gerados > Aprovados > Perdidos*) e taxa de conversão comparada à média da rede.

![Atingimento e Funil](https://github.com/nilatala/aurora-odontologia-bi-comercial/blob/main/fase-02-comercial/imagens/pg3_atingimento_funil.png)

- **Página 4 (Análise de Grupos e Serviços):** Matriz hierárquica com barras de dados proporcionais, participação sobre o total da rede e rateio interno por grupo.

![Análise de Grupos e Serviços](https://github.com/nilatala/aurora-odontologia-bi-comercial/blob/main/fase-02-comercial/imagens/pg4_grupos_servicos.png)

- **Página 5 (Alerta de Cadastro | Sem Meta 2026):** Painel de auditoria destacando registros sem metas cadastradas e seu impacto financeiro.

![Alerta de Cadastro](https://github.com/nilatala/aurora-odontologia-bi-comercial/blob/main/fase-02-comercial/imagens/pg5_alerta_sem_meta.png)

---

## 🛠️ Stack & Ferramentas
- **Power BI Desktop** (Power Query, Modelagem Estrela, DAX, Bookmarks e Formatação Condicional)
- **Git & GitHub** (Versionamento de entregáveis e documentação técnica)

---

📎 **Projeto desenvolvido no Bootcamp Educadados (2026)**  
👤 **Desenvolvido por:** Elizabeth Thomaz — *Física, Engenheira de Computação & Analista de Dados*  
📅 **Data:** Novembro de 2026
🔗 [LinkedIn](SEU_LINK_AQUI) | [Portfólio GitHub](https://github.com/nilatala)

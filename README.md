🎵 O Mistério do Festival Ilha do Som

«Desafio 03 — Análise de Dados

Investigação de vendas e relatos para identificar pontos críticos na operação do Festival Ilha do Som.»

---

🔎 Sobre o projeto

Como os dados podem revelar problemas que não são percebidos facilmente durante um evento?

Neste projeto, analisamos informações de vendas e relatos dos participantes do Festival Ilha do Som. Por meio do tratamento, da organização e do cruzamento dessas informações, buscamos identificar locais e horários que merecem atenção da organização.

🎯 Objetivo

Identificar possíveis pontos críticos na operação do festival, investigando:

- O comportamento das vendas;
- A distribuição dos relatos por local e horário;
- Os principais problemas relatados;
- A variação das vendas nos períodos analisados.

🛠️ Tecnologias utilizadas

Ferramenta| Aplicação
Python| Desenvolvimento da análise
Pandas| Tratamento e manipulação dos dados
Matplotlib| Visualização dos resultados
Seaborn| Construção dos mapas de calor
Google Colab| Ambiente de execução
Google Sheets| Organização dos resultados
GitHub| Documentação e armazenamento do projeto

---

⚙️ Como a análise foi desenvolvida?

01 — Preparação das vendas

Organização da base, remoção de duplicatas, padronização dos setores e horários e conversão dos valores monetários.

02 — Preparação dos relatos

Organização das informações dos participantes, conversão das datas e horários e seleção dos relatos relacionados a filas, estoque e pagamento.

03 — Cruzamento dos dados

Combinação das informações de vendas e relatos por local e faixa horária. Também foram calculadas as variações percentuais.

04 — Visualização

Construção de mapas de calor para facilitar a identificação de concentrações de vendas e relatos.

---

📊 Principais descobertas

A análise permitiu identificar a Praça de Alimentação, entre 20h e 22h, como o ponto de maior concentração de relatos.

Resultados do ponto crítico

Indicador| Resultado
Local| Praça de Alimentação
Faixa horária| 20h–22h
Quantidade de relatos| 10
Principal motivo| Estoque
Ocorrências de estoque| 4
Quantidade de vendas| 658
Valor vendido| R$ 27.538,66
Variação do valor vendido| -18,5%

🔍 Perguntas investigativas

1. Qual local e horário apresentaram mais relatos?

Praça de Alimentação, entre 20h e 22h, com 10 relatos.

2. Qual foi o principal problema identificado?

Estoque, com 4 ocorrências (40% dos relatos desse ponto).

3. Como se comportaram as vendas nesse período?

O valor vendido foi de R$ 27.538,66, apresentando redução de 18,5% em relação à faixa anterior (18h–20h).

---

📈 Visualizações

Os mapas de calor permitem observar a distribuição das informações por local e faixa horária.

Mapa de calor — Vendas

"Mapa de calor das vendas" (imagens/mapa_vendas.png)

Mapa de calor — Relatos

"Mapa de calor dos relatos" (imagens/mapa_relatos.png)

---

💡 Recomendações

Com base nos resultados encontrados, propomos:

1. Reforçar o planejamento e a reposição de estoque antes do horário de maior movimento.
2. Monitorar os produtos mais vendidos para reduzir possíveis indisponibilidades.
3. Avaliar a capacidade de atendimento e acompanhar as ocorrências de filas e problemas de pagamento.

«Atenção: a redução das vendas e a concentração de relatos foram observadas no mesmo período. Isso não significa, por si só, que os problemas relatados tenham causado a redução.»

📝 Conclusão

O cruzamento dos dados permitiu identificar um período que merece atenção especial da organização do festival: a Praça de Alimentação, entre 20h e 22h.

A análise mostrou uma concentração de relatos relacionados principalmente ao estoque e uma redução no valor vendido em comparação com a faixa horária anterior.

Assim, o estudo demonstra como a análise de dados pode transformar registros aparentemente isolados em informações úteis para compreender problemas e apoiar decisões.

---

👥 Integrantes

- Ismael Viégas Sales 
- Bruna Oliveira de Moraes 
- Danilo José Da Silva Gusmão 
- Davi Esdras Gomes Batista 
- Amadeu Fernandes Da Silva Neto

📁 Acesso aos resultados

Planilha do Google Sheets:https://docs.google.com/spreadsheets/d/1qzC4J5wVIOdvOYcOrfIoWVJYq6i__UbnMH9P8U-D2kY/edit?usp=sharing

Notebook de análise: disponível na pasta "analise/" deste repositório.

---

Desafio 03 — O Mistério do Festival Ilha do Som.

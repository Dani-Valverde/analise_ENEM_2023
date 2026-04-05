# 📊 Análise de Fatores Socioeconômicos e Desempenho no ENEM 2023

## 📌 Objetivo do Projeto

Este projeto tem como objetivo analisar como fatores socioeconômicos influenciam o desempenho dos estudantes no Exame Nacional do Ensino Médio (ENEM), utilizando dados públicos disponibilizados pelo INEP.

A análise busca identificar padrões e desigualdades relacionadas à renda familiar, tipo de escola e escolaridade dos pais, contribuindo para a compreensão de fatores que impactam o desempenho acadêmico.

---

## 📥 Coleta de Dados

Os dados utilizados neste projeto foram extraídos dos microdados do ENEM 2023, disponibilizados publicamente pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP).

* Fonte: INEP (dados públicos)
* Formato: CSV (dados estruturados)
* Método de coleta: download direto no portal oficial

### Principais variáveis utilizadas:

* `NU_NOTA_MT` – Nota de matemática
* `NU_NOTA_REDACAO` – Nota de redação
* `TP_ESCOLA` – Tipo de escola
* `Q006` – Renda familiar
* `Q001` – Escolaridade do pai
* `Q002` – Escolaridade da mãe
* `SG_UF_PROVA` – Estado da prova

---

## 🧱 Modelagem dos Dados

A modelagem foi realizada utilizando Python (Google Colab), com apoio das bibliotecas Pandas, NumPy, Matplotlib e Seaborn.

### Etapas realizadas:

* Seleção das variáveis relevantes
* Remoção de valores ausentes (notas)
* Criação de categorias de desempenho (baixo, médio e alto)
* Mapeamento das variáveis socioeconômicas
* Padronização da escolaridade dos pais
* Criação de faixas de renda familiar
* Clusterização da renda em 4 grupos:

  * Baixa renda (até 2k)
  * Renda média-baixa (2k a 4k)
  * Renda média (4k a 8k)
  * Renda alta (acima de 8k)

Os dados foram posteriormente agregados para facilitar a visualização no Looker Studio.

---

## 📊 Visualização dos Dados

O dashboard foi desenvolvido no Looker Studio, com foco em clareza e interatividade.

### Principais visualizações:

* Mapas de desempenho por região
* Gráficos de impacto da renda no desempenho
* Comparação por tipo de escola
* Relação entre escolaridade dos pais e desempenho

O dashboard permite filtros por região e tipo de escola, possibilitando análise dinâmica dos dados.

---

## 🧠 Conclusões

A análise revelou que o desempenho no ENEM está fortemente associado a fatores socioeconômicos.

### Principais achados:

* Existe uma relação direta entre renda familiar e desempenho
* Estudantes de maior renda apresentam maior proporção de alto desempenho
* Alunos de escolas privadas têm desempenho superior aos de escolas públicas
* A escolaridade dos pais influencia positivamente os resultados dos estudantes
* Há desigualdades regionais no desempenho acadêmico

Esses resultados indicam que o desempenho no ENEM não depende apenas do esforço individual, mas também do contexto socioeconômico dos estudantes.

---

## 🚀 Tecnologias Utilizadas

* Python (Pandas, NumPy, Matplotlib, Seaborn)
* Google Colab
* Google Looker Studio

---

## 🔗 Acesso ao Projeto

* Notebook (EDA): https://colab.research.google.com/drive/1CUZNzc-oMZ4q9L45ziGKklYILceqfP4e?usp=sharing
* Dashboard: https://lookerstudio.google.com/reporting/50f40277-924f-47ff-91cc-2e1a22bd6957

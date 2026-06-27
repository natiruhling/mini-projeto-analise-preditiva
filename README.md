# Mini-Projeto: Análise Preditiva de Custos Médicos

## 📌 Objetivo

Desenvolver uma solução de Análise Preditiva utilizando Python e scikit-learn para prever custos médicos individuais (`charges`) a partir de variáveis demográficas e comportamentais presentes na base de dados `insurance.csv`.

O projeto aplica técnicas de preparação dos dados, regressão linear, árvore de decisão, avaliação por métricas preditivas e comparação entre modelos, simulando um cenário real das áreas de saúde e seguros.

---

## 📂 Estrutura do Projeto

```text
mini_projeto_analise_preditiva/

├── data/
│   └── insurance.csv
│
├── notebooks/
│   └── analise_preditiva_insurance.ipynb
│
├── README.md
└── requirements.txt
```

---

## 🛠️ Tecnologias Utilizadas

* Python 3
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Jupyter Notebook
* VS Code

---

## 📊 Base de Dados

A base utilizada foi `insurance.csv`, contendo informações sobre 1.338 indivíduos e seus respectivos custos médicos.

### Variáveis disponíveis

| Variável | Descrição                      |
| -------- | ------------------------------ |
| age      | Idade do indivíduo             |
| sex      | Sexo                           |
| bmi      | Índice de Massa Corporal (IMC) |
| children | Número de dependentes          |
| smoker   | Hábito de fumar                |
| region   | Região de residência           |
| charges  | Custos médicos individuais     |

---

## 🔧 Preparação dos Dados

As seguintes etapas foram realizadas antes da modelagem:

* Verificação de valores nulos;
* Identificação e remoção de registros duplicados;
* Padronização das colunas `bmi` e `charges` para duas casas decimais;
* Separação entre variáveis preditoras e variável resposta;
* Codificação das variáveis categóricas utilizando `OneHotEncoder`;
* Padronização das variáveis numéricas utilizando `StandardScaler`;
* Utilização de `Pipeline` e `ColumnTransformer` para evitar vazamento de dados (*data leakage*).

---

## 🎯 Variável Resposta

A variável resposta escolhida foi:

```python
charges
```

Essa variável representa os custos médicos individuais e constitui o principal objetivo da previsão realizada neste projeto.

---

## 📈 Variáveis Preditoras

As seguintes variáveis foram utilizadas como preditoras:

```python
age
sex
bmi
children
smoker
region
```

Essas características demográficas e comportamentais podem influenciar diretamente os custos médicos dos indivíduos.

---

## 🔀 Divisão dos Dados

Os dados foram divididos utilizando a proporção:

```text
70% → Treinamento
30% → Teste
```

Foi utilizado:

```python
random_state = 42
```

para garantir a reprodutibilidade dos resultados.

---

## 🤖 Modelos Utilizados

### Regressão Linear

Modelo utilizado para identificar relações lineares entre as variáveis preditoras e os custos médicos.

### Árvore de Decisão para Regressão

Modelo alternativo utilizado para comparação de desempenho, permitindo capturar relações não lineares entre as variáveis.

---

## 📏 Métricas de Avaliação

Os modelos foram avaliados utilizando as seguintes métricas:

### MAE (Mean Absolute Error)

Representa o erro absoluto médio das previsões realizadas pelo modelo.

Quanto menor o valor, melhor o desempenho.

---

### RMSE (Root Mean Squared Error)

Representa a raiz do erro quadrático médio, penalizando erros maiores.

Quanto menor o valor, melhor a qualidade das previsões.

---

### R² (Coeficiente de Determinação)

Indica a capacidade do modelo em explicar a variação dos custos médicos.

Quanto mais próximo de 1, melhor o ajuste do modelo.

---

## 📊 Análise Exploratória

As análises iniciais mostraram que:

* Indivíduos fumantes apresentam custos médicos significativamente maiores;
* Homens possuem custos médios ligeiramente superiores aos das mulheres;
* A região sudeste apresentou os maiores custos médios da base analisada.

A variável `smoker` demonstrou ser a característica com maior impacto sobre os custos médicos individuais.

---

## 🔬 Comparação entre Modelos

Os modelos foram comparados utilizando as métricas:

* MAE
* RMSE
* R²

O modelo com:

* menor MAE;
* menor RMSE;
* maior R²;

foi considerado o mais adequado para o problema proposto.

---

## 🔁 Reprodutibilidade

Para garantir que os resultados possam ser reproduzidos em diferentes execuções e por outros usuários, foi utilizado:

```python
random_state = 42
```

na divisão dos dados e no modelo de Árvore de Decisão.

Essa prática aumenta a confiabilidade e a transparência das análises realizadas.

---

## ⚠️ Limitações do Projeto

Este projeto utiliza uma base de dados relativamente simples, contendo apenas informações demográficas e comportamentais.

Em cenários reais, outras variáveis poderiam aumentar a capacidade preditiva dos modelos, como:

* Histórico clínico;
* Doenças preexistentes;
* Exames laboratoriais;
* Uso de medicamentos;
* Frequência de internações;
* Hábitos de vida adicionais.

---

## ✅ Conclusão

O projeto demonstrou que técnicas de Machine Learning podem ser aplicadas para estimar custos médicos individuais a partir de informações demográficas e comportamentais.

Os resultados obtidos indicam que modelos preditivos podem apoiar análises e tomadas de decisão em contextos de saúde e seguros, auxiliando na identificação de fatores associados ao aumento dos custos médicos e na criação de estratégias mais eficientes de gestão e planejamento.

👩‍💻 Autora
Nathália Rühling Rocha

Projeto criado para estudos em Engenharia de Dados - DEVinHouse Módulo 03.
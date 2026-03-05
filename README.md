# Telecom X — Previsão de Churn com Machine Learning

## 📊 Objetivo do Projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning para prever a evasão de clientes (churn) da empresa Telecom X.

A evasão de clientes é um grande desafio para empresas de telecomunicações, pois a perda de clientes impacta diretamente a receita e o crescimento da empresa. Utilizando técnicas de ciência de dados, buscamos identificar padrões que indiquem quais clientes possuem maior probabilidade de cancelar seus serviços.

---

## 📁 Origem dos Dados

Os dados utilizados neste projeto foram previamente tratados na **primeira parte do desafio Telecom X**, onde foi realizado o processo de ETL (Extração, Transformação e Limpeza dos dados).

O dataset final tratado foi utilizado como base para a construção dos modelos preditivos.

---

## ⚙️ Tecnologias Utilizadas

Este projeto foi desenvolvido utilizando as seguintes ferramentas e bibliotecas:

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

---

## 🔄 Etapas do Projeto

O desenvolvimento deste projeto seguiu as seguintes etapas:

### 1️⃣ Preparação dos Dados
- Importação do dataset tratado
- Verificação de tipos de dados
- Separação entre variáveis explicativas (features) e variável alvo (churn)

### 2️⃣ Pré-processamento
- Separação entre variáveis categóricas e numéricas
- Codificação de variáveis categóricas utilizando OneHotEncoder
- Padronização das variáveis numéricas

### 3️⃣ Separação dos Dados
O dataset foi dividido em:

- **Treino (70%)** — utilizado para treinar os modelos
- **Teste (30%)** — utilizado para avaliar o desempenho dos modelos

Foi utilizada estratificação para manter a proporção de churn entre os conjuntos.

### 4️⃣ Construção dos Modelos

Foram treinados três modelos de Machine Learning:

- Regressão Logística
- Random Forest
- Gradient Boosting

### 5️⃣ Avaliação dos Modelos

Os modelos foram avaliados utilizando métricas como:

- Precision
- Recall
- F1-score
- ROC AUC
- Matriz de Confusão

---

## 📈 Principais Resultados

A análise dos modelos permitiu identificar padrões importantes relacionados ao churn.

Entre os fatores que mais influenciam o cancelamento de clientes destacam-se:

- Tipo de contrato
- Tempo de permanência do cliente (tenure)
- Valor da mensalidade
- Serviços adicionais contratados

Essas variáveis demonstraram forte influência no comportamento de evasão dos clientes.

---

## 🧠 Aplicação dos Resultados

Com base nos modelos preditivos desenvolvidos, a empresa pode:

- Identificar clientes com maior risco de churn
- Criar estratégias de retenção personalizadas
- Oferecer incentivos para contratos de maior duração
- Melhorar a experiência dos clientes com maior probabilidade de evasão

Essas ações podem contribuir significativamente para a redução da taxa de churn.

---

## ▶️ Como Executar o Projeto

1. Abra o notebook `.ipynb` no Google Colab
2. Execute as células sequencialmente
3. Certifique-se de ter instaladas as bibliotecas:
# telecomx-churn-ml
Machine learning project to predict customer churn for Telecom X using Python and Scikit-learn.

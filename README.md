# Detecção de Fraudes em Cartões de Crédito 💳🛡️

Este projeto aplica algoritmos de Aprendizado Supervisionado para identificar transações fraudulentas em cartões de crédito, utilizando um conjunto de dados real e altamente desbalanceado.

## 📌 Visão Geral do Projeto
O objetivo é construir um modelo de classificação capaz de prever se uma transação é legítima ou fraudulenta. O desafio principal reside na natureza dos dados: as fraudes representam apenas **0,172%** do total de transações, exigindo técnicas específicas para lidar com o desbalanceamento de classes.

## 📊 Entendimento dos Dados
* **Fonte:** [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud/data).
* **Transações:** 284.807 (com 492 fraudes).
* **Features:**
    * `Time`: Segundos decorridos entre a transação atual e a primeira do dataset.
    * `V1 - V28`: Atributos resultantes de uma transformação PCA (para proteção de privacidade).
    * `Amount`: Valor da transação.
    * `Class`: Target (1 para fraude, 0 para legítima).

## 🛠️ Tecnologias e Ferramentas
* **Linguagem:** Python
* **Bibliotecas:** * Manipulação de Dados: `Pandas`, `Numpy`
    * Visualização: `Matplotlib`, `Seaborn`
    * Machine Learning: `Scikit-Learn`
* **Algoritmos Utilizados:**
    * Random Forest
    * Gradient Boosting
    * Regressão Logística
    * Naive Bayes (Gaussian)
    * Redes Neurais (MLP)
    * SVM (Support Vector Machines)

## 🚀 Metodologia
1.  **Análise Exploratória:** Verificação de dados nulos e análise do desbalanceamento de classes.
2.  **Pré-processamento:** Escalonamento de atributos como `Amount`(StandardScaler).
3.  **Divisão de Dados:** Separação entre conjuntos de treino e validação.
4.  **Treinamento:** Avaliação comparativa de múltiplos modelos de classificação.
5.  **Avaliação:** Foco em métricas como **Recall** , fundamental para problemas de detecção de fraude onde o custo de falsos negativos é alto.

## 📈 Resultados obtidos
No teste final de validação no "mundo real", o modelo principal apresentou:
* **Recall de 92%:** De 98 transações fraudulentas, 91 foram identificadas corretamente.
* **Precisão:** O modelo gerou 2.761 alarmes, sendo 2.670 falsos positivos (transações legítimas marcadas como suspeitas) e 91 verdadeiros positivos.
* **Acurácia:** Extremamente alta devido à predominância de transações legítimas, reforçando que o Recall é a métrica mais importante neste cenário.

## 📚 Referências
* Le Borgne, Y.-A., Siblini, W., Lebichot, B., & Bontempi, G. (2022). *Reproducible Machine Learning for Credit Card Fraud Detection - Practical Handbook*.
* Dataset coletado pela Worldline e o Machine Learning Group (MLG) da ULB.

---
Desenvolvido como parte do trabalho de Aprendizado Supervisionado.

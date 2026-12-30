# 🔎 FraudLens | Credit Card Fraud Detection

**Identificar fraudes exige equilíbrio entre reconhecer operações suspeitas e evitar que transações legítimas sejam classificadas incorretamente.**

O FraudLens é um projeto de Machine Learning voltado à detecção de fraudes em cartões de crédito. O trabalho envolve análise de dados, treinamento de algoritmos de classificação, comparação de métricas e interpretação dos resultados.

## 🎯 O desafio

As transações fraudulentas representam uma parcela muito pequena das operações financeiras. Esse desequilíbrio entre as classes dificulta sua identificação e pode levar modelos a apresentar bons índices gerais sem reconhecer adequadamente as fraudes.

O desafio foi desenvolver modelos capazes de identificar essas operações, considerando tanto os casos detectados quanto os falsos positivos.

## 📊 Conhecendo os dados

Foi utilizado o conjunto de dados público **Credit Card Fraud Detection**, disponibilizado no Kaggle.

A base reúne transações realizadas com cartões de crédito e inclui variáveis numéricas transformadas por PCA.

- `Class = 0`: transação normal.
- `Class = 1`: transação fraudulenta.

Após a remoção de registros duplicados, foram mantidas **283.726 transações**, sendo apenas **473 fraudulentas**.

### Distribuição das transações

![Distribuição das transações](images/distribuicao_transacoes.png)

## ⚙️ Desenvolvimento

O processo foi dividido em etapas de preparação, modelagem e avaliação:

1. Análise exploratória dos dados.
2. Identificação e remoção de duplicatas.
3. Transformação logarítmica da variável `Amount`.
4. Divisão dos dados em treinamento e teste, preservando a proporção entre as classes.
5. Padronização das variáveis.
6. Treinamento e comparação dos algoritmos.
7. Avaliação com diferentes limiares de classificação.
8. Análise de interpretabilidade com SHAP.
9. Construção de Pipeline para padronização e treinamento.
10. Otimização de hiperparâmetros com GridSearchCV.

## 🤖 Modelos desenvolvidos

Foram utilizados três algoritmos de classificação:

- **Regressão Logística:** modelo de referência para classificação.
- **Random Forest:** conjunto de árvores de decisão capaz de identificar relações complexas entre as variáveis.
- **XGBoost:** algoritmo baseado em árvores, com treinamento sequencial para aprimorar as previsões.

## 📈 Avaliação dos resultados

O desempenho foi analisado por meio de Precision, Recall, F1-score e ROC-AUC. Essas métricas permitem observar diferentes aspectos da classificação, especialmente relevantes diante do desequilíbrio entre as classes.

### Comparação dos modelos

Resultados obtidos com o limiar padrão de classificação de 0,5:

| Modelo | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|
| Regressão Logística | 0.0554 | 0.8737 | 0.1042 | 0.9625 |
| Random Forest | 0.9710 | 0.7053 | 0.8171 | 0.9246 |
| XGBoost | 0.8085 | 0.8000 | 0.8042 | 0.9687 |

### Matrizes de confusão

As matrizes apresentam os acertos e erros de classificação, permitindo visualizar fraudes não identificadas e transações legítimas sinalizadas incorretamente.

![Matrizes de confusão dos modelos](images/matrizes_confusao.png)

### Curvas ROC e Precision-Recall

As curvas ampliam a análise do desempenho em diferentes limiares. A ROC representa a capacidade de distinção entre as classes, enquanto a Precision-Recall evidencia a relação entre precisão e identificação de fraudes.

Também foi calculado o Average Precision (AP) para resumir o desempenho da curva Precision-Recall.

![Curvas ROC e Precision-Recall](images/curva_ROC.png)

### 🎚️ Otimização do limiar de classificação

Foram testados diferentes limiares para avaliar seu impacto nas previsões.

Entre as combinações analisadas, o **Random Forest com limiar de 0,3** apresentou o maior F1-score:

- **Precision:** 0.9459
- **Recall:** 0.7368
- **F1-score:** 0.8284

A alteração do limiar modificou o equilíbrio entre fraudes identificadas e falsos positivos, demonstrando a importância de considerar o objetivo da classificação.

## 🔧 Pipeline e otimização de hiperparâmetros

Foi desenvolvido um Pipeline com `StandardScaler` e Random Forest, reunindo a padronização e o treinamento em um único fluxo.

Na sequência, o `GridSearchCV` foi utilizado para testar combinações de hiperparâmetros, com Recall como critério de seleção e validação cruzada em três divisões.

A configuração selecionada foi:

- **max_depth:** 10
- **n_estimators:** 50
- **Recall médio na validação cruzada:** 0.6908

### Avaliação do modelo otimizado

O modelo resultante foi avaliado no conjunto de teste:

| Métrica | Resultado |
|---|---:|
| Precision | 0.8889 |
| Recall | 0.6737 |
| F1-score | 0.7665 |
| Accuracy | 0.9993 |

![Matriz de confusão do Random Forest otimizado](images/random_forest_otimizado.png)

Apesar da otimização, o modelo não superou o F1-score do Random Forest original no conjunto de teste. Isso demonstra que a busca por hiperparâmetros não garante melhorias em todas as métricas.

## 🔬 Interpretabilidade com SHAP

Para investigar a influência das variáveis nas previsões, foi utilizada a biblioteca **SHAP** no modelo Random Forest.

A análise de importância média destacou V12, V14, V3, V4 e V11 como as variáveis de maior contribuição.

![Importância das variáveis com SHAP](images/variaveis_shap.png)

Como V1 a V28 passaram por transformação PCA, não é possível atribuir a elas uma interpretação direta de suas características originais.

## 💡 Conclusões

O FraudLens permitiu explorar diferentes abordagens para a detecção de fraudes, evidenciando que o desempenho dos modelos depende das métricas e dos critérios utilizados na avaliação.

O Random Forest apresentou o melhor F1-score entre as combinações testadas, alcançando **0.8284 com limiar de 0,3**. O XGBoost obteve o maior ROC-AUC no limiar padrão, enquanto a Regressão Logística apresentou maior Recall, acompanhado de muitos falsos positivos.

A análise também mostrou que a otimização de hiperparâmetros não resultou em melhora no conjunto de teste. Já o SHAP contribuiu para compreender quais variáveis tiveram maior influência nas previsões.

O projeto reuniu etapas fundamentais de Ciência de Dados, desde a preparação dos dados até a modelagem, avaliação, otimização e interpretabilidade.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- SHAP

## 🚀 Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/mayborgws/fraud-lens.git
   ```

2. Acesse a pasta:

   ```bash
   cd fraud-lens
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Abra o notebook `notebooks/deteccao_fraudes_cartao_credito.ipynb` no Jupyter Notebook ou Google Colab e execute as células.

O conjunto de dados é carregado diretamente de uma fonte pública durante a execução, sem necessidade de armazená-lo no repositório.

---

**Desenvolvido por Mayara Borges**  
Projeto de Ciência de Dados e Machine Learning.
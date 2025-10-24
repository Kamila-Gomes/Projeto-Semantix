# Projeto-Semantix
Ciência de dados - Projeto Parceria Semantix
# Predição de Inadimplência de Cartões de Crédito

## Introdução

Este projeto tem como objetivo prever a inadimplência de clientes de cartões de crédito utilizando técnicas de aprendizado de máquina. Com o aumento do número de clientes inadimplentes, é crucial para as instituições financeiras prever quais clientes podem não pagar suas faturas no prazo, a fim de mitigar riscos financeiros.

Utilizamos o **dataset UCI Credit Card**, que contém informações sobre transações e características dos clientes, como limite de crédito, histórico de pagamentos, idade, estado civil e outros fatores financeiros. O modelo desenvolvido busca identificar padrões nesses dados e prever a inadimplência.

## Objetivo do Projeto

O principal objetivo deste projeto é:

- **Prever a inadimplência de clientes de cartões de crédito** (1: inadimplente, 0: não inadimplente) usando algoritmos de aprendizado de máquina, como **Regressão Logística**, **Random Forest** e **SVM (Support Vector Machine)**.
- Comparar o desempenho desses modelos utilizando métricas como **Acurácia**, **AUC ROC**, **Recall** e **F1-Score**.
- Explorar técnicas como **SMOTE** para balanceamento de classes e **Otimização de Hiperparâmetros** para melhorar a performance dos modelos.

## Funcionalidades

- **Pré-processamento de Dados**: Limpeza e normalização das variáveis, remoção de valores ausentes e transformação de variáveis categóricas.
- **Visualização de Dados**: Análise exploratória com gráficos como boxplot e heatmap, para entender a distribuição e a correlação das variáveis.
- **Modelagem e Avaliação**: Criação de modelos de aprendizado de máquina para prever a inadimplência e avaliação com métricas de performance (Acurácia, AUC ROC, Recall, F1-Score).
- **Otimização de Modelos**: Uso de técnicas como **GridSearchCV** e **RandomizedSearchCV** para otimizar hiperparâmetros.
- **Análise de Impacto das Variáveis**: Identificação das variáveis mais importantes para a previsão de inadimplência, com base no modelo de **Random Forest**.
- **Matriz de Confusão**: Análise do desempenho dos modelos na classificação dos clientes.
- **Análise de Desempenho por Segmento**: Análise do desempenho do modelo para diferentes segmentos de clientes (ex.: por sexo ou faixa etária).
- **Otimização com SMOTE**: Aplicação de técnicas de **oversampling** para balanceamento da base de dados.

## Tecnologias Utilizadas

- **Python 3.x**
  
### **Bibliotecas:**

- **pandas**: para manipulação de dados
- **numpy**: para operações matemáticas e álgebra linear
- **matplotlib** e **seaborn**: para visualização de dados
- **scikit-learn**: para aprendizado de máquina, incluindo modelos como Regressão Logística, Random Forest e SVM
- **imbalanced-learn**: para técnicas de balanceamento de classes, como SMOTE (Synthetic Minority Over-sampling Technique)
- **joblib**: para salvar modelos otimizados e exportar métricas
- **scipy**: para estatísticas e distribuições
  
## Requisitos

 -pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib

Como Executar o Projeto:

Clone este repositório:

 -git clone https://github.com/seu-usuario/projeto-inadimplencia.git


Navegue até o diretório do projeto:

 -cd projeto-inadimplencia


Instale os requisitos:

 -pip install -r requirements.txt


Execute o script de análise:

 -python main.py

 👉 Este projeto foi desenvolvido por Kamila Gomes
, conecte-se comigo! <a href="https://www.linkedin.com/in/kamila-gomes-b2a3b4333/" target="_blank"><img width="24" alt="LinkedIn logo initials" src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/ca/LinkedIn_logo_initials.png/64px-LinkedIn_logo_initials.png"></a>

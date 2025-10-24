# Documentação do Projeto: Predição de Inadimplência de Cartões de Crédito

## 1. Coleta de Dados

O conjunto de dados utilizado neste projeto é o **UCI Credit Card Dataset**, que foi coletado pela Universidade de Ciência e Tecnologia de Taiwan (NTU). Ele contém informações de transações de clientes de cartões de crédito, incluindo variáveis como:

- **LIMIT_BAL**: Limite de crédito do cliente
- **SEX**: Sexo do cliente
- **EDUCATION**: Nível educacional
- **MARRIAGE**: Estado civil
- **AGE**: Idade do cliente
- **PAY_0 a PAY_6**: Histórico de pagamentos
- **BILL_AMT1 a BILL_AMT6**: Valores das faturas do cartão
- **PAY_AMT1 a PAY_AMT6**: Pagamentos realizados

A variável alvo é **default.payment.next.month**, onde **1** indica que o cliente será inadimplente no mês seguinte e **0** indica que ele pagará as faturas.

## 2. Modelagem

### 2.1 Pré-processamento

Antes de iniciar a modelagem, realizamos as seguintes etapas de pré-processamento:

- **Tratamento de valores nulos**: Verificamos se há valores ausentes e realizamos a imputação.
- **Normalização dos dados**: Aplicamos o **StandardScaler** para normalizar as variáveis numéricas.
- **Balanceamento das classes**: Utilizamos o **SMOTE** (Synthetic Minority Over-sampling Technique) para balancear as classes desbalanceadas.

### 2.2 Modelos Utilizados

Para este problema de classificação binária, treinamos três modelos diferentes:

1. **Regressão Logística**: Um modelo simples, eficaz em problemas lineares.
2. **Random Forest**: Um modelo de aprendizado de ensemble, ideal para capturar padrões não-lineares.
3. **SVM**: Um modelo robusto, com bom desempenho em classificações de alta dimensionalidade.

### 2.3 Avaliação dos Modelos

Cada modelo foi avaliado utilizando as seguintes métricas:

- **Acurácia**
- **AUC ROC**
- **Recall**
- **F1-Score**

Comparamos os resultados de todos os modelos para determinar o melhor desempenho.

## 3. Conclusões

Após a análise dos resultados, concluímos que o **Random Forest** foi o modelo com melhor desempenho, especialmente em termos de **AUC ROC** e **Recall**, o que indica sua eficácia em prever inadimplentes corretamente.

O modelo **Random Forest** foi, portanto, o escolhido para a implementação final, e suas métricas de desempenho podem ser observadas na visualização fornecida.

A visualização final com a comparação de todos os modelos está disponível no repositório.

---

**Desenvolvedor**: Kamila Gomes  
[LinkedIn](https://www.linkedin.com/in/kamila-gomes-b2a3b4333)


import matplotlib.pyplot as plt
import seaborn as sns

# Exemplo de dados de AUC ROC para três modelos
model_names = ['Regressão Logística', 'Random Forest', 'SVM']
auc_values = [0.80, 0.90, 0.85]

plt.figure(figsize=(10,6))
sns.barplot(x=model_names, y=auc_values, palette="Blues_d")
plt.title('Comparação de AUC ROC dos Modelos')
plt.ylabel('AUC ROC')
plt.xlabel('Modelos')
plt.tight_layout()
plt.savefig('projeto/visualizacao/resultados_modelos.png')
plt.show()

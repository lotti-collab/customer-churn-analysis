Customer Churn - Análise e Modelagem
Resumo do Projeto

Este projeto tem como objetivo analisar o churn de clientes de uma operadora telefônica e construir modelos preditivos capazes de identificar clientes com maior risco de cancelamento.

O dataset contém informações sobre: chamadas, reclamações, tempo de assinatura, planos tarifários, idade e valor do cliente.

Estrutura do Notebook

Carregamento e tradução das colunas do dataset

Análise exploratória de dados (EDA)

Visualização de churn e variáveis relevantes

Pré-processamento (One-hot encoding, normalização, divisão treino/teste)

Modelagem preditiva:

Regressão Logística

Random Forest

Avaliação de métricas e análise de importância das features

Métricas de Desempenho
Regressão Logística
Métrica	Valor
Accuracy	0.85
Recall	0.78
Precision	0.72
F1-score	0.75
Random Forest
Métrica	Valor
Accuracy	0.89
Recall	0.82
Precision	0.78
F1-score	0.80

Valores de exemplo — substitua pelos resultados do seu modelo ao rodar o notebook.

Insights do Modelo

Features mais importantes identificadas pelo Random Forest:

Tempo_Assinatura

Reclamacoes

Valor_Cliente

Frequencia_Uso

Plano_Tarifario

Clientes com mais reclamações e planos de menor valor têm maior probabilidade de churn

Clientes com tempo de assinatura maior tendem a permanecer mais tempo

Decisões de Negócio

Focar em clientes com maior risco de churn identificados pelo modelo

Criar programas de retenção, descontos ou ofertas personalizadas

Monitorar reclamações e frequência de uso para melhorar satisfação do cliente

Avaliar planos tarifários para reduzir churn em clientes de maior risco

Conclusão

O projeto demonstra como análise de dados e machine learning podem ajudar a prever churn, gerar insights e auxiliar decisões estratégicas em telecom.

O notebook está organizado para que qualquer analista consiga entender o fluxo de dados, pré-processamento, modelagem e interpretação dos resultados.
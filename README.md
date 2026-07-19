# 🎯 Projeto de Machine Learning: Previsão de Churn (E-commerce)

## 📌 Visão Geral
Este projeto aplica técnicas de Ciência de Dados e Machine Learning para prever o cancelamento de clientes (*Churn*) em uma plataforma de e-commerce. O objetivo é identificar os perfis de maior risco e descobrir a causa raiz do abandono, permitindo ações proativas de retenção.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Decision Tree, KNN)
* **Balanceamento de Dados:** Imbalanced-Learn (SMOTE)

## ⚙️ Etapas do Pipeline de Dados
1. **Análise Exploratória e Limpeza:** Tratamento de valores nulos (substituição por mediana) e remoção de duplicatas.
2. **Tratamento de Outliers:** Aplicação da técnica de *Clipping* (Limites de Tukey) para a variável `CashbackAmount`.
3. **Engenharia de Recursos (Feature Engineering):** Transformação de variáveis categóricas em numéricas via One-Hot Encoding (`pd.get_dummies`).
4. **Balanceamento de Classes:** Uso do algoritmo **SMOTE** aplicado *exclusivamente* aos dados de treino para contornar o desbalanceamento do alvo, evitando rigorosamente o vazamento de dados (*Data Leakage*).
5. **Escalonamento:** Aplicação do `StandardScaler` focado na otimização da métrica de distância do algoritmo KNN.

## 🤖 Modelagem e Resultados
Foram treinados dois algoritmos principais, submetidos a testes de hiperparâmetros para validação de generalização:
* **KNN (K-Nearest Neighbors):** Apresentou claros sinais de *overfitting* em configurações de K baixo (ex: K=3), com queda de performance superior a 10% entre os conjuntos de treino e teste.
* **Decision Tree (Árvore de Decisão):** O modelo com profundidade `Ilimitada` gerou *overfitting* clássico (Acurácia de Treino 1.0000 / 100%). O modelo ajustado com `max_depth=5` foi eleito o campeão por seu excelente equilíbrio matemático e capacidade de generalização no mundo real.
  * **Acurácia Treino:** 85.46%
  * **Acurácia Teste:** 83.30%

## 📈 Conclusões de Negócios (Análise de Causa Raiz)
A extração da importância das variáveis (*Feature Importance*) gerada pela Árvore campeã revelou que a variável **`Tenure` (Tempo de permanência do cliente na base)** é, de longe, o fator mais impactante para o cancelamento, esmagando fatores puramente financeiros como o valor do cashback ou a categoria de compra preferida.
    
**Recomendação Estratégica:** A equipe de Retenção deve redirecionar suas ações corretivas. Em vez de focar apenas no ticket médio, as campanhas preventivas devem ser desenhadas com base em faixas críticas do tempo de contrato do cliente (ex: criar alavancas de engajamento específicas para usuários nos primeiros meses de uso ou em momento de renovação anual).
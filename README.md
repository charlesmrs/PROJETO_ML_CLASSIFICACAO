# 🎯 Projeto de Machine Learning: Previsão de Churn (E-commerce)

## 📌 Resumo Executivo e Problema de Negócio
Um aplicativo de vendas de E-commerce precisa prever quais clientes estão prestes a abandonar a plataforma (Churn = 1) para oferecer cupons preventivos de retenção. O desafio de negócio principal é mitigar a evasão de clientes, equilibrando os custos dos Falsos Positivos e Falsos Negativos. 
**Insights da Análise Exploratória (EDA):** A análise revelou um forte desbalanceamento na base (83% dos clientes retidos vs. 17% de churn), o que guiou a necessidade de balanceamento sintético. Além disso, identificamos outliers financeiros que demandaram tratamento via *clipping* para não enviesar os algoritmos baseados em distância.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python
* **Bibliotecas:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, Imbalanced-Learn (SMOTE)

## ⚙️ Etapas do Pipeline de Dados
1. **Análise Exploratória e Limpeza:** Tratamento de valores nulos (substituição por mediana) e remoção de duplicatas (excluindo a contaminação via `CustomerID`).
2. **Tratamento de Outliers:** Aplicação da técnica de *Clipping* (Limites de Tukey) para a variável `CashbackAmount`.
3. **Engenharia de Recursos (Feature Engineering):** Criação da variável calculada obrigatória `cashback_por_pedido = CashbackAmount / OrderCount` para mensurar o retorno médio por transação. Transformação de variáveis categóricas em numéricas via One-Hot Encoding (`pd.get_dummies`).
4. **Balanceamento de Classes:** Uso do algoritmo **SMOTE** aplicado *exclusivamente* aos dados de treino para contornar o desbalanceamento do alvo, evitando rigorosamente o vazamento de dados (*Data Leakage*).
5. **Escalonamento Seguro:** Aplicação do `StandardScaler` focado na otimização da métrica de distância do algoritmo KNN. A Árvore de Decisão utilizou a base não escalonada, por realizar cortes monotônicos.

## 🤖 Modelagem e Validação
Foram treinados dois algoritmos principais, submetidos a testes de hiperparâmetros para diagnosticar e combater o overfitting:
* **Decision Tree (Árvore de Decisão):** O modelo com profundidade `Ilimitada` gerou *overfitting* clássico (Acurácia de Treino 100%). O modelo ajustado e podado com `max_depth=5` apresentou excelente equilíbrio matemático (Acurácia Treino: 85.46% / Teste: 83.30%).
* **KNN (K-Nearest Neighbors):** Variação do parâmetro `n_neighbors`. O modelo com **K=3** apresentou a maior acurácia no teste (88.57%), embora com um distanciamento em relação ao treino (98.42%).

## 📈 Veredito de Negócios e Matriz de Confusão
Para o setor de varejo (E-commerce), o Custo de Aquisição de Clientes (CAC) é muito alto. Portanto, o impacto financeiro de um **Falso Negativo (classificar o cliente como "Fiel", não enviar uma oferta de retenção, e ele cancelar definitivamente)** gera um prejuízo muito mais grave do que o **Falso Positivo (gastar margem enviando um cupom para quem já iria continuar comprando)**.
 
Ao analisar o desempenho no conjunto de Teste:
* A **Árvore (max_depth=5)** obteve recall de 65% na classe Churn.
* O **KNN (K=3)** obteve recall de 83% na classe Churn.

**Recomendação Estratégica à Diretoria:**
Apesar da Árvore de Decisão apresentar um menor indício de *overfitting* estatístico no gap de acurácia, o **KNN (K=3)** é o modelo campeão a ser colocado em produção. Ao rastrear e identificar corretamente 83% dos clientes prestes a cancelar (contra apenas 65% da árvore), o KNN ataca diretamente a dor financeira do negócio. O custo de absorver eventuais alarmes falsos é plenamente justificado pela alta taxa de salvamento (Recall) de clientes em risco.

**Análise de Causa Raiz:** A extração da importância das variáveis da árvore revelou que a variável `Tenure` (Tempo de permanência do cliente na base) é o fator mais impactante para o cancelamento. As campanhas de retenção preventivas geradas pelas predições do KNN devem focar não apenas em ticket médio financeiro, mas em alavancas de engajamento direcionadas precocemente pelo tempo de ciclo de vida do usuário na plataforma.

## 📖 Dicionário de Dados Atualizado
* `Tenure`: Tempo de permanência do cliente na plataforma.
* `CashbackAmount`: Valor total de cashback acumulado pelo cliente.
* `OrderCount`: Número total de pedidos realizados.
* **`cashback_por_pedido` (NOVA):** Variável calculada (`CashbackAmount / OrderCount`) que indica a média de cashback de retorno financeiro por transação do usuário.
* `Churn` (Alvo): Indica se o cliente abandonou a plataforma (1 = Sim, 0 = Não).
*(... As demais variáveis originais de perfil e comportamento mantiveram sua integridade e significado no dataset).*


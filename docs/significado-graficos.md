# Entendendo os Gráficos da Análise Exploratória (EDA)

Na **Fase 1 (Item 1.2)** do notebook preditivo de Churn, foram gerados três gráficos fundamentais para compreender o comportamento da base de dados antes de alimentar os modelos de Machine Learning.

Abaixo está o detalhamento teórico e prático do que cada um desses gráficos descreve:

---

### Gráfico 1: Desbalanceamento da Variável Alvo (`Churn`)

* **Tipo**: Gráfico de Barras (*Count Plot*).
* **O que descreve**: Este gráfico quantifica quantos registros pertencem a cada classe da nossa variável preditora principal (alvo):
  - **`0` (Classe Majoritária - Não Churn)**: Clientes ativos que continuaram utilizando a plataforma (cerca de **83,2%** ou 4.682 clientes).
  - **`1` (Classe Minoritária - Churn)**: Clientes que cancelaram ou abandonaram a plataforma (cerca de **16,8%** ou 948 clientes).
* **Por que é crucial para o projeto**: 
  - Demonstra visualmente que o conjunto de dados é **altamente desbalanceado**.
  - Modelos de Machine Learning expostos a conjuntos desbalanceados tendem a se inclinar para a classe majoritária, apresentando falsas métricas de alta acurácia, mas sendo incapazes de prever a classe de real interesse (`Churn = 1`).
  - Justifica estatisticamente a aplicação de uma técnica de balanceamento (como **SMOTE**) no conjunto de treino durante a Fase 4.

---

### Gráfico 2: Distribuição de `CashbackAmount`

* **Tipo**: Histograma com curva KDE (*Kernel Density Estimate*).
* **O que descreve**: Representa a distribuição de frequência dos valores acumulados de cashback recebidos pelos clientes:
  - O **eixo X** representa os valores monetários de cashback (de R$ 0,00 a mais de R$ 300,00).
  - O **eixo Y** mostra a quantidade de clientes que receberam aquele intervalo de cashback.
  - A **curva KDE** (linha suave contínua) ilustra a densidade de probabilidade.
  - O formato do gráfico revela uma concentração massiva de clientes na faixa central entre **R$ 140,00 e R$ 200,00**, com uma assimetria à direita (cauda longa indicando poucos clientes recebendo valores atipicamente altos).
* **Por que é crucial para o projeto**:
  - Evidencia a diferença de **grandezas e escalas** entre as features do dataset. `CashbackAmount` varia nas centenas, enquanto variáveis como `SatisfactionScore` variam de 1 a 5.
  - Modelos baseados em distâncias geométricas (como o **KNN**) são distorcidos por colunas com escalas maiores se não houver padronização.
  - Justifica a necessidade do uso do **StandardScaler** exclusivamente nas variáveis contínuas enviadas ao KNN na Fase 4.

---

### Gráfico 3: Mapa de Calor de Correlação de Pearson

* **Tipo**: Mapa de Calor (*Heatmap*).
* **O que descreve**: Mostra a intensidade e o sentido do relacionamento linear entre as variáveis numéricas do conjunto de dados (com coeficientes variando de **-1** a **+1**):
  - **Próximo a +1 (Tons Quentes/Vermelhos)**: Correlação positiva forte (quando uma variável sobe, a outra também sobe).
  - **Próximo a -1 (Tons Frios/Azuis)**: Correlação negativa forte (quando uma variável sobe, a outra desce).
  - **Próximo a 0 (Tons Neutros/Claros)**: Relação linear fraca ou nula.
  - *Observação*: A coluna `CustomerID` foi removida da correlação, pois é um identificador sequencial irrelevante para análises estatísticas.
* **Por que é crucial para o projeto**:
  - **Multicolinearidade**: Permite identificar se existem duas variáveis muito correlacionadas que trazem a mesma informação de forma redundante.
  - **Insights de Negócio**: Ajuda a identificar os fatores que possuem correlação preliminar com a evasão. Variáveis como `Complain` (reclamações) costumam mostrar correlação positiva com o `Churn`, ao passo que `Tenure` (tempo de retenção) mostra correlação negativa.

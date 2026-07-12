# Tratamento de Outliers (Valores Discrepantes)

Na **Fase 2 (Item 2.4)** do notebook preditivo de Churn, foi realizado o diagnóstico e tratamento de valores atípicos (*outliers*). A abordagem adotada e as razões teóricas são detalhadas abaixo:

---

### 1. Identificação e Diagnóstico dos Outliers

Os outliers foram detectados por meio de análise descritiva e visualizada graficamente usando **Boxplots**.
As duas variáveis que apresentaram os outliers mais severos foram:
* **`WarehouseToHome`** (Distância do depósito à casa do cliente): Apresentava valores extremos de até **127 km**, enquanto 75% da base se concentrava abaixo de 24 km.
* **`DaySinceLastOrder`** (Dias desde o último pedido): Apresentava valores extremos de até **46 dias**, enquanto 75% da base se concentrava em até 7 dias.

---

### 2. A Técnica Aplicada: Clipping (Capping)

Adotou-se o **Clipping no percentil 99** em vez da exclusão de registros:
* **Mecanismo**: Todos os valores acima do percentil 99 de cada variável foram substituídos (limitados) pelo próprio valor do percentil 99.
  - O teto de `WarehouseToHome` foi limitado em **37 km**.
  - O teto de `DaySinceLastOrder` foi limitado em **16 dias**.
* **Vantagem**: A exclusão direta das linhas com outliers resultaria em perda de amostras úteis do dataset. O clipping é uma abordagem conservadora que **preserva o tamanho do conjunto de dados** intacto (5.074 linhas após remoção de duplicados) enquanto remove o viés das caudas longas da distribuição.

---

### 3. Impacto nos Modelos: Nota Pedagógica

A sensibilidade a outliers varia drasticamente dependendo do algoritmo de aprendizado de máquina escolhido:

#### A. KNN (K-Nearest Neighbors) — Altamente Sensível
* **O Problema**: O KNN classifica instâncias calculando a distância física (normalmente Euclidiana) entre pontos em um espaço n-dimensional.
* **Impacto do Outlier**: Um valor extremo não tratado (ex: `127 km`) expande artificialmente a escala geométrica dessa dimensão. Isso faz com que a variável de escala maior domine completamente o cálculo de distância, ofuscando a influência de outras variáveis igualmente importantes (como pontuação de satisfação ou reclamações) e distorcendo a definição de "vizinhos mais próximos".

#### B. Árvore de Decisão — Totalmente Robusta
* **O Funcionamento**: A árvore constrói nós de decisão por meio de regras de partição simples baseadas em limites ordenados (ex: `Feature <= Limiar`).
* **Impacto do Outlier**: Como o algoritmo realiza cortes de partição sequenciais (corte monotônico), a distância exata das instâncias em relação ao ponto de corte não altera o resultado da ramificação (seja o valor 38 ou 127, ambos cairão do mesmo lado da ramificação caso o corte seja `<= 37`). Por isso, a árvore ignora a magnitude de valores extremos, sendo imune a outliers.

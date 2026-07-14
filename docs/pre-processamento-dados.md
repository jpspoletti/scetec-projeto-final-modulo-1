# Fase 4: Separação, Balanceamento e Escalonamento Seguro

A Fase 4 do pipeline preditivo de Churn aborda a preparação técnica das variáveis para os algoritmos de Machine Learning. Ela engloba a codificação de categorias, divisão estratificada de dados, balanceamento de classes e normalização de escalas.

Abaixo está o detalhamento teórico de cada etapa e seus respectivos cuidados técnicos:

---

### 1. Codificação de Variáveis Categóricas (Encoding)

Os algoritmos de aprendizado de máquina necessitam de entradas puramente numéricas para realizar cálculos matemáticos.
* **Técnica adotada**: **One-Hot Encoding** (Codificação One-Hot) para as colunas categóricas (`PreferredLoginDevice`, `PreferredPaymentMode`, `Gender`, `PreferedOrderCat` e `MaritalStatus`).
* **Como funciona**: Para cada categoria distinta de uma coluna de texto, é criada uma nova coluna binária (0 ou 1). Isso evita atribuir uma ordem de importância artificial que ocorreria caso usássemos números crescentes (como 1, 2, 3) para categorias sem hierarquia.
* **Limpeza**: A coluna `CustomerID` é descartada nesta fase, por ser apenas um identificador de banco de dados sem poder preditivo.

---

### 2. Divisão Estratificada (Train/Test Split)

A base de dados será dividida em duas partes distintas:
* **Conjunto de Treino (80%)**: Utilizado para o ajuste de pesos e treinamento dos parâmetros dos modelos.
* **Conjunto de Teste (20%)**: Reservado e mantido totalmente isolado. Servirá como simulação de novos dados de produção para medir a capacidade real de generalização dos modelos.
* **Estratificação (`stratify=y`)**: Crucial para manter a proporção da variável alvo. Se a base de dados original possui ~16,8% de casos de Churn, a estratificação força que tanto os dados de treino quanto os de teste contenham exatamente essa proporção de 16,8%, prevenindo partições sem exemplos da classe positiva.

---

### 3. Balanceamento de Classes (SMOTE)

* **O Problema**: A classe alvo (`Churn = 1`) é minoritária. Um modelo treinado em dados desbalanceados aprenderá muito a prever a classe majoritária (`Churn = 0`) e falhará gravemente em detectar o churn de fato.
* **A Técnica**: **SMOTE** (Synthetic Minority Over-sampling Technique). Ela cria instâncias sintéticas (artificiais) da classe minoritária com base na vizinhança geométrica de exemplos existentes de Churn.
* **Regra de Ouro (Prevenção de Data Leakage)**: O SMOTE deve ser aplicado **estritamente nos dados de Treino**. Se aplicado antes do split (no conjunto completo), informações dos dados de teste vazarão para os dados de treino através dos vizinhos sintéticos gerados, mascarando o desempenho e gerando um otimismo falso nas métricas de validação.

---

### 4. Escalonamento Seguro (Normalização)

A necessidade de escalonar os dados difere de acordo com a matemática de cada algoritmo:

#### A. Para o KNN (K-Nearest Neighbors) — Obrigatório
* O KNN calcula a distância Euclidiana entre pontos no espaço de variáveis. Variáveis com grandes magnitudes (ex: `CashbackAmount` que chega a centenas) dominariam o cálculo de distância sobre variáveis com magnitudes pequenas (ex: `SatisfactionScore` que vai de 1 a 5).
* **Solução**: Uso do **`StandardScaler`** para normalizar as variáveis contínuas (média = 0, desvio padrão = 1).
* **Segurança**: Faz-se o `fit_transform` apenas no treino balanceado para aprender os parâmetros de média/desvio e aplica-se apenas `transform` no teste, evitando vazamento de parâmetros de escala do teste para o treino.

#### B. Para a Árvore de Decisão — Dispensável
* As árvores de decisão segmentam os dados fazendo cortes ordenados em features isoladas (ex: `Feature <= Limiar`). 
* Como as partições dependem apenas da ordenação dos valores e não de distâncias geométricas ou escalas multidimensionais, o algoritmo é imune à diferença de escala entre colunas. Portanto, a Árvore de Decisão será treinada **sem a necessidade de escalonamento**.

# Detalhamento do Pré-processamento de Dados (Fase 4)

Este documento explica detalhadamente **o que foi feito** e **como foi implementado em código** para cada um dos 4 tópicos da **Fase 4** (Separação, Balanceamento e Escalonamento Seguro) no pipeline preditivo de Churn.

---

### Tópico 1: Codificação de Variáveis Categóricas (Encoding)

* **O que foi feito**: 
  Modelos matemáticos não aceitam texto diretamente como entrada (ex: "Mobile Phone", "Male", "Married"). Convertemos essas categorias em representações numéricas binárias (0 e 1) e removemos a coluna identificadora `CustomerID`, que por ser um sequencial numérico incremental, não ajuda a prever o comportamento de Churn do cliente.
* **Como foi feito (no código)**:
  Usamos o método `pd.get_dummies` do Pandas:
  ```python
  X = df.drop(columns=['CustomerID', 'Churn'], errors='ignore')
  y = df['Churn']
  categorical_cols = ['PreferredLoginDevice', 'PreferredPaymentMode', 'Gender', 'PreferedOrderCat', 'MaritalStatus']
  X_encoded = pd.get_dummies(X, columns=categorical_cols, drop_first=True, dtype=int)
  ```
  - **`drop_first=True`**: Remove a primeira coluna criada de cada categoria (ex: se temos "Masculino" e "Feminino", basta termos a coluna `Gender_Male`: se for 1, é Homem; se for 0, é Mulher). Isso reduz a redundância estatística (multicolinearidade).
  - **`dtype=int`**: Garante que o Pandas crie as colunas como números inteiros `0` e `1` (em vez do formato booleano `True` e `False`), o que é melhor interpretado pelas bibliotecas do Scikit-Learn.

---

### Tópico 2: Divisão Estratificada (Train/Test Split)

* **O que foi feito**:
  Dividimos nossa base para termos dados separados para **treinar** o modelo (80% da base) e dados para **testar** se ele realmente aprendeu (20% da base), garantindo que a proporção de churn (~16,8%) fosse idêntica em ambos os pedaços.
* **Como foi feito (no código)**:
  Usamos a função `train_test_split` do módulo `sklearn.model_selection`:
  ```python
  from sklearn.model_selection import train_test_split
  X_train, X_test, y_train, y_test = train_test_split(
      X_encoded, y, test_size=0.20, random_state=42, stratify=y
  )
  ```
  - **`test_size=0.20`**: Separa exatamente 20% para a validação final (teste).
  - **`random_state=42`**: É uma semente de aleatoriedade fixa. Ela garante que toda vez que executarmos esse código, o corte nos dados será exatamente o mesmo (garantindo reprodutibilidade).
  - **`stratify=y`**: **O parâmetro mais importante**. Ele diz ao Python para manter a mesma taxa de Churn em ambas as bases. Se não usássemos, corríamos o risco de colocar quase todos os clientes que cancelaram (classe 1) apenas na base de teste ou apenas na de treino por sorteio puro.

---

### Tópico 3: Balanceamento de Classes (SMOTE)

* **O que foi feito**:
  Como temos muito mais clientes ativos (classe 0) do que cancelados (classe 1), criamos dados sintéticos (falsos clientes de comportamento similar baseado em vizinhos geométricos) para equilibrar a base de treino em 50% de ativos e 50% de cancelados.
* **Como foi feito (no código)**:
  Importamos a biblioteca `imblearn` (especializada em dados desbalanceados):
  ```python
  from imblearn.over_sampling import SMOTE
  smote = SMOTE(random_state=42)
  X_train_bal, y_train_bal = smote.fit_resample(X_train, y_train)
  ```
  - **`fit_resample`**: Analisa a classe minoritária e gera cópias combinadas dela, devolvendo as novas tabelas balanceadas (`X_train_bal` e `y_train_bal`).
  - **Proteção**: Esse comando foi rodado **estritamente sobre os dados de treino (`X_train`)**. O conjunto `X_test` foi mantido desbalanceado (como é o mundo real) para servir como validação fidedigna. Fazer o SMOTE antes de dividir a base causaria vazamento de dados (*Data Leakage*), fazendo o modelo fingir um desempenho perfeito que na prática não ocorrerá.

---

### Tópico 4: Escalonamento Seguro (Normalização)

* **O que foi feito**:
  Colocamos todas as colunas contínuas na mesma escala matemática (média 0 e desvio padrão 1) para o modelo KNN. Criamos duas variáveis separadas: uma normalizada para o KNN e outra sem alteração (dados brutos) para a Árvore de Decisão.
* **Como foi feito (no código)**:
  Usamos o `StandardScaler` do módulo `sklearn.preprocessing`:
  ```python
  from sklearn.preprocessing import StandardScaler
  
  # Criamos cópias separadas dos dados
  X_train_knn = X_train_bal.copy()
  X_test_knn = X_test.copy()
  
  # Inicializamos o Scaler
  scaler = StandardScaler()
  
  # Fit e Transform para o KNN
  X_train_knn[continuous_cols] = scaler.fit_transform(X_train_bal[continuous_cols])
  X_test_knn[continuous_cols] = scaler.transform(X_test[continuous_cols])
  ```
  - **`fit_transform`**: Calculou a média e desvio padrão das colunas de treino e aplicou a transformação nelas.
  - **`transform`**: Aplicou a mesma escala calculada do treino sobre a base de teste. Não podemos recalcular a escala no teste, senão estaríamos revelando dados futuros ao modelo (outro cuidado de segurança contra Data Leakage).
  - **Árvores sem Escalonamento**: Para o conjunto da Árvore de Decisão (`X_train_tree`), deixamos os dados brutos. A Árvore faz decisões lógicas independentes da magnitude (ex: *se Cashback > R$ 100,00*), logo, normalizar não traria nenhuma vantagem estatística.

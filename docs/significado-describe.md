# Entendendo as Métricas do `df.describe()`

O comando `df.describe()` do Pandas é uma das ferramentas mais importantes na análise exploratória de dados (EDA), pois resume as principais estatísticas descritivas das colunas numéricas de um DataFrame.

Abaixo está o detalhamento do significado de cada linha gerada por esse comando:

---

### 1. `count` (Contagem)
* **O que representa**: O número de registros **não nulos** (preenchidos) na coluna.
* **Importância**: Permite identificar rapidamente a presença de dados faltantes (nulos). Se o número de registros em uma coluna for menor que o número total de linhas do conjunto de dados, existem dados ausentes nessa variável.

### 2. `mean` (Média)
* **O que representa**: A média aritmética simples dos valores da coluna.
* **Cálculo**: É a soma de todos os valores dividida pela contagem total de registros.
* **Importância**: Fornece o ponto de equilíbrio ou valor típico da distribuição, embora possa ser fortemente distorcida por valores extremos (outliers).

### 3. `std` (Desvio Padrão — *Standard Deviation*)
* **O que representa**: Mede a dispersão ou o afastamento dos dados em relação à média da coluna.
* **Importância**: 
  - Um **baixo desvio padrão** indica que os valores estão concentrados perto da média (baixa variabilidade).
  - Um **alto desvio padrão** indica que os valores estão muito espalhados (alta variabilidade).

### 4. `min` (Mínimo)
* **O que representa**: O menor valor numérico encontrado na coluna.
* **Importância**: Ajuda a entender os limites inferiores dos dados e a identificar possíveis valores incorretos (como valores negativos em colunas que deveriam ter apenas valores positivos).

### 5. `25%` (Primeiro Quartil — Q1)
* **O que representa**: O valor sob o qual se encontram **25% dos dados** ordenados.
* **Importância**: Indica que 25% das amostras possuem valor igual ou menor a esse limite, enquanto os outros 75% possuem valores superiores.

### 6. `50%` (Segundo Quartil — Q2 / Mediana)
* **O que representa**: O valor central da coluna quando todos os registros são organizados em ordem crescente.
* **Importância**: Divide o conjunto de dados exatamente ao meio (50% dos dados estão abaixo e 50% estão acima). Diferente da média, a mediana é extremamente robusta e não sofre influência de valores discrepantes (outliers).

### 7. `75%` (Terceiro Quartil — Q3)
* **O que representa**: O valor sob o qual se encontram **75% dos dados** ordenados.
* **Importância**: Indica que 75% das amostras possuem valor igual ou menor a esse limite, e apenas os 25% mais elevados o ultrapassam.

### 8. `max` (Máximo)
* **O que representa**: O maior valor numérico encontrado na coluna.
* **Importância**: Ajuda a identificar o teto dos dados. A comparação entre o valor de `75%` (Q3) e o `max` é uma excelente técnica visual rápida para identificar a presença de **outliers** (se o máximo for excessivamente superior ao Q3, provavelmente há outliers no topo da distribuição).

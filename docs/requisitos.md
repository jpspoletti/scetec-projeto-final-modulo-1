
código-fonte em notebook .ipynb

O desenvolvimento não deve ocorrer em um único commit massivo. É obrigatório
criar ramificações (branches) separadas para as etapas do projeto (ex: fase/eda,
fase/data-prep, fase/modelagem).

O código deve ser estruturado de forma clara, dividido explicitamente nas fases técnicas

Fase 0: Montagem do Ambiente
* Criação do .gitignore para ignorar arquivos desnecessários
* Criação do requirements.txt com as bibliotecas necessárias
* Criação do readme.md com todas as informações e instruções de como rodar o notebook
* Criação do arquivo notebook.ipynb

Fase 1: Análise Exploratória de Dados (EDA)
* Descritiva e Estatística: Exiba explicitamente o tamanho total da base (linhas e colunas), os tipos de dados de cada variável e o sumário estatístico descritivo (médias, mínimos, máximos e quartis via .describe()) e etc.
* Visual: Plote no mínimo 3 gráficos explicativos (ex: histograma de distribuição de ids/valores, gráfico de barras provando o desbalanceamento da variável alvo e um mapa de calor de correlação de Pearson).
* Tomada de Decisão: Escreva um parágrafo analítico interpretando o que a estatística e os gráficos revelaram sobre os dados e como isso guiará sua estratégia de preparação.


Fase 2: Tratamento e Limpeza (Data Prep)
* Duplicadas: Identifique e remova linhas duplicadas que geram redundância.
* Valores Nulos: Identifique as colunas com dados ausentes. É obrigatório justificar textualmente a escolha da técnica de imputação: usou a Média (indicada para distribuições normais/simétricas) ou a Mediana (indicada para mitigar o impacto de outliers)?
* Tratamento de Outliers: Identifique a presença de valores discrepantes na base (ex: via boxplots). O aluno deve tomar uma decisão fundamentada de tratamento (remoção, clipping ou manutenção). Nota pedagógica: Avalie o impacto disso nos modelos, lembrando que o KNN é extremamente sensível a outliers (muda as distâncias euclidianas), enquanto a Árvore de Decisão é robusta a eles.


Fase 3: Feature Engineering (Coluna Calculada)
* Você deve criar obrigatoriamente uma nova coluna numérica combinando variáveis existentes por meio de operadores matemáticos. Atenção: Trate os nulos das colunas originais antes do cálculo para evitar contaminação por valores NaN ou infinitos.
* crie a coluna cashback_por_pedido = CashbackAmount / OrderCount.


Fase 4: Separação, Balanceamento e Escalonamento Seguro
* Encoding: converta colunas textuais/categóricas em formato numérico utilizando técnicas adequadas (como One-Hot Encoding ou Label Encoding).
* Split de Dados: Separe as variáveis preditoras (X) do alvo (y) e divida em Treino e Teste (test_size=0.20), aplicando o parâmetro stratify=y para preservar a proporção das classes.
* Balanceamento de Classes: como ambas as bases são desbalanceadas, aplique uma técnica de reamostragem (ex: SMOTE ou Random Under Sampling). Regra de Ouro: o balanceamento deve ser aplicado estritamente e apenas nos dados de Treino para evitar o vazamento de dados (Data Leakage).
* Escalonamento Seguro: aplique o StandardScaler exclusivamente nas variáveis contínuas destinadas ao modelo KNN (fit_transform no treino balanceado e transform no teste). Demonstre no código que o modelo de Árvore de Decisão foi treinado sem a necessidade de escalonamento, justificando que o algoritmo de árvore realiza cortes monotônicos independentes de escala.


Fase 5: Modelagem e Validação (O Desafio do Overfitting)
* Você deve realizar múltiplos testes alterando os hiperparâmetros de complexidade e comparar os resultados tanto na base de Treino quanto na base de Teste para diagnosticar o overfitting.
* Otimização do KNN: Varie o parâmetro n_neighbors (K) testando no mínimo 4 valores distintos (ex: K = 3, 5, 7 e 9).
* Otimização da Árvore: Varie o parâmetro max_depth (profundidade máxima) testando no mínimo 4 cenários (ex: profundidades 3, 5, 7 e ilimitada/None).
* Diagnóstico de Overfitting: Demonstre em tabelas ou gráficos que você monitorou as métricas em ambas as bases. Explique qual configuração evitou que o modelo apenas "decorasse" os dados de treino (overfitting) e qual garantiu a melhor capacidade de generalização no teste.


Fase 6: Avaliação e Veredito de Negócios
* Para as duas melhores configurações selecionadas na fase anterior (a melhor árvore vs o
melhor KNN):
* Imprima o relatório completo de classificação (Classification Report) e plote
graficamente as Matrizes de Confusão.
* Análise de Negócio: Conecte a estatística à realidade financeira do setor escolhido.
* Explique qual erro (Falso Positivo ou Falso Negativo) gera o pior impacto financeiro/operacional e dê o seu veredito final justificando qual dos dois modelos você colocaria em produção.
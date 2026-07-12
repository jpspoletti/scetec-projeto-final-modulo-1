Versionamento e Git
* Código estruturado via branches com commits incrementais frequentes e mensagens claras. Não trabalhou direto na main.

Documentação Técnica
* Arquivo README.md completo contendo contexto, dicionário de dados atualizado com a nova coluna e resumo executivo para a diretoria.

EDA & Tratamento de Dados
* Executou análises descritivas/visuais completas. Tratou nulos e duplicados com justificativas estatísticas válidas e tomou decisão correta sobre outliers.

Engenharia e Preparação
* Criou a coluna calculada sem erros lógicos. Realizou o split estratificado e aplicou o balanceamento sem causar vazamento de dados (Data Leakage).

Escalonamento Seguro
* Aplicou o escalonamento numérico apenas no modelo KNN, provando entender que as Árvores de Decisão dispensam essa etapa.

Otimização e Hiperparâmetros
* Avaliou pelo menos 4 valores de K e 4 valores de max_depth,
comparando os resultados na base de Treino e Teste simultaneamente

Combate ao Overfitting
* Diagnosticou de forma analítica os pontos em que os modelos começaram a sofrer overfitting, escolhendo o parâmetro ideal de equilíbrio.

Análise de Erros e Matriz
* Gerou os relatórios de métricas e interpretou corretamente as matrizes de confusão sob a ótica dos Falsos Positivos e Falsos Negativos.

Veredito de Negócios
* Conectou o resultado matemático à dor financeira real da empresa, justificando com solidez qual modelo deve ser colocado em produção
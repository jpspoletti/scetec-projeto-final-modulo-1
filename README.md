# Pipeline Preditivo de Churn — E-commerce

Este repositório contém o desenvolvimento de um pipeline preditivo completo para identificar clientes propensos a deixar a plataforma de e-commerce (Churn). O objetivo do projeto é subsidiar ações preventivas de retenção (como ofertas de cupons de desconto) baseando-se em modelos de aprendizado de máquina supervisionados.

---

## 📋 Contexto do Problema e Negócio

Para uma plataforma de vendas online, perder um cliente permanentemente tem um custo muito elevado, associado à perda do LTV (*Lifetime Value*). Por outro lado, oferecer cupons de desconto preventivos gera um custo unitário menor. Diante disso, o dilema de negócio consiste em avaliar:
- **Falso Positivo (FP):** Oferecer um cupom para um cliente que não pretendia abandonar a plataforma.
- **Falso Negativo (FN):** Deixar de enviar um cupom para um cliente prestes a abandonar a plataforma, resultando em sua perda definitiva.

Em termos de métricas de machine learning, priorizar a mitigação dos Falsos Negativos significa otimizar a métrica de **Recall** para a classe minoritária (`Churn = 1`).

---

## 📊 Dicionário de Dados

Abaixo estão detalhadas as variáveis originais do arquivo `dataset-ecommerce-chrun.csv` e a nova feature calculada durante o projeto:

| Variável | Tipo | Descrição |
|:---|:---|:---|
| **CustomerID** | Numérico (ID) | Identificador único de cada cliente. |
| **Churn** | Categórico/Binário | Variável alvo (1 = Deixou a plataforma, 0 = Continuou ativo). |
| **Tenure** | Numérico (Inteiro) | Tempo de relacionamento do cliente com a plataforma (em meses). |
| **PreferredLoginDevice** | Categórico (Texto) | Dispositivo de login mais utilizado pelo cliente (ex. Celular, Computador). |
| **CityTier** | Categórico/Numérico | Nível ou categoria da cidade do cliente (valores de 1 a 3). |
| **WarehouseToHome** | Numérico (Contínuo) | Distância entre o depósito e a residência do cliente (em km). |
| **PreferredPaymentMode** | Categórico (Texto) | Método de pagamento preferido pelo cliente (ex. Cartão de Débito, UPI, etc.). |
| **Gender** | Categórico (Texto) | Gênero do cliente (Male/Female). |
| **HourSpendOnApp** | Numérico (Inteiro) | Média de horas gastas no aplicativo por dia. |
| **NumberOfDeviceRegistered**| Numérico (Inteiro) | Quantidade de dispositivos registrados por esse usuário. |
| **PreferedOrderCat** | Categórico (Texto) | Categoria preferencial de compras do cliente. |
| **SatisfactionScore** | Numérico (Inteiro) | Pontuação de satisfação do cliente com a plataforma (escala de 1 a 5). |
| **MaritalStatus** | Categórico (Texto) | Estado civil do cliente (Single, Married, Divorced). |
| **NumberOfAddress** | Numérico (Inteiro) | Quantidade de endereços residenciais cadastrados pelo cliente. |
| **Complain** | Categórico/Binário | Indica se o cliente fez reclamação recente (1 = Reclamou, 0 = Sem reclamações). |
| **OrderAmountHikeFromlastYear** | Numérico (Contínuo)| Percentual de aumento no valor dos pedidos em relação ao ano anterior. |
| **CouponUsed** | Numérico (Inteiro) | Número de cupons de desconto utilizados pelo cliente no período. |
| **OrderCount** | Numérico (Inteiro) | Número total de pedidos realizados pelo cliente. |
| **DaySinceLastOrder** | Numérico (Inteiro) | Quantidade de dias transcorridos desde a última compra. |
| **CashbackAmount** | Numérico (Contínuo) | Valor acumulado de cashback recebido pelo cliente. |
| **cashback_por_pedido** | Numérico (Contínuo) | *[Coluna Calculada]* Razão do valor de cashback médio por pedido realizado (`CashbackAmount / OrderCount`). |

---

## 🛠️ Como Executar o Projeto

1. **Instalar dependências**
   Recomenda-se criar um ambiente virtual (venv):
   ```bash
   python -m venv .venv
   # No Windows (Powershell):
   .venv\Scripts\Activate.ps1
   # Instale as dependências:
   pip install -r requirements.txt
   ```

2. **Executar o Notebook**
   Abra e execute as células do arquivo `notebook.ipynb`:
   ```bash
   jupyter notebook notebook.ipynb
   ```

---

## 📈 Resumo Executivo para a Diretoria

*(Este campo será preenchido após a finalização e avaliação dos modelos preditivos na Fase 6).*

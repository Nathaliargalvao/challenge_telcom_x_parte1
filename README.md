# Relatório de Análise de Evasão de Clientes (Churn)

## 1. Introdução
O objetivo desta análise é compreender o comportamento dos clientes da empresa **TelecomX** e identificar fatores associados à **evasão (Churn)**.  
Entender quais clientes têm maior tendência a cancelar o serviço ajuda a direcionar estratégias de retenção, otimizar ofertas e reduzir perdas financeiras.

---

## 2. Limpeza e Tratamento de Dados
Os dados foram importados do arquivo `TelecomX_Data.json` e passaram pelos seguintes tratamentos:

- Remoção de duplicados.
- Tratamento de valores ausentes (numéricos: média; categóricos: moda).
- Conversão de colunas numéricas (`account.Charges.Monthly`, `account.Charges.Total`, `customer.tenure`) para tipos corretos.
- Padronização de categorias para minúsculas e sem espaços extras.
- Tratamento de valores inconsistentes na variável `Churn`.
- Criação da coluna `Contas_Diarias` com base no faturamento mensal, calculando o valor diário médio por cliente.

---

## 3. Análise Exploratória de Dados

##4. Conclusões e Insights

Aproximadamente 26% dos clientes deram churn; 71% permaneceram, e 3% apresentavam inconsistências que foram corrigidas.

Clientes com contrato mensal e que utilizam fibra óptica tendem a apresentar maior churn.

O método de pagamento "electronic check" apresenta maior proporção de cancelamentos.

Clientes com pouco tempo de contrato (tenure) têm mais probabilidade de cancelar.

Faturamento mensal mais baixo não garante menor churn; o comportamento é mais influenciado pelo tipo de contrato e serviço utilizado.


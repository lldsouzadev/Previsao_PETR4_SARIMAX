# 📈 Previsão de Preços PETR4: Modelo SARIMAX com Fatores Macroeconômicos

## 🎯 Titulo
**Modelagem de Séries Temporais para Previsão de Preços de Ações (PETR4) com Variáveis Exógenas.**

## 💡 Objetivo da Análise
Construir um modelo preditivo robusto para o preço de fechamento da PETR4, avaliando como variáveis macroeconômicas fundamentais (Taxa SELIC e Câmbio USD/BRL) impactam a precisão da previsão. O objetivo secundário é demonstrar a superioridade do modelo SARIMAX sobre o ARIMA simples em um contexto financeiro.

## 📊 Insights e Resultados Chave
| Métrica | ARIMA (1,0,0) | SARIMAX (1,0,0) + Exógenas |
| :--- | :--- | :--- |
| **RMSE (R$)** | 44.15 | **35.66** |
| **Redução de Erro** | N/A | **19.3%** |
| **Significância Exógena**| N/A | SELIC e Dólar (p-value < 0.001) |

* A inclusão da **Taxa SELIC** e do **Câmbio USD/BRL** no modelo **SARIMAX** foi estatisticamente significativa e reduziu o erro médio de previsão (RMSE) em quase 20%.
* O modelo confirma que o preço da PETR4 é **extremamente dependente do preço anterior** (`ar.L1` $\approx$ 0.99), mas a volatilidade da previsão só é mitigada ao adicionar fatores externos.

## 📈 Análise Exploratória e Visualização

### Série Original e Decomposição
A série de preços, embora tenha sido classificada como Estacionária pelo teste ADF, possui uma forte **Tendência** de longo prazo devido a ajustes históricos e crises, o que a torna desafiadora para modelagem simples.

![Gráfico da Série Original](graficos_petr4/1_serie_original.png)

![Gráfico da Decomposição](graficos_petr4/2_decomposicao_multiplicativa.png)

## 🧠 Metodologia
1.  **Limpeza e Fusão de Dados:** O preço diário da PETR4 foi unificado com as séries da SELIC e do Dólar.
2.  **Modelagem Inicial (ARIMA):** Baseado na análise PACF ($p=1$), um modelo ARIMA(1, 0, 0) foi estabelecido como linha de base.
3.  **Modelagem Avançada (SARIMAX):** O modelo ARIMA foi expandido para SARIMAX para incluir as variáveis `selic` e `usd_brl` como regressores exógenos.
4.  **Avaliação:** O desempenho foi medido pelo RMSE no conjunto de teste (últimos 20% dos dados).

## 📈 Conclusão do Projeto e Limitações do Modelo

O modelo **SARIMAX(1, 0, 0) com Exógenas (SELIC e Dólar)** demonstrou ser o preditor mais robusto do conjunto testado, alcançando um RMSE de **35.66 R$**, o que representou uma redução de 19.3% no erro em comparação ao ARIMA simples. A significância estatística da SELIC e do Dólar (p-values < 0.001) confirmou a influência de fatores macroeconômicos no preço da PETR4.

### Limitações Críticas da Previsão

Apesar da melhoria do RMSE, o gráfico de previsão final expôs uma falha fundamental dos modelos lineares:

1.  **Baixa Extrapolabilidade:** A projeção da linha vermelha (SARIMAX) **extrapola radicalmente** a tendência de longo prazo, culminando em valores irreais (abaixo de zero) no final do período de previsão.
2.  **Incapacidade de Modelar Volatilidade:** O modelo, focado na **média condicional** da série, falha em capturar os movimentos bruscos e a variação diária (volatilidade) do preço real (Linha Laranja).

Portanto, o modelo SARIMAX é adequado apenas para prever a tendência *imediata* de curtíssimo prazo e serve primariamente para identificar a influência dos fatores macroeconômicos, mas é **inadequado** para previsões de longo prazo.

## 🔬 Próximos Passos (Aperfeiçoamento Técnico)

Para criar um modelo verdadeiramente robusto, o projeto deve ser otimizado através de:

1.  **Modelagem das Taxas de Retorno:** Aplicar a **Diferenciação Logarítmica** ($\text{ln}(\text{Preço}_t / \text{Preço}_{t-1})$) para modelar as taxas de retorno em vez do preço absoluto, estabilizando a variância e impedindo extrapolações absurdas.
2.  **Inclusão de Modelos GARCH:** Utilizar modelos da família **GARCH** (Generalized AutoRegressive Conditional Heteroskedasticity) para modelar e prever a **volatilidade** (o risco) da ação, algo que o SARIMAX ignora.
3.  **Adição de Fatores de Risco Primários:** Incluir o preço histórico do **Petróleo Brent/WTI** como variável exógena, um preditor fundamental para ações de empresas petrolíferas.

## 💻 Recursos e Execução
* **Linguagem:** Python
* **Bibliotecas:** `pandas`, `numpy`, `statsmodels.tsa.arima` (SARIMAX), `sklearn` (RMSE), `matplotlib`.
* **Dataset:** [IBOVESPA Stocks - Kaggle](https://www.kaggle.com/datasets/felsal/ibovespa-stocks)

---
### Resultado da Previsão SARIMAX
![Gráfico da Previsão Final](graficos_petr4/3_previsao_sarimax_vs_real.png)

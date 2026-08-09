# Série Temporal do Peso

Projeto de análise e previsão de uma série temporal semanal de peso utilizando Python, pandas e statsmodels.

## Objetivo

Explorar o comportamento da série, verificar propriedades estatísticas relevantes e construir um modelo ARIMA para previsão.

## Estrutura do projeto

```text
projeto-serie-temporal-peso/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   │   └── dados_peso.xlsx
│   └── processed/
├── notebooks/
│   └── Serie_Temporal_Peso.ipynb
└── .gitignore
```

## Principais etapas

- Leitura e preparação dos dados.
- Análise exploratória da série.
- Teste de normalidade com Shapiro-Wilk.
- Transformação Box-Cox.
- Teste de estacionariedade com ADF.
- Ajuste de modelo ARIMA.
- Previsão walk-forward e visualização dos resultados.

## Tecnologias utilizadas

- Python
- pandas
- numpy
- matplotlib
- scipy
- statsmodels
- openpyxl

## Como executar

1. Clone o repositório.
2. Crie um ambiente virtual.
3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Abra o notebook principal em `notebooks/`.

## Observações

- O notebook original foi reorganizado para facilitar manutenção e reutilização.
- Os dados devem ficar em `data/raw/`.
- Gráficos e saídas finais devem ser salvos em `reports/figures/`.

## Próximos passos

- Testar modelos SARIMA.
- Avaliar métricas de erro como MAE, RMSE e MAPE.
- Automatizar a pipeline de previsão.
# Previsão de casos de dengue no Rio de Janeiro

Projeto final da disciplina de Machine Learning e
Processamento de Imagens

**Aluna:** Milena Matias dos Santos

## Sobre o projeto

Este trabalho tem como objetivo prever o número de
casos semanais de dengue no município do Rio de
Janeiro utilizando modelos epidemiológicos e técnicas
de aprendizado profundo.

A proposta consiste em investigar se a combinação de
um modelo matemático SEIRS com redes neurais LSTM
pode melhorar as previsões de curto prazo.

## Base de dados

Os dados foram obtidos através da plataforma
[InfoDengue](https://info.dengue.mat.br/).

Foram utilizadas 574 observações semanais entre
2015 e 2025, contendo informações sobre casos de
dengue, população, temperatura e umidade.

| Conjunto | Período |
|---|---|
| Treinamento | 2015 a 2021 |
| Validação | 2022 a 2023 |
| Teste | 2024 a 2025 |

![Série temporal](results/figures/divisao_temporal.png)

## Metodologia

Foram desenvolvidos e comparados onze modelos,
considerando previsões com uma, duas e quatro
semanas de antecedência.

- Modelos de referência (baseline).
- Modelo epidemiológico SEIRS sazonal.
- Redes neurais LSTM.
- Modelos híbridos SEIRS + LSTM.
- Modelos híbridos com correção ponderada.
- Ensemble de redes neurais.

A avaliação foi realizada utilizando as métricas
MAE, RMSE, R² e WAPE.

## Resultados

O modelo híbrido climático ponderado apresentou
reduções no MAE de 6,37%, 11,06% e 19,41% em
relação ao SEIRS no conjunto de validação.

Entretanto, essas melhorias não se mantiveram
no conjunto de teste, evidenciando dificuldades
de generalização diante de mudanças no
comportamento da série temporal.

### Melhores modelos no conjunto de teste

| Horizonte | Modelo | MAE |
|---|---|---:|
| 1 semana | SEIRS | 360,50 |
| 2 semanas | Persistência | 651,16 |
| 4 semanas | LSTM-Casos | 899,48 |

![Previsões no teste](results/figures/previsoes_teste.png)

### Quantificação de incerteza

Também foi desenvolvido um ensemble de cinco
redes neurais, permitindo analisar a incerteza
associada às previsões.

![Incerteza](results/figures/incerteza_teste.png)

## Estrutura do projeto

- `data/`: dados originais e tratados.
- `models/`: modelos treinados e parâmetros.
- `notebooks/`: notebook com a implementação.
- `results/`: gráficos, métricas e previsões.

## Como executar

O notebook foi desenvolvido no Google Colab.

O código, os resultados das execuções e os
gráficos podem ser consultados em
[Trabalho_Final_ML_IMProc.ipynb](notebooks/Trabalho_Final_ML_IMProc.ipynb).

Os arquivos com as previsões já calculadas
estão disponíveis na pasta
[results/predictions](results/predictions).

## Tecnologias utilizadas

- Python
- NumPy
- Pandas
- SciPy
- PyTorch
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Conclusão

O trabalho permitiu investigar a aplicação conjunta
de modelagem matemática e aprendizado profundo
na previsão de casos de dengue.

Os resultados mostram que modelos mais complexos
nem sempre apresentam melhor desempenho e
destacam a importância da validação temporal
e da análise da capacidade de generalização.

O projeto possui caráter acadêmico e exploratório,
não constituindo um sistema de alerta validado
para utilização em tempo real.

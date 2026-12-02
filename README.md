# Spaceship Titanic: comparação de técnicas de Machine Learning

Trabalho prático da disciplina de Machine Learning (Universidade de Passo Fundo, 2026/2).

Desafio: [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic) (Kaggle), uma tarefa de classificação binária: prever a coluna `Transported`. A métrica oficial é a acurácia.

## Técnicas comparadas

Todas as técnicas foram avaliadas com validação cruzada estratificada de 5 folds e semente fixa (42).

| Técnica | Treino (%) | Validação (%) | Kaggle público (%) |
| --- | --- | --- | --- |
| Baseline (classe majoritária) | 50,36 | 50,36 ± 0,01 | 50,69 |
| Regressão logística | 77,58 | 77,37 ± 1,06 | 78,05 |
| Floresta aleatória | 88,15 | 80,75 ± 0,64 | 79,68 |
| Gradient boosting (HistGradientBoosting) | 86,40 | 81,09 ± 0,62 | 79,89 |
| Ensemble (votação suave) | 84,79 | 80,86 ± 0,90 | 80,38 |

## Estrutura

```
spaceship_titanic.ipynb   notebook completo (EDA, preparação, modelos, comparação)
requirements.txt          dependências
results/
  figs/                   figuras usadas no relatório
  submissions/            arquivos enviados ao Kaggle
  results.json            métricas de cada técnica
  comparison_table.csv    tabela comparativa
```

## Dados

Os dados não estão neste repositório. Baixe `train.csv` e `test.csv` na aba **Data** da página do desafio:
https://www.kaggle.com/competitions/spaceship-titanic/data

## Como executar

**No Kaggle (recomendado):**

1. Crie um notebook e importe `spaceship_titanic.ipynb` em *File → Import Notebook*.
2. Em *Add Input*, adicione a competição `spaceship-titanic`.
3. Clique em *Run All*. A execução leva poucos minutos em CPU.

**Localmente:**

1. Instale as dependências: `pip install -r requirements.txt`
2. Crie uma pasta `data/` ao lado do notebook e coloque nela `train.csv` e `test.csv`.
3. Abra o notebook (`jupyter notebook spaceship_titanic.ipynb`) e execute todas as células em ordem.

O notebook gera as figuras em `figs/`, as submissões em `submissions/`, e as métricas em `results.json` e `comparison_table.csv`.

## Uso de IA

O código foi desenvolvido com apoio do assistente Claude (Anthropic), conforme declarado no Apêndice C do relatório.

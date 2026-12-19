# Ranked to Tensors

Aprendendo Machine Learning do zero até o PyTorch com o meu próprio histórico de ranqueadas de League of Legends: cada conta passo a passo em Python puro, os algoritmos em NumPy puro e depois a comparação com scikit-learn e PyTorch.

## A ideia

Cada algoritmo segue a mesma ordem:

1. **Intuição**: o que o modelo tenta fazer.
2. **Conta passo a passo**: a matemática em Python puro, sem NumPy e sem funções prontas, mostrando cada valor intermediário. Logo abaixo fica a ∴ Formalização: a fórmula e a sua aplicação aos dados num gráfico com matplotlib.
3. **NumPy puro**: implementação do zero.
4. **Biblioteca**: comparação com scikit-learn (e, no fim, PyTorch).

Os dados são 500 partidas de Ranqueada Solo/Duo (servidor BR), uma linha por partida com as minhas estatísticas.

## Trilha

| # | Módulo |
|---|---|
| 01 | NumPy e notação matemática |
| 02 | Montar o dataset |
| 03 | Análise exploratória |
| 04 | Estatística descritiva |
| 05 | Probabilidade e incerteza |
| 06 | Regressão linear simples |
| 07 | Gradiente descendente |
| 08 | Regressão linear múltipla |
| 09 | Generalização e regularização |
| 10 | Regressão logística |
| 11 | Métricas de classificação |
| 12 | Árvores de decisão e ensembles |
| 13 | KNN, k-means e PCA |
| 14 | Rede neural em NumPy |
| 15 | Introdução ao PyTorch |

## Estrutura

```
data/
  raw/          JSON bruto das partidas (não versionado: contém dados de outros jogadores)
  processed/    datasets gerados pelos notebooks
notebooks/      um notebook por módulo
```

## Ambiente

```
conda create -n lol-ml -c conda-forge python=3.13 pandas numpy scikit-learn matplotlib jupyter "libblas=*=*openblas"
conda activate lol-ml
pip install torch --index-url https://download.pytorch.org/whl/cpu
jupyter notebook notebooks
```

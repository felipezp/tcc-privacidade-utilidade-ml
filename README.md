# Avaliação do Trade-off entre Privacidade e Utilidade em Modelos de Machine Learning

[[https://colab.research.google.com/assets/colab-badge.svg]](https://colab.research.google.com/github/felipezp/tcc-privacidade-utilidade-ml/blob/main/notebooks/Experimentos_TCC_Privacidade_ML.ipynb)
[[https://img.shields.io/badge/License-MIT-blue.svg]](LICENSE)

Repositório oficial do Trabalho de Conclusão de Curso (TCC) da **Especialização Profissional em Ciência de Dados** (Extecamp / UNICAMP).

* **Título:** *Avaliação do Trade-off entre Privacidade e Utilidade em Modelos de Machine Learning: Uma Análise Comparativa de Técnicas de Anonimização e Privacidade Diferencial*

* **Autor:** Felipe Zagatto Paterniani

* **Orientador:** Prof. Rangel Arthur

* **Instituição:** Extecamp / Universidade Estadual de Campinas (UNICAMP)

## Visão Geral

Este estudo investiga experimentalmente como diferentes técnicas de proteção da privacidade impactam a utilidade preditiva de modelos supervisionados de *Machine Learning* em uma tarefa de previsão de risco de crédito.

Os experimentos utilizam a base pública **Default of Credit Card Clients** (UCI Machine Learning Repository — 30.000 registros, 23 atributos explicativos, sem dados pessoais identificáveis) e comparam:

* **Técnicas de privacidade:**

  * Pseudonimização (referência comparativa via hash SHA-256)

  * *k-anonymity* (`k ∈ {2, 5, 10, 20}`)

  * *l-diversity* (`(k = 5, l = 2)` e `(k = 10, l = 3)` sobre `LIMIT_BAL` discretizado em 5 faixas quantílicas)

  * Privacidade Diferencial — **Estratégia A** (mecanismo de Laplace aplicado aos 29 atributos codificados, `ε ∈ {0,1; 0,5; 1,0; 2,0; 5,0; 10,0}`)

  * Privacidade Diferencial — **Estratégia B** (aplicada ao treinamento via IBM Diffprivlib, mesma grade de `ε`)

* **Algoritmos supervisionados (5-fold Stratified CV, `random_state = 42`):**

  * Regressão Logística (`scikit-learn` / `diffprivlib`)

  * Random Forest (`scikit-learn` / `diffprivlib`)

  * XGBoost (`xgboost`)

## Principais Resultados

| Abordagem | Melhor Regime Avaliado | Risco Máx. / Garantia | Impacto em AUC-ROC vs. Baseline | 
| ----- | ----- | ----- | ----- | 
| **Baseline** | Dados originais | — | RL: `0,7241` | RF: `0,7810` | XGB: `0,7836` | 
| **Pseudonimização (Ref.)** | Hash SHA-256 em `ID` | Risco máx.: `100,00%` (`0,47%` únicos) | `0,00%` em todos os modelos | 
| **k-anonymity** | `k = 20` (supressão `2,29%`, NCP `4,73%`) | Risco máx.: `5,00%` | `+0,03%` (RL) | `0,00%` (RF) | `+0,02%` (XGB) | 
| **l-diversity** | `k = 10, l = 3` (supressão `1,03%`, NCP `3,50%`) | Risco máx.: `10,00%` | `+0,03%` (RL) | `+0,17%` (RF) | `+0,14%` (XGB) | 
| **PD — Estratégia A (Dados)** | `ε = 10,0` (29 atributos) | Garantia formal `ε`-PD | `−14,51%` (RL) | `−33,18%` (RF) | `−30,59%` (XGB) | 
| **PD — Estratégia B (Treino)** | `ε = 5,0` a `10,0` (Diffprivlib) | Garantia formal `ε`-PD | `−1,47%` a `−0,43%` (RL) | `−10,32%` (RF) | 

## Estrutura do Repositório

```
tcc-privacidade-utilidade-ml/
├── notebooks/
│   └── Experimentos_TCC_Privacidade_ML.ipynb   # Protocolo experimental completo e reprodutível
├── figures/
│   ├── Fig1_PD_Dados_vs_Treinamento.png        # Comparação PD Estratégia A vs. Estratégia B (400 dpi)
│   └── Fig2_Tradeoff_Privacidade_Utilidade.png # Trade-off Δ% AUC-ROC por técnica e modelo (400 dpi)
├── results/
│   ├── resumo_tabelas_ieee.txt                 # Resumo consolidado das Tabelas III a VI
│   ├── resultados_tcc_completos.csv            # Métricas completas por cenário e modelo
│   └── metricas_privacidade_sintatica.csv      # Risco prosecutor, supressão e NCP
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md

```

## Como Reproduzir

### Opção 1 — Google Colab (recomendado)

Clique no botão **Open in Colab** no topo deste README e execute todas as células sequencialmente (`Ambiente de execução > Executar tudo`).

### Opção 2 — Execução Local

```
git clone https://github.com/felipezp/tcc-privacidade-utilidade-ml.git
cd tcc-privacidade-utilidade-ml
python -m venv .venv
source .venv/bin/activate  # No Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/Experimentos_TCC_Privacidade_ML.ipynb

```

A base *Default of Credit Card Clients* (UCI ID 350) é carregada automaticamente via `ucimlrepo` (com fallback para download direto do repositório da UCI).

## Base de Dados e Referência

* Yeh, I.-C., & Lien, C.-H. (2009). *The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients*. Expert Systems with Applications, 36(2), 2473–2480. [UCI Machine Learning Repository (ID 350)](https://www.google.com/search?q=https%3A%2F%2Farchive.ics.uci.edu%2Fdataset%2F350%2Fdefault%2Bof%2Bcredit%2Bcard%2Bclients).

## Licença

Este projeto está licenciado sob a licença MIT — consulte o arquivo [LICENSE](https://www.google.com/search?q=LICENSE) para mais detalhes.

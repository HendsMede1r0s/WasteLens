# WasteLens — Redução de Dimensionalidade e Agrupamento de Imagens de Resíduos

**Autor:** Henderson Emanuel Bernardo de Medeiros  
**Matrícula:** 20250031156  
**Disciplina:** DCT1401 — Inteligência Artificial (UFRN / BSI — 2026.2)  
**Repositório:** [https://github.com/HendsMede1r0s/WasteLens.git](https://github.com/HendsMede1r0s/WasteLens.git)

---

## 📋 Sobre o Projeto

Este repositório contém o desenvolvimento prático da avaliação da disciplina **DCT1401 — Inteligência Artificial (UFRN)**, focada na aplicação de técnicas de **Aprendizado de Máquina Não Supervisionado** sobre o conjunto de dados **RealWaste** (composto por fotografias de 9 categorias de resíduos sólidos).

O fluxo experimental implementado abrange:
1. **Pré-processamento de Imagens:** Redimensionamento das fotografias para $32 \times 32 \times 3$ pixels, vetorização em 3.072 atributos RGB, normalização no intervalo $[0, 1]$ e padronização *z-score* ($\mu = 0, \sigma = 1$).
2. **Redução de Dimensionalidade:** Compressão linear via **PCA** (análise de variância explicada, *eigenimagens* e reconstruções) e projeção não linear via **t-SNE** (variação de perplexidade e sementes aleatórias).
3. **Agrupamento (*Clustering*):** Execução e comparação entre **K-Means**, **Agrupamento Hierárquico Aglomerativo** e **DBSCAN** tanto no espaço de pixels padronizados quanto no espaço reduzido pelo PCA.
4. **Validação e Análise Integrada:** Avaliação por meio de métricas internas (*Silhouette*, *Davies-Bouldin*, *Calinski-Harabasz*), métricas externas (*ARI* e *NMI* utilizando os rótulos apenas como referência pós-treinamento), pureza dos grupos e testes de estabilidade.

---

## 🗂️ Estrutura do Repositório

```text
WasteLens/
├── data/
│   ├── raw/                  # Dados brutos baixados via kagglehub
│   └── processed/            # Matrizes (.npy) e metadados (.csv) pré-processados
├── notebooks/
│   ├── 01_carga_e_exploracao.ipynb
│   ├── 02_exploracao_dados.ipynb
│   ├── 03_pca.ipynb
│   ├── 04_tsne.ipynb
│   ├── 05_agrupamento.ipynb
│   └── 06_integracao_e_analise.ipynb
├── outputs/
│   ├── figures/              # Gráficos, eigenimagens, reconstruções e dendrogramas (.png)
│   └── tables/               # Tabelas comparativas e matrizes de contingência (.csv)
├── reports/
│   └── relatorio_final.pdf   # Relatório técnico completo
├── requirements.txt          # Dependências do ambiente Python
└── README.md
```

---

## ⚙️ Instalação e Execução

1. Clone o repositório:
``` bash
git clone [https://github.com/HendsMede1r0s/WasteLens.git](https://github.com/HendsMede1r0s/WasteLens.git)
cd WasteLens
```

2. Crie um ambiente virtual (opcional) e instale as dependências:

```bash
pip install -r requirements.txt
```

3. Execute os notebooks na ordem sequencial (01 a 06):

---

## 🛠️ Tecnologias Utilizadas

* Python 3

* Scikit-Learn (StandardScaler, PCA, TSNE, KMeans, AgglomerativeClustering, DBSCAN, NearestNeighbors e métricas de avaliação)

* NumPy & Pandas (manipulação vetorial e tabular)

* SciPy (linkage e dendrogram)

* Matplotlib & Seaborn (visualização de dados e gráficos)

* Pillow (PIL) & KaggleHub (manipulação de imagens e download do dataset)
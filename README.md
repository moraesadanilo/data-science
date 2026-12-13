# Projetos de Ciência de Dados

**Aluno:** Danilo A. Moraes  
**Matrícula:** 20250067023  

Este repositório contém os notebooks, scripts e análises desenvolvidos durante a disciplina de Ciência de Dados.

## Estrutura do repositório

```text
data-science/
├── Unidade_2/
│   ├── Aula_06/        # Pré-processamento: imputação, escalonamento e transformações
│   ├── Aula_07/        # Teste de permutação e teste t
│   ├── Aula_08/        # Testes paramétricos, ANOVA, correlação e qui-quadrado
│   ├── Aula_09/        # Testes não paramétricos
│   ├── Aula_10/        # Regressão linear múltipla
│   ├── Aula_11/        # PCA, UMAP, K-means e classificação
│   └── Resumos/        # Guias de consulta rápida
├── data/               # Bases de dados (não versionada, veja a seção "Dados")
├── pyproject.toml      # Dependências do projeto
└── uv.lock             # Versões fixadas das dependências
```
## Como executar

O projeto usa [uv](https://docs.astral.sh/uv/) para gerenciar o ambiente e requer **Python 3.14 ou superior**.

```bash
# 1. Clonar o repositório
git clone https://github.com/moraesadanilo/data-science.git
cd data-science

# 2. Criar o ambiente virtual e instalar as dependências
uv sync

# 3. Abrir os notebooks
uv run --with jupyterlab jupyter lab
```

Os notebooks também podem ser abertos diretamente no VS Code, selecionando o interpretador `.venv` criado pelo `uv sync` como kernel.

**Principais bibliotecas:** pandas, NumPy, SciPy, statsmodels, scikit-learn, UMAP, matplotlib e seaborn.

## Dados

A pasta `data/` está listada no `.gitignore`, portanto os arquivos **não** são baixados junto com o repositório. Para executar os notebooks, crie a pasta `data/` na raiz do projeto e coloque nela os arquivos abaixo.

| Arquivo | Usado em |
|---|---|
| `imoveis_sao_paulo.csv` | Aula 06 |
| `mtcars.csv` | Aulas 07, 08 e 09 |
| `penguins.csv` | Aula 08 |
| `iris.csv` | Aula 08 |
| `titanic.csv` | Aula 08 |
| `sleep.csv` | Aula 08 |
| `california_housing.csv` | Aula 10 (gerado pelo próprio notebook via `scikit-learn`) |
| `brca_hvgs_log2.parquet` | Aula 11 |
| `brca_pam50.csv` | Aula 11 |
| `dicionario_marcadores.json` | Aula 11 |

## Sumário de Atividades

### Unidade 01
_As atividades desta unidade foram desenvolvidas em um repositório individual: (https://github.com/moraesadanilo/euro_vendas.git)._

### Unidade 02
- [Laboratório Prático 06](Unidade_2/Aula_06/laboratorio_06.ipynb)
- [Exercício 06](Unidade_2/Aula_06/exercicio_lab06.ipynb)
- [Laboratório Prático 07](Unidade_2/Aula_07/laboratorio_07.ipynb)
- [Exercício 07](Unidade_2/Aula_07/exercicio_lab07.ipynb)
- [Laboratório Prático 08](Unidade_2/Aula_08/laboratorio_08.ipynb)
- [Exercício 08](Unidade_2/Aula_08/exercicio_lab08.ipynb)
- [Laboratório Prático 09](Unidade_2/Aula_09/laboratorio_09.ipynb)
- [Exercício 09] (_Nenhuma atividade publicada até o momento._)
- [Laboratório Prático 10](Unidade_2/Aula_10/laboratorio_10.ipynb)
- [Exercício 10] (_Nenhuma atividade publicada até o momento._)
- [Laboratório Prático 11](Unidade_2/Aula_11/laboratorio_11.ipynb)
- [Exercício 11] (_Nenhuma atividade publicada até o momento._)
- [1º Laboratório Avaliativo da Unidade 2] (_Não publicado até o momento._)
- [2º Laboratório Avaliativo da Unidade 2] (_Não publicado até o momento._)

### Unidade 03
_As atividades desta unidade estão no repositório específico do projeto final da disciplian: (https://github.com/Devjotapedro/projeto-final-data-science.git)._
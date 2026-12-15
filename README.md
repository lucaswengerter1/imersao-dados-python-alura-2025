# 📊 Dashboard de Salários na Área de Dados

Dashboard interativo para explorar salários anuais (em USD) de profissionais da área de dados, construído em Python com **Streamlit**, **Pandas** e **Plotly**. Projeto desenvolvido durante a **Imersão Dados com Python da Alura (2025)**.

 **Acesse o dashboard online:** [imersao-dados-python-alura-2025-lucasw1.streamlit.app](https://imersao-dados-python-alura-2025-lucasw1.streamlit.app/)

 **Passo a passo das aulas:** [notebooks/Alura_aula_Python_organizado.ipynb](notebooks/Alura_aula_Python_organizado.ipynb)

<!-- Adicione aqui um print do dashboard:
![Dashboard](docs/dashboard.png)
-->

##  Objetivo

Responder, de forma visual e interativa, perguntas como:

- Quais cargos da área de dados têm os maiores salários médios?
- Como os salários se distribuem entre as faixas?
- Como variam por ano, senioridade, tipo de contrato e tamanho da empresa?
- Qual a proporção entre trabalho presencial, híbrido e remoto?
- Em quais países cientistas de dados ganham mais, em média?

##  Funcionalidades

**Filtros (barra lateral):** ano, senioridade, tipo de contrato e tamanho da empresa. Todos os indicadores e gráficos se atualizam conforme a seleção.

**Métricas gerais:** salário médio, salário máximo, total de registros e cargo mais frequente.

**Gráficos (Plotly):**

| Gráfico | O que mostra |
|---|---|
| Barras horizontais | Top 10 cargos por salário médio anual |
| Histograma | Distribuição dos salários anuais |
| Pizza (rosca) | Proporção dos tipos de trabalho (presencial/híbrido/remoto) |
| Mapa coroplético | Salário médio de *Data Scientist* por país |

**Tabela detalhada:** exibe os registros que correspondem aos filtros aplicados.

##  Estrutura do repositório

```
.
├── app.py                    # Aplicação Streamlit (filtros, métricas e gráficos)
├── dados-imersao-final.csv   # Base de dados salariais utilizada na imersão
├── requirements.txt          # Dependências do projeto
├── notebooks/
│   └── Alura_aula_Python_organizado.ipynb   # Passo a passo das aulas 1 a 3
└── README.md
```

##  Dados

A base contém, entre outras, as colunas usadas pelo dashboard: `ano`, `senioridade`, `contrato`, `tamanho_empresa`, `cargo`, `usd` (salário anual em dólares), `remoto` e `residencia_iso3` (código ISO do país de residência).

Os dados partem do arquivo `salaries.csv`, disponibilizado pela Alura para a Imersão Dados com Python (repositório `guilhermeonrails/data-jobs`). Nas aulas 1 a 3 (veja o [notebook](notebooks/Alura_aula_Python_organizado.ipynb)), a base foi tratada: colunas renomeadas, categorias traduzidas, valores nulos removidos, tipos ajustados e código de país convertido para ISO-3. O resultado final é o `dados-imersao-final.csv`, usado pelo dashboard.

##  Tecnologias

- Python 3
- [Streamlit](https://streamlit.io/) 1.44.1: interface web e filtros
- [Pandas](https://pandas.pydata.org/) 2.2.3: leitura, filtragem e agregação dos dados
- [Plotly Express](https://plotly.com/python/plotly-express/) 5.24.1: gráficos interativos

##  Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/lucaswengerter1/imersao-dados-python-alura-2025.git
   cd imersao-dados-python-alura-2025
   ```
2. (Opcional) Crie e ative um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Linux/macOS
   venv\Scripts\activate         # Windows
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Rode o dashboard:
   ```bash
   streamlit run app.py
   ```
5. Acesse o endereço mostrado no terminal (por padrão, `http://localhost:8501`).

##  O que eu pratiquei neste projeto

- Leitura e manipulação de dados com Pandas (`groupby`, `value_counts`, filtros com `isin` e operadores booleanos).
- Criação de visualizações interativas com Plotly Express.
- Construção de uma interface com filtros dinâmicos usando Streamlit.
- Tratamento do caso em que os filtros não retornam nenhum dado.

##  Limitações

- Os salários estão em USD e não foram ajustados por inflação nem por poder de compra.
- A média é sensível a valores extremos (*outliers*); a mediana poderia complementar a análise.
- Alguns países e cargos têm poucos registros, então as médias nesses recortes são menos confiáveis.

##  Próximos passos

- Adicionar a mediana salarial aos indicadores.
- Incluir análise por país além de *Data Scientist*.

##  Como o projeto se encaixa na imersão

| Aula | Conteúdo |
|---|---|
| 1 a 3 | Análise, limpeza e visualização dos dados (notebook) |
| 4 | Dashboard interativo em Streamlit, publicado online (`app.py`) |

##  Créditos

Projeto desenvolvido no contexto da **Imersão Dados com Python da Alura**, com adaptações e estudo próprio.

# 🗺️ Mapa de Calor de E-commerce com Plotly

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JoseRicardo-dev/Mapa-de-calor---ecomerce/blob/main/Mapas_com_Plotly.ipynb)

Projeto de visualização geoespacial desenvolvido em Python para explorar a concentração de compras de e-commerce por região no Brasil, com foco inicial na análise do estado de **São Paulo (SP)** utilizando **Pandas** e **Plotly Express**.

---

## 📌 Visão Geral

A partir de uma base de dados georreferenciada (`Cidades.csv` com **14.994 registros**), o notebook gera um mapa de calor interativo (`px.density_mapbox`) ponderado pela quantidade de pedidos/ocorrências (`quantidade`), permitindo identificar visualmente polos de maior volume de compras.

### Principais variáveis utilizadas
- `customer_zip_code_prefix`: prefixo do CEP do cliente.
- `geolocation_lat` e `geolocation_lng`: coordenadas geográficas (latitude e longitude).
- `geolocation_city` e `geolocation_state`: município e UF (ex.: `sao paulo`, `SP`).
- `quantidade`: intensidade/volume utilizado como peso (`z`) no mapa de calor.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- **Pandas** — leitura e manipulação dos dados tabulares (`pd.read_csv`).
- **Plotly (`plotly.express`)** — criação do mapa de densidade interativo (`density_mapbox` com base em `open-street-map`).
- **Google Colab** — ambiente de execução e exploração interativa.

---

## 🚀 Como Executar

### 1. Pelo Google Colab (Recomendado)
Clique no badge **Open In Colab** no topo deste README para abrir o notebook `Mapas_com_Plotly.ipynb` diretamente no navegador.

### 2. Localmente
Clone o repositório e instale as dependências:

```bash
git clone [https://github.com/JoseRicardo-dev/Mapa-de-calor---ecomerce.git](https://github.com/JoseRicardo-dev/Mapa-de-calor---ecomerce.git)
cd Mapa-de-calor---ecomerce
pip install pandas plotly

import pandas as pd
import plotly.express as px

dados = pd.read_csv('/content/Cidades.csv')

grafico = px.density_mapbox(
    dados,
    lon='geolocation_lng',
    lat='geolocation_lat',
    z='quantidade',
    mapbox_style='open-street-map',
    zoom=3,
    radius=10
)
grafico.update_layout(margin={'r': 0, 't': 0, 'b': 0, 'l': 0})
grafico.show()

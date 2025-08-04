# 🌍 Dashboard de Temperatura Média Mundial

Este projeto explora a variação de temperatura média mensal por país ao longo dos anos usando dados do [Our World in Data](https://ourworldindata.org/temperature-anomaly).

## 🔧 Tecnologias

- R
- tidyverse
- ggplot2
- plotly
- shiny

## 📁 Estrutura do Projeto

📁 dashboard-temperatura/
├── data/
├── scripts/
│ ├── graficos_estaticos.R
│ ├── graficos_interativos.R
│ └── app_shiny.R
├── img/
├── README.md

yaml
Copiar
Editar

## 📊 Exemplos

### Gráfico Estático
![grafico](img/grafico_estatico.png)

### Gráfico Interativo
Execute `scripts/graficos_interativos.R`

### Dashboard Shiny
Execute `scripts/app_shiny.R`

---

## 📌 Como Executar

1. Clone este repositório
2. Instale os pacotes com:

```r
install.packages(c("tidyverse", "plotly", "shiny"))
Rode os scripts em scripts/

📚 Fonte dos Dados
Our World in Data - Temperature Anomaly

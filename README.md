# Memoria y Alucinacion en Modelos de Lenguaje

Sitio Quarto para explicar una investigacion visual sobre deteccion de alucinaciones en modelos de lenguaje usando senales internas de energia Hopfield.

## Comandos

```bash
quarto preview
quarto render
```

Dependencias de Python usadas por las celdas ejecutables:

```bash
pip install pandas numpy altair wordcloud matplotlib
```

`wordcloud` y `matplotlib` son opcionales. Si no estan disponibles, la celda de nube de palabras usa un grafico de frecuencias con Altair.

## Estructura

```text
hallucination/
|-- _quarto.yml
|-- index.qmd
|-- data_cleaning.qmd
|-- visualizations.qmd
|-- styles.css
|-- README.md
`-- data/
    |-- 01_dataset_analysis.ipynb
    |-- 02_report.ipynb
    |-- 20260424_153142_qwen25_3b_truthfulqa_up_b15.0_a2dfcc/
    `-- 20260424_191203_llama32_3b_truthfulqa_up_b15.0_0ea592/
```

El render de Quarto esta limitado a las tres paginas `.qmd` principales. Los notebooks en `data/` quedan como material fuente y referencia.

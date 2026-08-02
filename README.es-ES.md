

# Biblioteca de Series Temporales (TSlib)
TSlib es una biblioteca de código abierto para investigadores en aprendizaje profundo, especialmente en análisis profundo de series temporales.

Proporcionamos una base de código limpia para evaluar modelos avanzados de aprendizaje profundo para series temporales o desarrollar tu propio modelo, que abarca cinco tareas principales: **pronóstico a largo y corto plazo, imputación, detección de anomalías y clasificación.**

## Tabla de clasificación para el análisis de series temporales

Hasta febrero de 2023, los tres modelos principales para cinco tareas diferentes son:

| Clasificación<br>del Modelo | Pronóstico a<br>largo plazo                                     | Pronóstico a<br>corto plazo                                    | Imputación                                                   | Detección de<br>anomalías                                         | Clasificación                                     |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------- |
| 🥇 1.º            | [TimesNet](https://arxiv.org/abs/2210.02186)                 | [TimesNet](https://arxiv.org/abs/2210.02186)                 | [TimesNet](https://arxiv.org/abs/2210.02186)                 | [TimesNet](https://arxiv.org/abs/2210.02186)                 | [TimesNet](https://arxiv.org/abs/2210.02186)       |
| 🥈 2.º            | [DLinear](https://github.com/cure-lab/LTSF-Linear)           | [Non-stationary<br/>Transformer](https://github.com/thuml/Nonstationary_Transformers) | [Non-stationary<br/>Transformer](https://github.com/thuml/Nonstationary_Transformers) | [Non-stationary<br/>Transformer](https://github.com/thuml/Nonstationary_Transformers) | [FEDformer](https://github.com/MAZiqing/FEDformer) |
| 🥉 3.º            | [Non-stationary<br>Transformer](https://github.com/thuml/Nonstationary_Transformers) | [FEDformer](https://github.com/MAZiqing/FEDformer)           | [Autoformer](https://github.com/thuml/Autoformer)            | [Informer](https://github.com/zhouhaoyi/Informer2020)        | [Autoformer](https://github.com/thuml/Autoformer)  |

**Nota: Seguiremos actualizando esta tabla de clasificación.** Si has propuesto modelos avanzados e interesantes, puedes enviarnos el enlace de tu artículo/código o abrir una solicitud de extracción (pull request). Los añadiremos a este repositorio y actualizaremos la tabla de clasificación lo antes posible.

**Modelos comparados de esta tabla de clasificación.** ☑ indica que sus códigos ya han sido incluidos en este repositorio.

  - [x] **TimesNet** - TimesNet: Temporal 2D-Variation Modeling for General Time Series Analysis [[ICLR 2023]](https://openreview.net/pdf?id=ju_Uqw384Oq) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/TimesNet.py)
  - [x] **DLinear** - Are Transformers Effective for Time Series Forecasting? [[AAAI 2023]](https://arxiv.org/pdf/2205.13504.pdf) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/DLinear.py)
  - [x] **LightTS** - Less Is More: Fast Multivariate Time Series Forecasting with Light Sampling-oriented MLP Structures [[arXiv 2022]](https://arxiv.org/abs/2207.01186) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/LightTS.py)
  - [x] **ETSformer** - ETSformer: Exponential Smoothing Transformers for Time-series Forecasting [[arXiv 2022]](https://arxiv.org/abs/2202.01381) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/ETSformer.py)
  - [x] **Non-stationary Transformer** - Non-stationary Transformers: Exploring the Stationarity in Time Series Forecasting [[NeurIPS 2022]](https://openreview.net/pdf?id=ucNDIDRNjjv) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Nonstationary_Transformer.py)
  - [x] **FEDformer** - FEDformer: Frequency Enhanced Decomposed Transformer for Long-term Series Forecasting [[ICML 2022]](https://proceedings.mlr.press/v162/zhou22g.html) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/FEDformer.py)
  - [x] **Pyraformer** - Pyraformer: Low-complexity Pyramidal Attention for Long-range Time Series Modeling and Forecasting [[ICLR 2022]](https://openreview.net/pdf?id=0EXmFzUn5I) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Pyraformer.py)
  - [x] **Autoformer** - Autoformer: Decomposition Transformers with Auto-Correlation for Long-Term Series Forecasting [[NeurIPS 2021]](https://openreview.net/pdf?id=I55UqU-M11y) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Autoformer.py)
  - [x] **Informer** - Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting [[AAAI 2021]](https://ojs.aaai.org/index.php/AAAI/article/view/17325/17132) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Informer.py)
  - [x] **Reformer** - Reformer: The Efficient Transformer [[ICLR 2020]](https://openreview.net/forum?id=rkgNKkHtvB) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Reformer.py)
  - [x] **Transformer** - Attention is All You Need [[NeurIPS 2017]](https://proceedings.neurips.cc/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Transformer.py)

Consulta nuestro último artículo [[TimesNet]](https://arxiv.org/abs/2210.02186) para obtener el benchmark integral. Publicaremos una versión en línea actualizada en tiempo real pronto.

**Líneas base añadidas recientemente.** Las añadiremos a la tabla de clasificación después de una evaluación integral.
  - [x] **FiLM** - FiLM: Frequency improved Legendre Memory Model for Long-term Time Series Forecasting [[NeurIPS 2022]](https://openreview.net/forum?id=zTQdHSQUQWc)[[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/FiLM.py)
  - [x] **PatchTST** - A Time Series is Worth 64 Words: Long-term Forecasting with Transformers. [[ICLR 2023]](https://openreview.net/pdf?id=Jbdc0vTOcol) [[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/PatchTST.py)
  - [x] **MICN** - MICN: Multi-scale Local and Global Context Modeling for Long-term Series Forecasting [[ICLR 2023]](https://openreview.net/pdf?id=zt53IDUR1U)[[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/MICN.py)
  - [x] **Crossformer** - Crossformer: Transformer Utilizing Cross-Dimension Dependency for Multivariate Time Series Forecasting [[ICLR 2023]](https://openreview.net/pdf?id=vSVLM2j9eie)[[Code]](https://github.com/thuml/Time-Series-Library/blob/main/models/Crossformer.py)
 
## Uso

1. Instala Python 3.8. Para mayor comodidad, ejecuta el siguiente comando.

```
pip install -r requirements.txt
```

2. Prepara los datos. Puedes obtener los conjuntos de datos bien preprocesados desde [[Google Drive]](https://drive.google.com/drive/folders/13Cg1KYOlzM5C7K8gK8NfC-F3EYxkM3D2?usp=sharing), [[Tsinghua Cloud]](https://cloud.tsinghua.edu.cn/f/84fbc752d0e94980a610/) o [[Baidu Drive]](https://pan.baidu.com/s/1r3KhGd0Q9PJIUZdfEYoymg?pwd=i9iy). Luego, coloca los datos descargados en la carpeta `./dataset`. Aquí hay un resumen de los conjuntos de datos admitidos.

<p align="center">
<img src=".\pic\dataset.png" height = "200" alt="" align=center />
</p>

3. Entrena y evalúa el modelo. Proporcionamos los scripts de experimentos de todos los benchmarks en la carpeta `./scripts/`. Puedes reproducir los resultados de los experimentos como en los siguientes ejemplos:

```
# long-term forecast
bash ./scripts/long_term_forecast/ETT_script/TimesNet_ETTh1.sh
# short-term forecast
bash ./scripts/short_term_forecast/TimesNet_M4.sh
# imputation
bash ./scripts/imputation/ETT_script/TimesNet_ETTh1.sh
# anomaly detection
bash ./scripts/anomaly_detection/PSM/TimesNet.sh
# classification
bash ./scripts/classification/TimesNet.sh
```

4. Desarrolla tu propio modelo.

- Agrega el archivo del modelo a la carpeta `./models`. Puedes seguir el ejemplo de `./models/Transformer.py`.
- Incluye el modelo recién agregado en `Exp_Basic.model_dict` de `./exp/exp_basic.py`.
- Crea los scripts correspondientes en la carpeta `./scripts`.

## Citación

Si encuentras este repositorio útil, por favor cita nuestro artículo.

```
@inproceedings{wu2023timesnet,
  title={TimesNet: Temporal 2D-Variation Modeling for General Time Series Analysis},
  author={Haixu Wu and Tengge Hu and Yong Liu and Hang Zhou and Jianmin Wang and Mingsheng Long},
  booktitle={International Conference on Learning Representations},
  year={2023},
}
```

## Contacto
Si tienes alguna pregunta o sugerencia, no dudes en contactar a:

- Haixu Wu (wuhx23@mails.tsinghua.edu.cn)
- Tengge Hu (htg21@mails.tsinghua.edu.cn)
- Haoran Zhang (z-hr20@mails.tsinghua.edu.cn)

o descríbelo en Issues.

## Agradecimientos

Este proyecto cuenta con el apoyo del Programa Nacional Clave de I+D de China (2021YFB1715200).

Esta biblioteca se construye sobre los siguientes repositorios:

- Pronóstico: https://github.com/thuml/Autoformer

- Detección de anomalías: https://github.com/thuml/Anomaly-Transformer

- Clasificación: https://github.com/thuml/Flowformer

Todos los conjuntos de datos de experimentos son públicos y los obtenemos de los siguientes enlaces:

- Pronóstico a largo plazo e Imputación: https://github.com/thuml/Autoformer

- Pronóstico a corto plazo: https://github.com/ServiceNow/N-BEATS

- Detección de anomalías: https://github.com/thuml/Anomaly-Transformer

- Clasificación: https://www.timeseriesclassification.com/

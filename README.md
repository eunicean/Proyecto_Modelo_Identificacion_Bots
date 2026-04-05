# Identificación de Cuentas Bots en Redes Sociales por medio de Modelos

## Dataset

Dataset obtenido del repositorio [Bot Repository (OSoMe/IU)](https://botometer.osome.iu.edu/bot-repository/datasets.html), llamado **Cresci-2017**.

### Descripción

El dataset Cresci-2017 es un benchmark ampliamente utilizado en la literatura de detección de bots en Twitter. Contiene cuentas etiquetadas manualmente distribuidas en las siguientes categorías:

| Carpeta | Tipo | Label | Usuarios | Tweets |
|---------|------|-------|----------|--------|
| genuine_accounts | Cuentas reales | 0 | 3,474 | 2,839,362 |
| fake_followers | Bots seguidores falsos | 1 | 3,351 | 196,027 |
| social_spambots_1 | Social spambots | 1 | 991 | 1,610,034 |
| social_spambots_2 | Social spambots | 1 | 3,457 | 428,542 |
| social_spambots_3 | Social spambots | 1 | 464 | 1,418,557 |
| traditional_spambots_1 | Spambots tradicionales | 1 | 1,000 | 145,094 |
| traditional_spambots_2 | Spambots tradicionales | 1 | 100 | — |
| traditional_spambots_3 | Spambots tradicionales | 1 | 403 | — |
| traditional_spambots_4 | Spambots tradicionales | 1 | 1,128 | — |

**Total:** 14,368 usuarios · aprox: ~6.6M tweets  
**Balance:** aprox: ~76% bots, aprox: ~24% cuentas genuinas

Cada carpeta contiene hasta dos archivos:
- users.csv — atributos del perfil del usuario (presente en todos los datasets)
- tweets.csv — historial de tweets del usuario (traditional_spambots_2/3/4 no lo tienen)

### Construcción del dataset de entrenamiento

El dataset final para entrenamiento (dataset_ml.csv) se construye ejecutando el notebook [analisis.ipynb](analisis.ipynb), el cual realiza los siguientes pasos:

1. Carga los 9 subdatasets de cresci-2017/datasets_full/
2. Asigna la etiqueta binaria: label=0 (genuine), label=1 (bot)
3. Aplica limpieza y ingeniería de características (descrita abajo)
4. Agrega las features de tweets por usuario y une con el perfil
5. Exporta el resultado como dataset_ml.csv

Para reproducirlo:

```bash
# Requiere tener la carpeta cresci-2017/ en el directorio raíz del proyecto
jupyter notebook analisis.ipynb
# Ejecutar todas las celdas (Run All)
```

---

## Análisis Exploratorio de Datos

El análisis completo se encuentra en [analisis.ipynb](analisis.ipynb). A continuación se describe lo realizado.

### Valores faltantes

Se realizó un análisis de valores nulos sobre el dataset combinado de usuarios. Hallazgos principales:

- **5 columnas con 100% de nulos** en todos los datasets: is_translator, follow_request_sent, notifications, contributors_enabled, following. Se eliminaron.
- **Columnas booleanas con NaN parcial** (default_profile, geo_enabled, etc.): el patrón del dataset indica que NaN representa False (0), no un valor ausente genuino. Se imputaron con 0.
- **Columnas de metadata de recolección** (timestamp, crawled_at, updated): no reflejan comportamiento del usuario, se eliminaron.
- **Columnas casi constantes** (verified, protected): >97% nulos sin varianza útil para clasificación.

### Diferencias observadas entre clases

Los análisis de distribución (histogramas log-scale y tasas por clase) revelaron las diferencias más marcadas entre cuentas reales y bots:

| Feature | Genuine (mediana) | Bot (mediana) | Observación |
|---------|-------------------|---------------|-------------|
| statuses_count | aprox: ~16,958 | aprox: ~72–1,112 | Bots publican mucho menos |
| favourites_count | aprox: ~4,670 | aprox: ~4–158 | Bots casi no dan likes |
| listed_count | aprox: ~19.5 | aprox: ~0.1–4 | Bots no son añadidos a listas |
| followers_count | aprox: ~1,393 | aprox: ~17–1,785 | Varía por tipo de bot |
| geo_enabled | 62% activo | 4–19% activo | Bots raramente activan geolocalización |
| has_description | alta tasa | baja tasa | Bots suelen no tener bio |
| has_timezone | alta tasa | baja tasa | Bots no configuran timezone |

---

## Generación y Selección de Características

### Columnas eliminadas

| Motivo | Columnas |
|--------|----------|
| 100% nulos | is_translator, follow_request_sent, notifications, contributors_enabled, following |
| Identificadores | name, screen_name, id (se conserva solo para join) |
| URLs de perfil (strings no estructurados) | profile_image_url, profile_image_url_https, profile_banner_url, profile_background_image_url, profile_background_image_url_https |
| Colores de perfil (hex strings, baja señal) | profile_text_color, profile_sidebar_border_color, profile_sidebar_fill_color, profile_background_color, profile_link_color |
| Metadata de recolección | timestamp, crawled_at, updated |
| Splits del paper original | test_set_1, test_set_2 |
| Casi constantes | verified, protected |
| Redundantes tras transformación | url, location, description, time_zone, utc_offset, created_at |

### Características seleccionadas (26 en total)

#### Actividad del usuario (5)
| Feature | Descripción |
|---------|-------------|
| statuses_count | Número total de tweets publicados |
| followers_count | Número de seguidores |
| friends_count | Número de cuentas seguidas |
| favourites_count | Número de likes dados |
| listed_count | Veces que otros usuarios añadieron esta cuenta a listas |

#### Temporales (2)
| Feature | Descripción |
|---------|-------------|
| account_age_days | Antigüedad de la cuenta (días desde creación hasta 2017-01-01) |
| tweets_per_day | Frecuencia de publicación: statuses_count / account_age_days |

#### Ratios (2)
| Feature | Descripción |
|---------|-------------|
| followers_friends_ratio | followers / (friends + 1) — mide la asimetría seguidor/seguido |
| listed_per_follower | listed_count / (followers + 1) — relevancia percibida por seguidor |

#### Perfil (8)
| Feature | Descripción |
|---------|-------------|
| default_profile | Usa configuración de perfil por defecto |
| default_profile_image | No ha cambiado la foto de perfil |
| geo_enabled | Tiene geolocalización activada |
| has_url | Tiene URL en su bio |
| has_location | Tiene ubicación registrada |
| has_description | Tiene descripción (bio) |
| has_timezone | Tiene zona horaria configurada |
| description_len | Longitud en caracteres de la bio |

#### Comportamiento en tweets — solo para usuarios con tweets (8)
| Feature | Descripción |
|---------|-------------|
| tweet_count | Número de tweets registrados en la muestra |
| avg_retweet_count | Promedio de retweets recibidos por tweet |
| avg_favorite_count | Promedio de likes recibidos por tweet |
| avg_num_hashtags | Uso promedio de hashtags por tweet |
| avg_num_urls | Uso promedio de URLs por tweet |
| avg_num_mentions | Uso promedio de menciones por tweet |
| retweet_ratio | Proporción de tweets que son retweets de otros |
| reply_ratio | Proporción de tweets que son respuestas |

> **Nota:** Las features de tweets son NaN para los usuarios de traditional_spambots_2/3/4 (no tienen tweets.csv). Esto es manejable mediante imputación o usando modelos que toleran valores faltantes (XGBoost, LightGBM).

---

## Estructura requerida del repositorio
No se incluye la carpeta cresci-2017 por su peso
```
proyecto/
├── cresci-2017/
│   └── datasets_full/
│       ├── genuine_accounts/       users.csv, tweets.csv
│       ├── fake_followers/         users.csv, tweets.csv
│       ├── social_spambots_1/      users.csv, tweets.csv
│       ├── social_spambots_2/      users.csv, tweets.csv
│       ├── social_spambots_3/      users.csv, tweets.csv
│       ├── traditional_spambots_1/ users.csv, tweets.csv
│       ├── traditional_spambots_2/ users.csv
│       ├── traditional_spambots_3/ users.csv
│       └── traditional_spambots_4/ users.csv
├── datasets.ipynb      # Carga cada CSV en un DataFrame
├── analisis.ipynb      # EDA, limpieza e ingeniería de características
├── dataset_ml.csv      # Dataset final listo para entrenamiento (generado)
└── README.md
```
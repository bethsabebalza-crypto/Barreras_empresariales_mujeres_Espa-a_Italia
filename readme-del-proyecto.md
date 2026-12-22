# Análisis de Características y Barreras Empresariales: España e Italia (World Bank Enterprise Surveys 2024)

## 0. Contexto, Objetivo y Pregunta de Investigación

Este proyecto de investigación documenta la exploración, limpieza e integración de los microdatos de las **World Bank Enterprise Surveys 2024** para **España e Italia**.

* **Objetivo:** Comprender las características y dificultades de los establecimientos empresariales en España e Italia para orientar programas de apoyo de bancos de desarrollo regionales y cámaras de comercio.
* **Pregunta principal de investigación:** ¿Qué diferencias existen en las características y barreras empresariales según la participación femenina en la dirección y la propiedad en España e Italia?

---

## 1. Variables Seleccionadas

Del conjunto original de la encuesta se seleccionaron **14 variables** clave (más la variable `pais` generada durante la integración), dando lugar a un total de **15 columnas** en el dataset final (`df_total`).

### Liderazgo y Propiedad (2)

| Variable | Código original | Descripción |
| :--- | :--- | :--- |
| `genero_direccion` | `b7a` | Género de la persona en la dirección principal (`Mujer` / `Hombre`). |
| `propiedad_femenina` | `b4` | Participación femenina en la propiedad de la empresa. |

### Barreras Empresariales (9)

*Estandarizadas a escala numérica de `0` (Ningún obstáculo) a `4` (Obstáculo muy grave).*

| Variable | Código original | Descripción |
| :--- | :--- | :--- |
| `financiacion` | `k30` | Acceso a financiación. |
| `impuestos` | `j30a` | Tasas impositivas. |
| `administracion_tributaria` | `j30b` | Administración tributaria. |
| `licencias_permisos` | `j30c` | Licencias y permisos empresariales. |
| `inestabilidad_politica` | `j30e` | Inestabilidad política. |
| `corrupcion` | `j30f` | Corrupción. |
| `regulacion_laboral` | `l30a` | Regulación laboral. |
| `personal_poco_cualificado` | `l30b` | Personal poco cualificado. |
| `competencia_informal` | `e30` | Competencia informal. |

### Características Empresariales y País (4)

| Variable | Código original | Descripción |
| :--- | :--- | :--- |
| `empleados` | `l1` | Número de empleados (`Int64`). |
| `anio_inicio` | `b5` | Año de inicio de operaciones (`Int64`). |
| `sector` | `a4a` | Sector de actividad económica. |
| `pais` | *Creada en ETL* | País del establecimiento (`España` / `Italia`). |

---

## 2. Exploración Inicial (Pre-limpieza)

* **Dimensiones de los archivos originales:**
  * **España:** 1.431 filas × 339 columnas.
  * **Italia:** 1.216 filas × 342 columnas.
* **Participación femenina en la dirección (`b7a`, sobre respuestas válidas):**
  * **España:** 167 empresas (**11,69 %**) dirigidas por mujeres frente a 1.261 (**88,31 %**) por hombres (3 respuestas *Don't know*).
  * **Italia:** 254 empresas (**20,89 %**) dirigidas por mujeres frente a 962 (**79,11 %**) por hombres.
  * *Diferencia observada:* 9,20 puntos porcentuales más de liderazgo femenino en Italia respecto a España.
* **Acceso a financiación en España (`k30`):** 488 empresas no lo consideran un obstáculo, mientras que 519 lo perciben como un obstáculo moderado, importante o muy grave.
* **Principal obstáculo empresarial en España (`m1a`):**
  1. Falta de personal cualificado (562 empresas).
  2. Regulación laboral (256 empresas).
  3. Tasas impositivas (158 empresas).

---

## 3. Proceso ETL: Limpieza, Transformación y Unión de Datos

Se aplicó un proceso homogéneo de limpieza y estandarización para ambos países (secciones 2 y 3 del cuaderno):

1. **Renombrado e indexación:** Sustitución de los códigos originales por nombres descriptivos e indexación de filas como `Empresa 1`, `Empresa 2`, etc.
2. **Recodificación:** Transformación de los valores `Yes`/`No` a `Mujer`/`Hombre` en `genero_direccion`.
3. **Valores ausentes y especiales:** Conversión de respuestas especiales (*Don't know*, *Does not apply*, *Refusal*) a `NaN` sin eliminar filas.
   * Variable con más valores ausentes: `competencia_informal` — **233 en España (16,3 %)** y **69 en Italia (5,7 %)**.
4. **Escalas y tipos de datos:**
   * Las 9 variables de barreras se convirtieron a escala numérica de `0` (*Ningún obstáculo*) a `4` (*Obstáculo muy grave*).
   * `empleados` y `anio_inicio` se convirtieron a formato numérico entero (`Int64`).
5. **Revisión de duplicados:**
   * **España:** 0 filas idénticas.
   * **Italia:** 1 par de filas idénticas (`Empresa 323` y `Empresa 434`). Se conservan ambas al no poder confirmar que correspondan al mismo establecimiento.
6. **Detección de valores atípicos (IQR en España):**
   * `empleados`: 139 valores atípicos (límite superior: `261,875`).
   * `anio_inicio`: 50 valores atípicos (límite inferior: `1948,5`).
   * *Criterio:* Se conservan provisionalmente.
7. **Unión final (`df_total`):** Se añadió la columna `pais` y se concatenaron ambos datasets, resultando en un DataFrame unificado de **2.647 filas y 15 columnas** con tipos de datos totalmente compatibles.

---

## 4. Estructura del Cuaderno de Investigación

```text
├── 0. Contexto, objetivo y variables
├── 1. Exploración inicial
├── 2. ETL: Limpieza y transformación (España)
└── 3. ETL: Limpieza, transformación (Italia) y unión (df_total)
```

---

## 5. Fuente de Datos

* **World Bank Enterprise Surveys 2024** — Microdatos de España e Italia.
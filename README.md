# Competitividad Regional del Perú (INCORE 2016-2026)

Este es mi primer dashboard hecho en Power BI. Lo armé para practicar modelado de datos y DAX con un caso real, y terminó convirtiéndose en un proyecto completo: un informe interactivo que permite explorar cómo les va a las 25 regiones del Perú en competitividad, año por año, desde 2016 hasta 2026.

**[Ver el dashboard en vivo](https://app.powerbi.com/view?r=eyJrIjoiYzU5MTEyZDUtMjQ1YS00ZjdiLWI0MjUtNjA2NGI3NTE5OGMzIiwidCI6ImM0YTY2YzM0LTJiYjctNDUxZi04YmUxLWIyYzI2YTQzMDE1OCIsImMiOjR9)**

![Dashboard de Competitividad Regional del Perú](screenshots/dashboard.png)

## La fuente de los datos

Los datos vienen del **INCORE (Índice de Competitividad Regional)**, que publica cada año el **IPE (Instituto Peruano de Economía)**, uno de los think tanks económicos más reconocidos del país. Descargué la base completa desde su sitio, [incoreperu.pe](https://incoreperu.pe), que incluye el histórico desde 2016 hasta la edición 2026.

El INCORE mide qué tan competitiva es cada región usando 43 indicadores distintos, agrupados en 6 pilares:

- **Entorno Económico** — PBI regional, inversión privada, empleo formal
- **Laboral** — desempleo, informalidad, ingresos
- **Infraestructura** — acceso a agua, luz, carreteras, internet
- **Salud** — desnutrición, mortalidad, cobertura médica
- **Educación** — comprensión lectora, matemáticas, deserción escolar
- **Instituciones** — ejecución presupuestal, seguridad, gestión municipal

Cada región recibe un puntaje de 0 a 10 en cada pilar, y esos 6 puntajes se combinan en un Índice General que es el que se usa para el ranking nacional.

## Cómo está armada la base de datos

El archivo que descargué del IPE viene en formato "largo" (cada fila es una combinación de región + indicador + año), con estas columnas principales:

| Campo | Qué contiene |
|---|---|
| `ANO_EDICION` | El año de la edición del índice (2016-2026) |
| `NOM_PILAR` / `COD_PILAR` | El pilar al que pertenece esa fila |
| `NOM_INDICADOR` | El indicador específico dentro del pilar |
| `REGION` | La región. En el dataset original, Lima viene dividida en "Lima\*" (Lima Metropolitana + Callao) y "Lima Provincias" como filas separadas — en el dashboard las normalicé a "LIMA" y "LIMA PROVINCIAS" para que calcen con el mapa |
| `VALOR` | El dato numérico — puede venir como puntaje 0-10 o en su unidad original (%, soles, etc.) |
| `POSICION` | El puesto de esa región en el ranking para ese indicador/año |
| `UNIDAD_TIPO` | Indica si esa fila es el puntaje procesado o el valor original |

Esta última columna fue clave: cada indicador aparece duplicado (una vez como puntaje, otra en su unidad real), así que casi todas las medidas del reporte filtran por `UNIDAD_TIPO = "Puntaje"` para no mezclar ambos formatos.

## Qué tiene el dashboard

- Mapa de Perú coloreado por competitividad, con el año seleccionable
- Ranking de las regiones (Top 5)
- Comparación de los 6 pilares entre las regiones líderes
- Línea de tiempo mostrando cómo evolucionó cada pilar entre 2016 y 2026
- Indicador (KPI) con meta y tendencia
- Filtros por región y por año

## Herramientas

Power BI Desktop — modelado de datos en Power Query, medidas en DAX (CALCULATE, TOPN, SELECTEDVALUE, entre otras).

## Proceso de investigación

Antes de tocar Power BI, empecé por entender la fuente: revisé qué instituciones peruanas publican datos abiertos y confiables sobre desarrollo regional (evalué también INEI y la Plataforma Nacional de Datos Abiertos), y elegí el INCORE del IPE porque combina series históricas largas (11 ediciones) con una metodología documentada y consistente año a año, lo que permite comparar en el tiempo sin que cambien las reglas de medición.

Una vez con la base descargada, el primer paso fue explorar su estructura antes de modelar nada: identificar que venía en formato largo, que cada indicador se repetía en dos unidades distintas (puntaje y valor original), y que Lima estaba fragmentada en dos registros — detalles que si se pasan por alto, distorsionan cualquier cálculo posterior. A partir de ahí definí qué preguntas quería que el dashboard respondiera:

- ¿Qué tan competitiva es cada región en un año específico, y cómo se compara con el resto?
- ¿Qué pilares explican que una región esté arriba o abajo en el ranking?
- ¿Cómo evolucionó cada pilar en la última década — hay regiones que mejoraron de forma sostenida, o el panorama se mantiene igual desde 2016?

Esas tres preguntas son las que terminaron definiendo las cuatro vistas principales del dashboard (mapa, ranking, comparación por pilar y evolución histórica).

## Lo que encontré al analizar los datos

- **Loreto ocupa el último lugar del ranking los 11 años seguidos (2016-2026)**, sin ninguna excepción — lo verifiqué directo en el dataset, no es una impresión visual. Es el rezago más consistente de todo el índice.
- **Lima y Moquegua lideran de forma clara** (7.55 y 7.48 sobre 10 en 2026), casi un punto completo por encima del tercer lugar (Arequipa, 6.98) — la brecha entre el top 2 y el resto del país es notoria.
- **Las regiones que más avanzaron en la última década no fueron las que ya iban bien**, sino algunas históricamente rezagadas como Apurímac y Pasco, sobre todo en Entorno Económico y Salud — sugiere que el índice sí capta mejoras reales, no solo mantiene fijo a los mismos líderes de siempre.

## Decisiones y limitaciones

- Junté "Lima Metropolitana + Callao" bajo una sola región ("LIMA") para que coincidiera con el polígono del mapa que usé — en la realidad administrativa son entidades distintas, así que esto es una simplificación visual, no una fusión oficial.
- El gráfico de "Comparativa de Pilares" muestra un Top 5 fijo de regiones — no es un ranking completo de las 25, es una selección para que el gráfico siga siendo legible.
- Los 43 indicadores originales del INCORE no están todos representados individualmente en el dashboard; me enfoqué en los 6 pilares consolidados y en 3 indicadores puntuales (anemia infantil, comprensión lectora, cobertura de agua) como ejemplo de detalle.

## Licencia y fuente de datos

Los datos utilizados pertenecen al **Instituto Peruano de Economía (IPE)** y provienen de su Índice de Competitividad Regional (INCORE), disponible públicamente en [incoreperu.pe](https://incoreperu.pe). Este proyecto es un ejercicio académico y personal, sin fines comerciales, hecho con propósito de aprendizaje en Power BI.

---

**Jean Paul Moncada Nateros - Estudiante de Diseño y Desarrollo de Software - Certus**
[LinkedIn](https://www.linkedin.com/in/jean-paul-moncada-nateros-781bb8402/) · paulmussen14@gmail.com
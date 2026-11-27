# 📊 Análisis de ventas por departamento – Walmart

## 1. Descripción del proyecto

Este proyecto consiste en analizar las ventas semanales de Walmart correspondientes al año 2012, con el propósito de evaluar el rendimiento comercial de los departamentos, identificar las categorías que generan mayores ingresos y reconocer oportunidades de mejora en la distribución del espacio y la estrategia comercial.

El análisis se desarrolló mediante procesos de limpieza, enriquecimiento y organización de datos, construcción de tablas dinámicas, cálculo de indicadores clave de desempeño (KPIs) y visualización de resultados.

## 2. Objetivos

- Preparar y organizar los datos para garantizar su utilidad en el análisis.
- Integrar información de ventas, tiendas y departamentos.
- Calcular indicadores para evaluar la eficiencia y participación de cada departamento.
- Comparar el rendimiento comercial de las categorías.
- Identificar oportunidades de mejora y formular recomendaciones para la toma de decisiones.

## 3. Herramientas utilizadas

- **Google Sheets:** limpieza, transformación, fórmulas y tablas dinámicas.
- **Microsoft Excel:** organización y análisis de información.
- **Visualización de datos:** gráficos de barras y gráficos de participación.

## 4. Conjuntos de datos

El ejercicio utiliza tres conjuntos de datos:

- `raw_ventas`: información de tienda, departamento, fecha, ventas semanales y días festivos.
- `raw_departamento`: identificación y nombre de los departamentos.
- `raw_tiendas`: información de las tiendas, tipo y tamaño.

El análisis se concentra en las ventas del año 2012 y en 15 departamentos.

## 5. Proceso de análisis

### 5.1. Limpieza de datos

- Revisión de encabezados y formatos de las columnas.
- Normalización de fechas y valores monetarios.
- Eliminación de espacios en blanco.
- Revisión y eliminación de registros duplicados.
- Verificación de tipos de datos.

### 5.2. Enriquecimiento de datos

Se integró la información de las tablas de tiendas y departamentos en la tabla de ventas, utilizando funciones de búsqueda.

Funciones utilizadas:

- `BUSCARV`: recuperación del tipo de tienda.
- `BUSCARX`: recuperación del tamaño de la tienda y del nombre del departamento.
- `CONTAR.SI`: identificación y conteo de registros que cumplen determinadas condiciones.

### 5.3. Construcción de indicadores (KPIs)

**KPI 1. Ventas por metro cuadrado**

Permite evaluar cuánto generan las ventas por cada metro cuadrado de espacio asignado a un departamento.

Fórmula utilizada:

`Ventas por m² = Ventas totales del departamento / Tamaño promedio`

**KPI 2. Participación del departamento**

Permite identificar qué porcentaje representan las ventas de cada departamento frente al total de ventas.

Fórmula utilizada:

`Participación = Ventas del departamento / Ventas totales × 100`

Para ambos indicadores se utilizaron tablas dinámicas y filtros correspondientes al año 2012.

## 6. Visualización de resultados

Las siguientes visualizaciones permiten comparar la participación de los departamentos y su rendimiento por metro cuadrado.

### 6.1. Participación de los departamentos

![Participación por departamento](Imagenes/participacion_departamento.png)

### 6.2. Tabla dinámica de participación

![Tabla dinámica de participación](imagenes/pivot_participacion_departamento.png)

### 6.3. Rendimiento de ventas por metro cuadrado

![Ventas por metro cuadrado](imagenes/ventas_departamento.png)

### 6.4. Tabla dinámica de rendimiento por metro cuadrado

![Tabla dinámica de rendimiento por metro cuadrado](imagenes/pivot_rendimiento_m2.png)

## 7. Principales hallazgos

### Eficiencia por metro cuadrado

Los departamentos con mayor rendimiento fueron:

- **Despensa y Básicos:** $652,81 por m².
- **Comida Fresca:** $456,76 por m².
- **Artículos del Hogar y Papel:** $451,89 por m².

En contraste, Jardín y Vida al Aire Libre presentó el menor rendimiento, con $42,86 por m².

Estos resultados muestran diferencias importantes en la capacidad de los departamentos para generar ventas según el espacio que ocupan.

### Participación en las ventas

Los departamentos con mayor participación fueron:

- **Despensa y Básicos:** 15,23 %.
- **Comida Fresca:** 10,66 %.
- **Artículos del Hogar y Papel:** 10,54 %.
- **Salud y Bienestar:** 9,13 %.

En conjunto, estas cuatro categorías representan más del 45 % de las ventas totales.

Por otra parte, Jardín y Vida al Aire Libre representó el 1,07 %, mientras que Oficina, Escuela y Manualidades aportó el 1,47 %.

### Oportunidades de mejora en la calidad de los datos

Se identificó una categoría denominada **Desconocido**, que representa el 5,27 % de las ventas. Esta situación evidencia la importancia de mejorar la clasificación de los departamentos para obtener reportes más precisos.

También se identificaron 27 registros con valores negativos en la columna de ventas, mediante una validación con `CONTAR.SI`, que requieren revisión.

## 8. Conclusiones y recomendaciones

- Evaluar la distribución del espacio comercial, considerando el rendimiento de los departamentos por metro cuadrado.
- Analizar oportunidades para fortalecer las categorías con mayor participación en las ventas.
- Revisar las categorías de menor rendimiento para evaluar posibles cambios de surtido y estrategias promocionales.
- Mejorar la clasificación de los registros asociados a la categoría Desconocido.
- Revisar los valores negativos identificados para asegurar la calidad de la información.

El análisis demuestra cómo la organización de datos y la construcción de indicadores permiten transformar información comercial en hallazgos útiles para orientar decisiones de negocio.

## 9. Cómo reproducir el análisis

Para consultar y comprender el desarrollo del proyecto:

1. Revisar la descripción de los conjuntos de datos utilizados: `raw_ventas`, `raw_departamento` y `raw_tiendas`.
2. Consultar las etapas de limpieza, transformación e integración de la información descritas en este README.
3. Revisar los indicadores calculados: ventas por metro cuadrado y participación de cada departamento.
4. Explorar las tablas dinámicas y las visualizaciones disponibles en la carpeta `imágenes`.
5. Consultar los principales hallazgos y recomendaciones para identificar las oportunidades de mejora comercial.

**Nota:** Este repositorio contiene la documentación y las visualizaciones del análisis. Los archivos originales de trabajo en Google Sheets y Excel no están incluidos.

## 10. Estructura del repositorio

```text
analisis-ventas-walmart/
│
├── imágenes/
│   ├── participacion_departamento.png
│   ├── pivot_participacion_departamento.png
│   ├── pivot_rendimiento_m2.png
│   └── ventas_departamento.png
│
└── README.md
```

## 11. Aprendizajes

Este proyecto permitió fortalecer habilidades en limpieza y transformación de datos, integración de tablas, uso de funciones de búsqueda, construcción de tablas dinámicas, cálculo de KPIs y visualización de información.

También permitió desarrollar la capacidad de interpretar resultados y convertirlos en recomendaciones orientadas a la toma de decisiones comerciales.

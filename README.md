CSV vs JSON
CSV

CSV es un archivo de texto con valores separados por comas.

Ejemplo:

id,name,age
1,Ana,30
2,Carlos,25

Características:

No guarda esquema formal

Las columnas dependen del orden

Es simple y ligero

Fácil de abrir en Excel

Uso típico:

Exportaciones

Reportes

Datos simples tabulares

JSON

JSON es un formato basado en objetos.

Ejemplo:

{
"id": 1,
"name": "Ana",
"age": 30
}

Características:

No requiere esquema fijo

Puede tener campos diferentes por registro

Puede tener datos anidados

Muy flexible

Uso típico:

APIs

Eventos

Datos semi-estructurados

Comparación CSV vs JSON
Aspect	CSV	JSON
Schema enforcement	Débil	Muy flexible
Read performance	Más rápido	Más lento
Human readable	Sí	Sí
Typical use cases	Exportaciones	APIs
Pros	Simple, ligero	Flexible
Cons	No soporta nested data	Más pesado

Columnar Storage

Parquet guarda datos por columnas, no por filas.

Esto permite:

Leer solo columnas necesarias

Menos I/O

Mejor rendimiento en analytics

Compression

Parquet:

Comprime por columna

Datos similares juntos → mejor compresión

Reduce tamaño 5x–10x comparado con CSV

Beneficio:

Menor costo de almacenamiento

Lecturas más rápidas

Metadata y Statistics

Parquet guarda:

Esquema

Tipo de datos

Estadísticas por columna (min, max)

Esto ayuda a:

Saltar datos innecesarios

Optimizar consultas

Por qué Parquet es bueno para analytics

Column pruning (lee solo columnas necesarias)

Predicate pushdown (filtra antes de leer todo)

Alta compresión

Diseñado para grandes volúmenes

Tabla de características Parquet
Feature	Description	Benefit for Analytics
Columnar storage	Guarda por columnas	Lee menos datos
Compression	Alta	Reduce costos
Metadata	Guarda schema	Control estructural
Statistics	Min/Max por columna	Optimiza queries
Schema evolution	Permite agregar columnas	Flexible
3️⃣ Comparación General
Aspect	CSV	JSON	Parquet
Schema handling	Débil	Flexible	Fuerte
File size	Pequeño	Medio	Muy pequeño
Compression	No nativo	No nativo	Sí
Read performance	Buena	Media	Excelente
Write performance	Muy simple	Simple	Más complejo
Analytics performance	Baja	Baja	Alta
Human readable	Sí	Sí	No
Schema evolution	Difícil	Fácil	Soportado
Common use cases	Exportaciones	APIs	Data lakes
Data lake layer	Raw	Raw	Curated
4️⃣ Conversion Discussion
Data Lake Pattern

Raw Layer (CSV/JSON)
↓
[Transformation / Conversion]
↓
Curated Layer (Parquet)
↓
Analytics Queries

Raw Layer

Aquí llegan los datos originales.

Normalmente en:

CSV

JSON

Ventaja:

Simples

Universales

Fáciles de generar

Problema:

No optimizados para analytics

Transformation Stage

Aquí:

Limpias datos

Estandarizas esquema

Conviertes a Parquet

Curated Layer

Datos ya convertidos a Parquet.

Ventajas:

Mejor rendimiento

Menos almacenamiento

Más rápido para consultas analíticas

Resumen Final

CSV y JSON:

Buenos para ingestión

Flexibles

Simples

Parquet:

Optimizado para análisis

Mejor compresión

Mejor performance

Ideal para data lakes